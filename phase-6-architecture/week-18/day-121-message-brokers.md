# Day 121: Message brokers: RabbitMQ (exchanges, queues, acks) and Kafka (topics, partitions, consumer groups, ordering)

**Day 121 · Phase 6: Architecture · Week 18 · Level: Senior**

## Goal

By the end of today you can:

- explain RabbitMQ's model (exchanges, bindings, queues, routing keys, acks, prefetch, dead-lettering, publisher confirms) and Kafka's model (topics, partitions, offsets, consumer groups, retention, replication), and draw how one message travels through each;
- say exactly when each one loses, duplicates or reorders a message, using what you measured today on RabbitMQ 4.4 and Kafka 4.3;
- choose between RabbitMQ, Kafka and a Redis-based job queue (BullMQ) for a given use, and connect to RabbitMQ from Node with `amqplib`.

## Recall (10 min)

1. (Day 120) Five services each have 99.9% availability and a request calls all five synchronously. What is the request's availability, and what is the main way to improve it?
2. (Day 115) What is a domain event, and where does a use case store it?
3. (Day 85) In Stockroom's worker, when does a job end up in `order-confirmation-dlq`, and why does the DLQ copy have a deterministic `jobId`?

<details>
<summary>Answers</summary>

1. About 0.999⁵ ≈ 99.5% (3.6 hours of failure a month instead of 43 minutes), assuming independent failures. Take work the user does not wait for off the synchronous path (events), replace remote queries with local read models, and protect the remaining calls with timeouts and breakers.
2. A fact the domain announces in the past tense (`OrderPlaced`). The aggregate records it as it changes (`pullEvents()`); the use case saves it in the same transaction as the aggregate, as a row in `outbox_events`.
3. When the last retry attempt fails (or the error is permanent), the worker's `failed` handler adds a copy to the DLQ. The `jobId` (`dlq-<original id>`) makes that add idempotent: if the handler runs twice, BullMQ ignores the second add with the same id.

</details>

## Concept (25 min)

> Measured on RabbitMQ 4.4.2 (`rabbitmq:4-management-alpine`) with amqplib 2.4.4, and Apache Kafka 4.3.1 (`apache/kafka`, one KRaft node), both in Docker on Windows, Node 22.20.

### What a broker is for

A **message broker** is a server that accepts messages from producers, stores them, and delivers them to consumers, so that producer and consumer do not have to be up, fast or known to each other at the same moment. That removes the temporal coupling of Day 120: Orders can announce `order.placed` while the notification service is being deployed.

There are three families you will be asked about:

| Family | Example | Model | A message after it is processed |
| ------ | ------- | ----- | ------------------------------- |
| **Job queue** | BullMQ on Redis (Day 85) | A producer adds *work* to a named queue; workers take jobs; retries, delays and backoff are built in | removed (or kept as "completed" for a while) |
| **Message broker** | RabbitMQ (AMQP 0-9-1) | Producers publish to an **exchange**, which **routes** copies into **queues** by rules; consumers take from queues | removed from that queue once acknowledged |
| **Distributed log** | Kafka (also Redpanda, Redis Streams in a small way) | Producers **append** to a partitioned log; consumers **read at their own position** (offset) | stays until retention removes it; anyone can re-read |

The difference in the last column decides most design questions. A queue is a to-do list: done items disappear. A log is a ledger: reading does not change it, and a new consumer can start from the beginning.

### RabbitMQ: the AMQP 0-9-1 model

```mermaid
flowchart LR
    P[Producer<br/>orders module] -- "publish(exchange='stockroom.events',<br/>routingKey='order.placed')" --> X{{"exchange<br/>stockroom.events<br/>(topic)"}}
    X -- "binding 'order.*'" --> Q1[(queue<br/>notifications)]
    X -- "binding '#'" --> Q2[(queue<br/>reporting)]
    Q1 -- "deliver, prefetch 10" --> C1[consumer A]
    Q1 -- "deliver" --> C2[consumer B]
    Q2 --> C3[reporting consumer]
    Q1 -. "rejected / delivery limit" .-> DLX{{"stockroom.dlx<br/>(fanout)"}} --> DLQ[(notifications.dlq)]
```

- **Connection and channel.** One TCP connection per process, and lightweight **channels** multiplexed inside it. A channel is the unit of publishing, consuming and acknowledging; an error on a channel closes that channel, not the connection.
- **Exchange.** Producers never write to a queue directly (except through the default exchange, which routes by queue name). An exchange has a type:
  - `direct`: routes to queues whose binding key equals the routing key;
  - `topic`: binding keys are patterns of dot-separated words; `*` matches exactly one word, `#` matches zero or more (`order.*` matches `order.placed`, not `order.item.added`);
  - `fanout`: copies to every bound queue, ignoring the key;
  - `headers`: routes on message header values.
- **Binding.** A rule "queue Q wants messages from exchange X matching key K". Adding a subscriber is adding a queue and a binding; the producer does not change. That is pub/sub.
- **Queue.** Where messages wait. Several consumers on **one** queue are **competing consumers**: each message goes to one of them (work distribution). Several **queues** bound to the same keys each get **their own copy** (fan-out). Real designs use both: one queue per subscribing service, several instances of that service competing on it.

**Delivery and acknowledgement.** RabbitMQ **pushes** messages to consumers. With manual acks (`noAck: false`), a delivered message stays "unacked" and owned by that consumer until it sends:

- `ack`: done, remove it;
- `nack` / `reject` with `requeue: true`: put it back for another delivery;
- `nack` / `reject` with `requeue: false`: drop it, or **dead-letter** it if the queue has a dead-letter exchange.

If the channel or connection closes with unacked messages (the consumer crashed, was killed, lost the network), the broker **returns them to the queue** and redelivers them with `redelivered: true`. In today's run, consumer 1 received `evt-1`, closed its channel without acking, and consumer 2 then got `evt-1 redelivered=true`. That is the whole basis of at-least-once delivery (Day 122): nothing is lost, but the same message can be processed twice if the first consumer had done the work before it died.

**Prefetch** (`channel.prefetch(n)`) caps how many unacked messages a consumer may hold. Without it the broker pushes everything it has to the first consumer, which then holds thousands of messages in memory while its siblings idle. Low values (1–10) give fair distribution for slow handlers; higher values give throughput for fast ones.

**Durability is four separate switches**, and you need all of them to survive a broker restart:

1. a **durable** exchange and queue (`durable: true`), so the definitions survive;
2. **persistent** messages (`persistent: true`, delivery mode 2), so the content is written to disk;
3. **publisher confirms** (`createConfirmChannel()` + `waitForConfirms()`), so the producer knows the broker has taken responsibility. Without confirms, `publish()` returning `true` only means the bytes went into the client's buffer;
4. a **replicated** queue type on a cluster, so losing one node does not lose the queue.

**Queue types.** *Classic* queues are the original single-node queues. *Quorum* queues (`x-queue-type: quorum`) are replicated with the Raft consensus protocol, are durable by definition, and track a delivery count per message; they are the recommended type for data you care about. *Streams* are an append-only log type inside RabbitMQ, with Kafka-like replay.

**Dead-lettering.** A queue with a dead-letter exchange (`deadLetterExchange` in amqplib's `assertQueue` options, or `x-dead-letter-exchange`) republishes a message there when it is rejected without requeue, expires (TTL), overflows a length limit, or exceeds a quorum queue's **delivery limit**. The dead-lettered copy carries headers such as `x-first-death-reason` and `x-first-death-queue`. In today's run the DLQ received `evt-3` with `x-first-death-reason=rejected` and `x-first-death-queue=d121.notifications`.

**The delivery-limit trap (measured).** A quorum queue with `x-delivery-limit: 3` and a poison message:

| What the consumer did on each failure | `x-delivery-count` seen | Result |
| ------------------------------------- | ----------------------- | ------ |
| Closed the channel without ack (crash) | 0, 1, 2, 3 | dead-lettered after the 4th delivery |
| `reject(msg, true)` | 0, 1, 2, 3 | dead-lettered after the 4th delivery |
| `nack(msg, false, true)` | 0, 0, 0, … | **redelivered about 400 times in 1.5 s**, never dead-lettered |

Since RabbitMQ 4.3, an explicit return with `basic.nack` and `requeue: true` no longer counts toward the delivery limit (the documentation says unlimited explicit returns "via `nack` … are now allowed without counting towards the delivery limit"); `basic.reject` and crashes still count. A consumer written for older versions that relied on `nack` + requeue to reach the limit becomes a hot loop that burns CPU and blocks the queue. The safe pattern: count attempts yourself and finish with `nack(msg, false, false)` (dead-letter now), or use `reject` when you want the broker's limit to apply. Since 4.0 the default delivery limit for quorum queues is 20, and dead-lettering from quorum queues is **at-most-once** by default (a `dead-letter-strategy` of `at-least-once` exists, with extra requirements).

**Unroutable messages (measured).** A message whose routing key matches no binding is **dropped**, and with a confirm channel the broker still **confirms** it: the confirm means "I took responsibility", not "a queue has it". In today's run, publishing `payment.refunded` with no matching binding was confirmed and vanished. With `mandatory: true`, the broker sent the message back (`return` event, `NO_ROUTE`) before confirming. An outbox relay should publish with `mandatory: true` and treat a return as a failure, or configure an alternate exchange that catches unroutable messages.

**Ordering.** One queue is FIFO for a single consumer that never requeues. Ordering breaks as soon as there are several competing consumers (they process in parallel), or a message is requeued (it goes back while later ones proceed), or the publisher publishes from several channels. If order matters per entity, use a single active consumer per queue (`x-single-active-consumer`), or route by entity to a fixed queue (the consistent-hash exchange plugin), or make consumers tolerate reordering with versions (Day 122).

### Kafka: a partitioned, replicated log

```text
topic "orders", 3 partitions                         consumer group "billing"
partition 0: [o-1 placed][o-2 placed][o-1 paid][o-2 paid][o-1 fulfilled] ──► consumer 2 (committed offset 5)
partition 1: [o-3 placed][o-3 cancelled][o-4 placed]                    ──► consumer 2 (committed offset 3)
partition 2: [o-5 placed]                                                ──► consumer 1 (committed offset 0, lag 1)
             offset 0      1             2          3          4
```

- **Topic and partitions.** A topic is split into partitions; each partition is an **append-only log** in which every record gets a sequential **offset**. Partitions are the unit of parallelism, ordering and replication.
- **Keys decide partitions.** A producer that sets a key (`orderId`) sends all records with that key to the same partition (by default, a hash of the key modulo the partition count). Today's run: `o-1` and `o-2` landed in partition 0, `o-3` and `o-4` in partition 1, and each order's events came out in the order they were produced. Without a key, records are spread across partitions and there is no ordering between them.
- **Ordering is per partition only.** There is no global order across a topic. Adding partitions later changes the key-to-partition mapping, so events of one key can end up in two partitions and be read out of order around the change.
- **Retention, not deletion on read.** Records stay for a configured time or size (the broker default is 7 days), whether or not anyone read them. A **compacted** topic instead keeps the latest record per key, which turns it into a changelog of current state.
- **Consumer groups.** Consumers sharing a `group.id` split the partitions between them: each partition is read by **exactly one** consumer of the group at a time. Different groups each read everything independently, which is how Kafka does pub/sub. In today's run, two console consumers in group `billing` were assigned partitions {0, 1} and {2}. The consequence: **parallelism is capped by the number of partitions**. A fourth consumer on a 3-partition topic sits idle.
- **Offsets are the consumer's bookmark.** The group commits the offset of the next record to read, per partition. On restart or rebalance, consumption resumes from the committed offset. Commit **after** processing and you get at-least-once (a crash in between replays the records); commit **before** and you get at-most-once. Lag (log-end offset minus committed offset) is the key health metric: after both consumers left and two records were produced, `kafka-consumer-groups.sh --describe` showed lag 1 on partitions 0 and 2.
- **Rebalancing.** When consumers join, leave or stop polling for too long, partitions are reassigned. Records in flight on the old owner may be processed again by the new one. Kafka 4.0 also removed ZooKeeper entirely: clusters run in KRaft mode, with metadata managed by Kafka's own Raft-based controllers.
- **Replication and durability.** Each partition has a leader and followers (`replication.factor`, typically 3). The in-sync replica set (ISR) is the followers caught up with the leader. A producer with `acks=all` gets an acknowledgement only when all in-sync replicas have the record, and `min.insync.replicas=2` makes the broker refuse writes when fewer replicas are in sync, trading availability for durability. The Java client has defaulted to `acks=all` with the idempotent producer enabled since Kafka 3.0.
- **Replay.** Because the log is kept, a consumer group can reset its offsets (to the beginning, a timestamp, a specific offset) and rebuild a projection, or a new service can read history it was not around for. That is something a RabbitMQ classic or quorum queue cannot do.

### Choosing

| Need | RabbitMQ | Kafka | BullMQ (Redis) |
| ---- | -------- | ----- | -------------- |
| Route messages by type to many subscribers with flexible rules | **best**: exchanges and bindings | topics per type; filtering in consumers | no |
| Per-message acks, retries, dead-lettering, priorities, TTL | **built in** | per offset, not per message; retries and DLQs are application patterns | **built in**, plus delays and repeatable jobs |
| Replay history, rebuild projections, add consumers that read the past | streams only | **core feature** | no |
| Very high throughput, long retention, event streaming pipelines | good | **built for it** | limited by Redis memory |
| Strict ordering per key with parallelism | single active consumer, or hash routing | **per partition by key** | per queue, one worker |
| Operating cost for a small team | moderate | high (managed services help) | low if you already run Redis |
| Already in Stockroom | from today (experiment) | no | yes, since Day 85 |

Rules of thumb for an interview: **jobs** (send this email, resize this image) suit a job queue or RabbitMQ; **integration events between services with flexible routing** suit RabbitMQ; **event streams, replay, analytics, high volume, many independent readers** suit Kafka. Every one of them delivers **at least once** in practice, so every consumer must be idempotent (Day 122).

### Node clients

- RabbitMQ: **`amqplib`** (the course's choice). Version 2 bundles its own TypeScript types (since 1.2.0, so `@types/amqplib` is not needed) and has built-in connection recovery (`connect(url, { recovery: { … } })`, since 1.1.0) with backoff and jitter. Without recovery, a dropped connection emits `close`/`error` and your code must reconnect and re-declare its topology.
- Kafka: the course does not install a Kafka client. The common choices are Confluent's `@confluentinc/kafka-javascript` and the older KafkaJS.

> Verify: the maintenance status of KafkaJS and the recommended Node client before choosing one for production (check the projects' repositories and Confluent's documentation).

## Code (20 min)

Start the brokers (the lab's compose file gets RabbitMQ in the Build; Kafka is only used here). The demos declare their own `d121.*` exchange and queues, so they never touch Stockroom's topology:

```bash
docker run -d --name rabbit-demo -p 5674:5672 -p 15674:15672 rabbitmq:4-management-alpine   # not the lab broker (5673)
docker run -d --name kafka -p 9092:9092 apache/kafka:latest
npm i amqplib && npm i -D tsx typescript @types/node
```

### RabbitMQ: routing, confirms, crash, dead-letter

```ts
// d121/rabbit-demo.ts: topic routing, publisher confirms, manual acks, redelivery after a crash, dead-lettering.
import amqp from 'amqplib';

const URL = process.env.AMQP_URL ?? 'amqp://guest:guest@localhost:5674';
const EX = 'd121.events';                       // topic exchange: routing key = event type
const DLX = 'd121.dlx';                         // dead-letter exchange

async function setup(ch: amqp.Channel) {
  await ch.assertExchange(EX, 'topic', { durable: true });
  await ch.assertExchange(DLX, 'fanout', { durable: true });
  await ch.assertQueue('d121.notifications.dlq', { durable: true, arguments: { 'x-queue-type': 'quorum' } });
  await ch.bindQueue('d121.notifications.dlq', DLX, '');
  await ch.assertQueue('d121.notifications', {             // quorum queue: replicated on a cluster, counts failed deliveries
    durable: true,
    deadLetterExchange: DLX,
    arguments: { 'x-queue-type': 'quorum', 'x-delivery-limit': 3 },
  });
  await ch.bindQueue('d121.notifications', EX, 'order.*');  // order.placed, order.paid, ... (one word after "order.")
  await ch.assertQueue('d121.reporting', { durable: true, arguments: { 'x-queue-type': 'quorum' } });
  await ch.bindQueue('d121.reporting', EX, '#');            // every event
  for (const q of ['d121.notifications', 'd121.reporting', 'd121.notifications.dlq']) await ch.purgeQueue(q);
}

async function main() {
  const conn = await amqp.connect(URL);
  const ch = await conn.createConfirmChannel();       // the broker confirms each publish once it has stored it
  await setup(ch);

  const events = [
    { id: 'evt-1', type: 'order.placed', payload: { orderId: 'o-1' } },
    { id: 'evt-2', type: 'stock.changed', payload: { productId: 1, onHand: 7 } },
    { id: 'evt-3', type: 'order.placed', payload: { orderId: 'poison' } },
  ];
  for (const e of events) {
    ch.publish(EX, e.type, Buffer.from(JSON.stringify(e)), {
      persistent: true, messageId: e.id, type: e.type, contentType: 'application/json',
    });
  }
  await ch.waitForConfirms();
  console.log('published 3, all confirmed');
  for (const q of ['d121.notifications', 'd121.reporting']) console.log(`queue ${q}: ${(await ch.checkQueue(q)).messageCount} ready`);

  // Consumer 1 "crashes": it receives evt-1 and closes its channel without acking.
  const c1 = await conn.createChannel();
  await c1.prefetch(1);
  await new Promise<void>((resolve) => {
    void c1.consume('d121.notifications', (msg) => {
      if (!msg) return;
      console.log(`consumer-1 got ${msg.properties.messageId} redelivered=${msg.fields.redelivered}: crash before ack`);
      void c1.close().then(resolve);                  // the unacked message returns to the queue
    }, { noAck: false });
  });

  // Consumer 2: acks good messages; for the poison one, requeues twice and then rejects without requeue.
  const c2 = await conn.createChannel();
  await c2.prefetch(10);
  const log: string[] = [];
  const attempts = new Map<string, number>();
  await c2.consume('d121.notifications', (msg) => {
    if (!msg) return;
    const id = String(msg.properties.messageId);
    const body = JSON.parse(msg.content.toString()) as { payload: { orderId: string } };
    log.push(`${id} redelivered=${msg.fields.redelivered} x-delivery-count=${msg.properties.headers?.['x-delivery-count'] ?? 0}`);
    if (body.payload.orderId !== 'poison') { c2.ack(msg); return; }
    const n = (attempts.get(id) ?? 0) + 1;
    attempts.set(id, n);
    c2.nack(msg, false, n < 3);                       // requeue=false on the 3rd try: dead-lettered to DLX
  });
  await new Promise((r) => setTimeout(r, 1000));
  console.log('consumer-2 deliveries:\n  ' + log.join('\n  '));
  const dead = await c2.get('d121.notifications.dlq', { noAck: true });
  if (dead) {
    const h = dead.properties.headers ?? {};
    console.log(`DLQ got ${dead.properties.messageId}: x-first-death-reason=${h['x-first-death-reason']} x-first-death-queue=${h['x-first-death-queue']}`);
  }
  for (const q of ['d121.notifications', 'd121.reporting', 'd121.notifications.dlq']) console.log(`queue ${q}: ${(await c2.checkQueue(q)).messageCount} ready`);
  await conn.close();
}
main().catch((e) => { console.error(e); process.exit(1); });
```

Run: `npx tsx d121/rabbit-demo.ts`. Output:

```text
published 3, all confirmed
queue d121.notifications: 2 ready
queue d121.reporting: 3 ready
consumer-1 got evt-1 redelivered=false: crash before ack
consumer-2 deliveries:
  evt-1 redelivered=true x-delivery-count=1
  evt-3 redelivered=false x-delivery-count=0
  evt-3 redelivered=true x-delivery-count=0
  evt-3 redelivered=true x-delivery-count=0
DLQ got evt-3: x-first-death-reason=rejected x-first-death-queue=d121.notifications
queue d121.notifications: 0 ready
queue d121.reporting: 3 ready
queue d121.notifications.dlq: 0 ready
```

Read it line by line: routing put the two `order.*` events in `d121.notifications` and all three in `d121.reporting` (fan-out by binding); the crash returned `evt-1` with `redelivered=true` and a delivery count of 1; the two `nack` requeues did **not** raise the poison message's delivery count; the final `requeue: false` sent it to the DLQ (the last line reads 0 because `get` with `noAck` just took it).

The first version of this demo used `nack(msg, false, true)` on every failure and relied on `x-delivery-limit: 3`. It printed about 400 deliveries of `evt-3`, all with `x-delivery-count=0`, in 1.5 seconds, and nothing reached the DLQ. Replacing `nack` with `reject(msg, true)` gave counts 0, 1, 2, 3 and a dead-lettered message, as did four crashes in a row.

### The unroutable message

```ts
// d121/unroutable.ts: a confirm is not a delivery. Run it after rabbit-demo.ts, which declares the d121.* objects.
import amqp from 'amqplib';
const conn = await amqp.connect(process.env.AMQP_URL ?? 'amqp://guest:guest@localhost:5674');
const ch = await conn.createConfirmChannel();
ch.on('return', (m) => console.log(`returned by broker: routingKey=${m.fields.routingKey} replyText=${(m.fields as { replyText?: string }).replyText}`));
const before = (await ch.checkQueue('d121.reporting')).messageCount;
await ch.unbindQueue('d121.reporting', 'd121.events', '#');                 // now nothing matches "payment.refunded"
ch.publish('d121.events', 'payment.refunded', Buffer.from('{}'), { persistent: true });
await ch.waitForConfirms(); console.log('without mandatory: confirmed (acked) by the broker');
ch.publish('d121.events', 'payment.refunded', Buffer.from('{}'), { persistent: true, mandatory: true });
await ch.waitForConfirms(); console.log('with mandatory: confirmed too');
await new Promise((r) => setTimeout(r, 200));
console.log('reporting queue grew by', (await ch.checkQueue('d121.reporting')).messageCount - before);
await ch.bindQueue('d121.reporting', 'd121.events', '#');
await conn.close();
```

```text
without mandatory: confirmed (acked) by the broker
returned by broker: routingKey=payment.refunded replyText=NO_ROUTE
with mandatory: confirmed too
reporting queue grew by 0
```

### Kafka: partitions, keys, a consumer group, lag

The `apache/kafka` image ships the command-line tools in `/opt/kafka/bin`. (In Git Bash on Windows, set `MSYS_NO_PATHCONV=1` first, or the shell rewrites `/opt/...` into a Windows path.)

```bash
K="docker exec -i kafka /opt/kafka/bin"; S="--bootstrap-server localhost:9092"
$K/kafka-topics.sh $S --create --topic orders --partitions 3 --replication-factor 1
printf 'o-1:placed\no-2:placed\no-1:paid\no-3:placed\no-2:paid\no-1:fulfilled\no-3:cancelled\no-4:placed\n' \
  | $K/kafka-console-producer.sh $S --topic orders --reader-property parse.key=true --reader-property key.separator=:
$K/kafka-console-consumer.sh $S --topic orders --from-beginning --timeout-ms 6000 \
  --formatter-property print.partition=true --formatter-property print.offset=true --formatter-property print.key=true
```

```text
Created topic orders.
Partition:0	Offset:0	o-1	placed
Partition:0	Offset:1	o-2	placed
Partition:0	Offset:2	o-1	paid
Partition:0	Offset:3	o-2	paid
Partition:0	Offset:4	o-1	fulfilled
Partition:1	Offset:0	o-3	placed
Partition:1	Offset:1	o-3	cancelled
Partition:1	Offset:2	o-4	placed
```

Then two consumers in one group, and the group's view:

```bash
for n in 1 2; do $K/kafka-console-consumer.sh $S --topic orders --group billing --from-beginning --timeout-ms 12000 & done
sleep 8; $K/kafka-consumer-groups.sh $S --describe --group billing
wait
printf 'o-1:refunded\no-5:placed\n' | $K/kafka-console-producer.sh $S --topic orders --reader-property parse.key=true --reader-property key.separator=:
$K/kafka-consumer-groups.sh $S --describe --group billing
```

```text
TOPIC   PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG  CONSUMER-ID
orders  0          -               5               -    console-consumer-2523af2c-…
orders  1          -               3               -    console-consumer-2523af2c-…
orders  2          -               0               -    console-consumer-d0bce90e-…

(after both consumers exited and two more records were produced)
TOPIC   PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
orders  0          5               6               1
orders  1          3               3               0
orders  2          0               1               1
```

What it shows: each key stays in one partition and in order; the group gave partitions 0 and 1 to one consumer and partition 2 (empty at that moment) to the other, so one consumer did all the work, a direct effect of key distribution; offsets were not yet committed while the consumers were reading (`-`), then committed as 5 and 3; new records appear as lag until a member of the group reads them. Kafka version printed by `kafka-topics.sh --version`: 4.3.1.

## Build (20 min)

**Goal:** Stockroom's compose file runs RabbitMQ; `experiments/rabbitmq/` declares Stockroom's event topology, publishes `order.placed` with confirms and `mandatory`, and consumes it with manual acks, prefetch and dead-lettering; you have watched a crash cause a redelivery and a poison message reach the DLQ.

**Steps**

1. **Compose.** Add a `rabbitmq` service: image `rabbitmq:4-management-alpine`, ports `5673:5672` and `15673:15672` (the lab keeps non-default host ports, like Postgres on 5433), `RABBITMQ_DEFAULT_USER=stockroom`, `RABBITMQ_DEFAULT_PASS=stockroom`, a named volume on `/var/lib/rabbitmq`, and a healthcheck `rabbitmq-diagnostics -q ping`.
2. **Config.** Add `AMQP_URL` (example `amqp://stockroom:stockroom@localhost:5673`) to `src/config/env.ts` as optional for now, and to `.env.example`. Install `amqplib` (no `@types` package: it ships its own types).
3. **`experiments/rabbitmq/topology.ts`**: one exported `assertTopology(ch)` that declares the durable topic exchange `stockroom.events`, the fanout `stockroom.dlx`, and two quorum queues with their DLQs: `notifications` (bound to `order.*`) and `order-summary` (bound to `order.#`; Day 124 consumes it). Each main queue gets `deadLetterExchange` and `x-delivery-limit: 5`. Each DLQ is bound to the DLX with the main queue's name as routing key, so one DLX serves several queues (make the DLX `direct` and set `deadLetterRoutingKey` per queue).
4. **`experiments/rabbitmq/publish.ts`**: reads the newest row of `outbox_events` (Stockroom has written `order.placed` rows since Day 47) and publishes it with `persistent`, `mandatory`, `messageId` = `String(row.id)` for now, `type`, `contentType: 'application/json'` and a `timestamp`. It waits for the confirm, logs any `return`, and exits non-zero on a return.
5. **`experiments/rabbitmq/consume.ts`**: `--queue notifications --prefetch 5 [--crash-after 1] [--fail-order <id>]`. It logs each delivery with `redelivered` and `x-delivery-count`, acks on success, and on failure counts attempts per `messageId` in memory, requeueing with `reject(msg, true)` (counted by the broker) until the third attempt, then `nack(msg, false, false)`. `--crash-after 1` calls `process.exit(1)` after receiving the first message, before acking.
6. **Look at it.** Open the management UI on `http://localhost:15673` (user `stockroom`) and find the exchange, the bindings, the queue types and the message rates.

**Acceptance criteria**

```bash
docker compose up -d rabbitmq && docker compose ps rabbitmq                    # healthy
npx tsx experiments/rabbitmq/publish.ts                                        # "confirmed order.placed id=<n>", exit 0
sleep 5; docker compose exec rabbitmq rabbitmqctl list_queues name type messages   # notifications quorum 1, order-summary quorum 1, both DLQs 0
                                                                               # (quorum queue counts refresh after a few seconds; right after the publish it showed 0)
npx tsx experiments/rabbitmq/consume.ts --queue notifications --crash-after 1  # prints the message, exits 1 without ack
npx tsx experiments/rabbitmq/consume.ts --queue notifications                  # same message, redelivered=true x-delivery-count=1, acked
docker compose exec rabbitmq rabbitmqctl list_queues name messages             # notifications 0
STOCKROOM_ROUTING_KEY=payment.refunded npx tsx experiments/rabbitmq/publish.ts # "returned: NO_ROUTE", exit 1
npx tsx experiments/rabbitmq/publish.ts && npx tsx experiments/rabbitmq/consume.ts --queue notifications --fail-order <that order id>
docker compose exec rabbitmq rabbitmqctl list_queues name messages             # notifications.dlq 1
```

<details>
<summary>Solution</summary>

```ts
// experiments/rabbitmq/topology.ts
import type { Channel } from 'amqplib';

export const EVENTS = 'stockroom.events';
export const DLX = 'stockroom.dlx';
export const QUEUES = { notifications: 'order.*', 'order-summary': 'order.#' } as const;

export async function assertTopology(ch: Channel): Promise<void> {
  await ch.assertExchange(EVENTS, 'topic', { durable: true });
  await ch.assertExchange(DLX, 'direct', { durable: true });
  for (const [queue, pattern] of Object.entries(QUEUES)) {
    const dlq = `${queue}.dlq`;
    await ch.assertQueue(dlq, { durable: true, arguments: { 'x-queue-type': 'quorum' } });
    await ch.bindQueue(dlq, DLX, queue);                                   // DLX routes by the source queue's name
    await ch.assertQueue(queue, {
      durable: true,
      deadLetterExchange: DLX,
      deadLetterRoutingKey: queue,
      arguments: { 'x-queue-type': 'quorum', 'x-delivery-limit': 5 },
    });
    await ch.bindQueue(queue, EVENTS, pattern);
  }
}
```

```ts
// experiments/rabbitmq/publish.ts
import amqp from 'amqplib';
import pg from 'pg';
import { assertTopology, EVENTS } from './topology.js';

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
const { rows } = await pool.query('select id, type, payload, created_at from outbox_events order by id desc limit 1');
await pool.end();
if (!rows[0]) { console.error('no outbox rows: place an order first'); process.exit(1); }
const row = rows[0];
const routingKey = process.env.STOCKROOM_ROUTING_KEY ?? row.type;

const conn = await amqp.connect(process.env.AMQP_URL ?? 'amqp://stockroom:stockroom@localhost:5673');
const ch = await conn.createConfirmChannel();
await assertTopology(ch);
let returned = false;
ch.on('return', (m) => { returned = true; console.error(`returned: ${(m.fields as { replyText?: string }).replyText} (${m.fields.routingKey})`); });
ch.publish(EVENTS, routingKey, Buffer.from(JSON.stringify(row.payload)), {
  persistent: true, mandatory: true, messageId: String(row.id), type: row.type,
  contentType: 'application/json', timestamp: Math.floor(new Date(row.created_at).getTime() / 1000),
});
await ch.waitForConfirms();                    // a return arrives before the confirm for the same message
if (!returned) console.log(`confirmed ${routingKey} id=${row.id}`);
await conn.close();
process.exit(returned ? 1 : 0);
```

```ts
// experiments/rabbitmq/consume.ts
import amqp from 'amqplib';
import { parseArgs } from 'node:util';
import { assertTopology } from './topology.js';

const { values } = parseArgs({ options: {
  queue: { type: 'string', default: 'notifications' }, prefetch: { type: 'string', default: '5' },
  'crash-after': { type: 'string' }, 'fail-order': { type: 'string' },
} });
const conn = await amqp.connect(process.env.AMQP_URL ?? 'amqp://stockroom:stockroom@localhost:5673');
const ch = await conn.createChannel();
await assertTopology(ch);
await ch.prefetch(Number(values.prefetch));
const attempts = new Map<string, number>();
let received = 0;

await ch.consume(values.queue!, (msg) => {
  if (!msg) { console.error('consumer cancelled by the broker'); process.exit(2); }
  received++;
  const id = String(msg.properties.messageId);
  const body = JSON.parse(msg.content.toString()) as { orderId?: string };
  console.log(`${msg.fields.routingKey} id=${id} redelivered=${msg.fields.redelivered} x-delivery-count=${msg.properties.headers?.['x-delivery-count'] ?? 0}`);
  if (values['crash-after'] && received >= Number(values['crash-after'])) process.exit(1);   // no ack: the broker redelivers
  if (body.orderId && body.orderId === values['fail-order']) {
    const n = (attempts.get(id) ?? 0) + 1;
    attempts.set(id, n);
    if (n < 3) ch.reject(msg, true);           // counted toward x-delivery-limit (nack+requeue is not, since 4.3)
    else ch.nack(msg, false, false);           // give up: dead-letter now
    return;
  }
  ch.ack(msg);
}, { noAck: false });
console.log(`consuming ${values.queue}; Ctrl+C to stop`);
```

Notes:

- `process.exit(1)` inside the handler is a real crash from the broker's point of view: the TCP connection drops with an unacked message, which is exactly what happens when a container is killed.
- The `return` event arrives before the confirm of the same message, so checking a flag after `waitForConfirms()` is reliable.
- `messageId = String(row.id)` is a stopgap: Day 123 adds a stable `event_id uuid` to the outbox and uses it.

</details>

## Pitfalls

- **Auto-ack (`noAck: true`) for work that matters**: the message is gone from the broker the moment it is sent, so a crash loses it.
- **No prefetch**: one consumer receives the whole backlog into memory while the others idle.
- **Durability by halves**: a durable queue with non-persistent messages, or persistent messages without publisher confirms; each loses data in a different crash.
- **Trusting a confirm as delivery**: unroutable messages are confirmed and dropped unless you publish with `mandatory` (or configure an alternate exchange).
- **`nack` with requeue as the retry mechanism on RabbitMQ 4.3+**: it no longer counts toward the delivery limit, so a poison message loops forever at full speed.
- **Requeue loops in general**: an immediately requeued failure is retried in microseconds; there is no backoff. Use dead-letter queues with TTL for delayed retries, or count and give up.
- **One connection per publish**: connections are expensive (TCP, TLS, AMQP handshake); open one per process and reuse channels.
- **Kafka: more consumers than partitions**, expecting more throughput: the extra consumers idle.
- **Kafka: adding partitions to a keyed topic** without a plan: the key-to-partition mapping changes and per-key order breaks around the change.
- **Kafka: committing offsets before processing** (or auto-commit with asynchronous processing): a crash skips records, which is at-most-once.
- **Expecting global ordering** from either system.

## Interview corner

**1. [J] What is the difference between a queue and a topic (pub/sub)?**
A queue delivers each message to one of its consumers, which share the work. Pub/sub delivers each message to every subscriber. RabbitMQ builds both from the same parts: one queue with competing consumers is work distribution, and several queues bound to one exchange each get a copy. Kafka does pub/sub with consumer groups: each group reads everything, and inside a group the partitions are split.
*Follow-up: how do you add a new subscriber in RabbitMQ?* Declare a new queue and bind it to the exchange with the keys it wants; the publisher does not change.

**2. [J] What does acknowledging a message mean, and what happens if the consumer crashes before it?**
The ack tells the broker the message has been handled and can be removed. Until then it is unacked and owned by that consumer. If the channel or connection closes first, RabbitMQ puts it back in the queue and redelivers it with `redelivered` set, so it is not lost but may be processed twice.
*Follow-up: what is the consequence for the handler?* It must be idempotent, because "processed but not acked" is a normal state after a crash.

**3. [M] Walk me through RabbitMQ exchanges and routing.**
Producers publish to an exchange with a routing key. A direct exchange routes to queues whose binding key equals the routing key; a topic exchange matches dot-separated patterns with `*` for one word and `#` for zero or more; fanout copies to all bound queues; headers routes on header values. Queues are bound to exchanges, consumers read queues. A message matching no binding is dropped, unless it is published with `mandatory` (returned) or the exchange has an alternate exchange.
*Follow-up: does a publisher confirm prove the message is in a queue?* No. I measured an unroutable message being confirmed and dropped; only `mandatory` made the broker return it.

**4. [M] How do you make sure RabbitMQ does not lose a message?**
Durable exchange and queue, persistent messages, publisher confirms so the producer knows the broker has it (and retries if not), `mandatory` or an alternate exchange for routing mistakes, replicated quorum queues on a cluster, and manual acks after processing on the consumer side. Even then, delivery is at least once, so consumers are idempotent.
*Follow-up: and the producer side, if the app crashes before publishing?* That is the dual-write problem; the transactional outbox (Day 123) solves it.

**5. [M] Explain Kafka partitions and consumer groups. What limits a consumer group's parallelism?**
A topic is split into partitions, each an append-only log with offsets. Records with the same key go to the same partition, so they keep their order. In a consumer group each partition is read by exactly one consumer at a time, and the group commits offsets per partition. So parallelism is capped by the partition count: with 3 partitions, a fourth consumer in the group idles.
*Follow-up: how is ordering guaranteed?* Only within a partition. Choose the key as the entity whose events must stay ordered, such as the order id.

**6. [S] RabbitMQ or Kafka for Stockroom's order events? Defend it.**
RabbitMQ. The volume is modest, the consumers are a handful of services that want routing by event type, per-message acks, dead-lettering and delayed retries, and the team already runs small infrastructure. Kafka would be the choice if we needed to replay history to build new projections, very high throughput, long retention, or a data platform reading the same stream. Both are at-least-once in practice, so consumers are idempotent either way, and an outbox feeds either one.
*Follow-up: what would make you switch?* A need to rebuild read models from history or onboard consumers that must read the past; RabbitMQ streams cover some of it, Kafka covers it natively.

**7. [S] A poison message keeps being redelivered and blocks your queue. What happened and how do you fix it?**
The handler fails deterministically and the message is requeued at once each time, so it is redelivered forever at full speed, and with a single active consumer or ordered processing it blocks everything behind it. On RabbitMQ 4.3 and later, `nack` with requeue does not even count toward a quorum queue's delivery limit; I measured about 400 deliveries in 1.5 seconds with the count stuck at 0. Fix: classify errors, count attempts (or use `reject`, which counts), dead-letter after a few attempts with the error attached, alert on DLQ depth, and use delayed retries for transient failures.
*Follow-up: how do you do a delayed retry in RabbitMQ?* Dead-letter to a retry queue with a message TTL whose own dead-letter exchange routes back to the main queue, one queue per delay step.

**8. [S] How does Kafka achieve durability, and what does `acks=all` with `min.insync.replicas=2` trade?**
Each partition is replicated to several brokers; the leader takes writes and followers in the in-sync replica set copy them. With `acks=all` the producer is acknowledged only when all in-sync replicas have the record; with `min.insync.replicas=2` the leader refuses writes when fewer than two replicas are in sync. That trades availability for durability: with replication factor 3, one broker can fail and writes continue; with two down, producers get errors instead of silently writing to a single copy.
*Follow-up: what does `acks=1` risk?* Losing records that only the leader had when it fails before followers copy them.

## In a real codebase

This repository uses no message broker. Its background work runs as Temporal workflows ([src/temporal/](../../../../src/temporal/)), which persist workflow state in the Temporal server and retry activities, so the "queue" is Temporal's task queue rather than RabbitMQ or Kafka. Temporal's activities are delivered at least once too: [src/temporal/activities/sync-run.activities.ts](../../../../src/temporal/activities/sync-run.activities.ts) comments "An activity retry after the row was created but the result was lost: reuse that row", which is the same redelivery problem today's crash test showed, handled by looking up the row the earlier attempt created. The MarketDataHub dependency is consumed over gRPC rather than through events, which fits a client that needs answers now.

## Further reading

- RabbitMQ documentation, quorum queues (delivery limit and poison message handling): https://www.rabbitmq.com/docs/quorum-queues
- RabbitMQ documentation, consumer acknowledgements and publisher confirms: https://www.rabbitmq.com/docs/confirms
- Apache Kafka documentation, design (log, partitions, consumer groups, replication): https://kafka.apache.org/documentation/#design

Next: [Day 122: Delivery semantics; idempotent consumers](day-122-delivery-semantics.md)
