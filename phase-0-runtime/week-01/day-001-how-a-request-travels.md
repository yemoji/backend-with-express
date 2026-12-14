# Day 1: How a request travels

**Day 1 · Phase 0: The server runtime · Week 1 · Level: Junior**

## Goal

By the end of today you can:

- explain, step by step, what happens between typing a URL and receiving a response: DNS, TCP, TLS, HTTP;
- explain what changes in HTTP/1.1, HTTP/2 and HTTP/3 and which problem each version fixes;
- read `curl -v` output line by line and say which layer each line belongs to;
- run a tiny Node server and watch your own request arrive at it.

## Recall (10 min)

This is Day 1, so there is nothing to recall yet. Instead, answer these three questions from what you already know. Write your answers down, then check them at the end of the day. The gap between your answer now and your answer later is the point.

1. What do you think happens between pressing Enter on `https://example.com/products` and the first byte of the response? List the steps you know.
2. What is a port? Why can one machine run many servers at once?
3. What does the "S" in HTTPS add to HTTP?

<details>
<summary>Answers (read after today's lesson)</summary>

1. Parse the URL; resolve the host name to an IP address (DNS); open a TCP connection to that IP and port 443; run the TLS handshake; send an HTTP request over the encrypted connection; the server reads it, runs code, writes a response; the client reads it. Details below.
2. A port is a 16-bit number that the operating system uses to decide which process receives incoming data for an IP address. A server process asks the OS to *listen* on a port; the pair (IP, port) identifies the listening endpoint, so many servers can share a machine as long as they use different ports.
3. TLS: confidentiality (nobody on the path can read the traffic), integrity (nobody can change it unnoticed) and authentication of the server (the certificate proves you reached the real owner of the name).

</details>

## Concept (25 min)

### A request is a conversation between layers

When a program sends an HTTP request, the work is done by a stack of layers, each with one job:

```text
HTTP    what is being asked          GET /products HTTP/1.1
TLS     keep it private, prove who   encrypted records
TCP     reliable ordered bytes       segments, acks, retransmission
IP      get packets to a machine     packets, routing
```

HTTP never worries about lost packets; TCP does. TCP never worries about eavesdroppers; TLS does. This separation is why you can debug a problem by asking "which layer is it?". "Connection refused" is TCP. "Certificate has expired" is TLS. "404" is HTTP.

### Step 1: parse the URL

`https://api.example.com:8443/v1/products?limit=5#top` has these parts:

| Part | Value | Used by |
| ---- | ----- | ------- |
| scheme | `https` | Chooses TLS and the default port (443; `http` uses 80) |
| host | `api.example.com` | DNS lookup, TLS server name, the `Host` header |
| port | `8443` | TCP connection (default if omitted) |
| path | `/v1/products` | The request line, routing on the server |
| query | `limit=5` | The request line, read by your handler |
| fragment | `#top` | **Never sent to the server.** It is for the client only |

Remember the fragment: a server cannot see it, so you cannot route on it.

### Step 2: DNS turns a name into an address

Machines connect to IP addresses, not names. The client asks a resolver:

1. It checks its own caches (application, operating system, `/etc/hosts` or `C:\Windows\System32\drivers\etc\hosts`).
2. It asks a **recursive resolver** (your ISP's, or a public one). That resolver walks the hierarchy if it does not have the answer cached: root servers point to the `.com` servers, which point to the authoritative servers for `example.com`, which return the record.
3. The answer is a set of records: **A** (IPv4), **AAAA** (IPv6), **CNAME** (an alias to another name). Each has a **TTL**, in seconds, saying how long it may be cached.

Why you care as a backend engineer:

- Low TTLs make failover and blue/green switches fast, and make every lookup cost more.
- A service that resolves a database host name only at startup will keep using a dead IP after a failover. Some clients cache for the process lifetime.
- `localhost` usually resolves to both `127.0.0.1` and `::1`. If your server listens only on one of them, a client may try the wrong one first.

DNS usually uses UDP port 53 and costs one or more round trips on a cold lookup. A warm cache costs about nothing.

### Step 3: TCP gives a reliable byte stream

TCP is **connection-oriented**: before data flows, the two ends agree on starting sequence numbers with the **three-way handshake**:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN (seq = x)
    S->>C: SYN-ACK (seq = y, ack = x+1)
    C->>S: ACK (ack = y+1)
    Note over C,S: connection established, 1 round trip spent
    C->>S: data
    S->>C: data
```

What the handshake costs: **one round trip time (RTT)** before the client can send its first byte of data. A client in Europe talking to a server in the US has an RTT of 80–120 ms, so the handshake alone costs that.

What TCP provides after that: bytes arrive in order, exactly once; lost segments are retransmitted; the sender slows down if the receiver or network cannot keep up (flow and congestion control). TCP has no idea where one HTTP message ends and the next begins; it is just a stream of bytes. HTTP has to mark message boundaries itself (with `Content-Length` or chunked encoding, Day 3).

On the server, the OS does the handshake for you. Your process calls `listen(port)`. The kernel completes handshakes and puts finished connections in an **accept queue** (its length is the *backlog*). Your process calls `accept()` to take one off the queue. Node does this for you; each accepted connection becomes a `net.Socket` object. If the queue is full, new connections are dropped or refused. If nothing listens on the port at all, the OS answers the SYN with a reset, and the client sees **"connection refused"** at once. If a firewall silently drops the SYN, the client waits and gets a **timeout**. Those two failures look different and mean different things.

### Step 4: TLS makes the stream private

For `https`, a TLS handshake runs on top of the TCP connection. In TLS 1.3, which is what modern servers use:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (supported ciphers, key share, SNI = host name, ALPN = h2,http/1.1)
    S->>C: ServerHello (chosen cipher, key share), Certificate, Finished
    C->>S: Finished
    Note over C,S: keys derived, 1 round trip spent
    C->>S: encrypted HTTP request
```

The ideas:

- **Key exchange.** Both sides contribute a temporary key share (an ephemeral Diffie–Hellman exchange). From it both derive the same session keys without ever sending the keys. Because the keys are ephemeral, recording the traffic and stealing the server's private key later does not decrypt it (**forward secrecy**).
- **Certificate.** The server sends a certificate chain: its own certificate, signed by an intermediate authority, signed by a root the client already trusts. The client checks the signature chain, that the name in the certificate matches the host it asked for, and that it has not expired. This is what authenticates the server.
- **SNI** (Server Name Indication): the client names the host in the ClientHello, so one IP address can serve many names with different certificates.
- **ALPN** (Application-Layer Protocol Negotiation): in the same message, client and server agree on whether to speak `h2` (HTTP/2) or `http/1.1`. This is how HTTP/2 is chosen over TLS without an extra round trip.
- **Session resumption.** A client that connected before can resume with a ticket and skip some work. TLS 1.3 can send data with the first flight (0-RTT) when resuming, with replay risks that make it unsuitable for non-idempotent requests.

TLS 1.2 needs two round trips for the handshake; TLS 1.3 needs one. Many Node deployments never see TLS at all: a load balancer or reverse proxy terminates it and forwards plain HTTP to Node over a private network. That is why Express has a `trust proxy` setting (Day 17).

### Step 5: HTTP carries the request

Over the secure channel the client sends an HTTP message. In HTTP/1.1 this is plain text:

```text
GET /v1/products?limit=5 HTTP/1.1\r\n
Host: api.example.com\r\n
User-Agent: curl/8.5.0\r\n
Accept: */*\r\n
\r\n
```

The first line is the **request line** (method, target, version). Then header lines, each ending with CRLF (`\r\n`). A blank line ends the headers. A body, if any, follows. The server replies with a **status line**, headers, a blank line and a body:

```text
HTTP/1.1 200 OK\r\n
Content-Type: application/json\r\n
Content-Length: 15\r\n
\r\n
{"status":"ok"}
```

Today you will type such a request by hand over a raw TCP socket. HTTP is not magic. It is a text format agreed between two programs.

### The total cost of a cold request

For `https://` to a fresh host with a cold cache and TLS 1.3, before the response starts to arrive:

```text
DNS lookup        1 RTT (to the resolver, more if its cache is cold)
TCP handshake     1 RTT
TLS 1.3 handshake 1 RTT
HTTP request      1 RTT (request out, first byte back) + server processing time
```

With an RTT of 100 ms, the user waits about 400 ms plus processing before the first byte. Almost everything that follows in this course about connection reuse and pooling comes from this arithmetic: **setting up a connection is expensive, using an existing one is cheap.**

### HTTP/1.1: persistent connections, one request at a time

HTTP/1.0 closed the connection after each response. HTTP/1.1 made connections **persistent (keep-alive)** by default: after a response, the same TCP+TLS connection can carry the next request. This removes the setup cost for later requests.

But on one connection, HTTP/1.1 handles requests **strictly in order**: send a request, wait for its complete response, send the next. If the first response is slow, everything behind it waits: **head-of-line (HOL) blocking** at the HTTP level. (Pipelining, sending several requests without waiting, exists in the spec but is broken in practice and unused.) Clients work around this by opening several connections per host, typically six, which multiplies the setup cost and the load on the server.

### HTTP/2: many streams on one connection

HTTP/2 keeps the same meaning (methods, status codes, headers) but changes the encoding:

- **Binary framing.** Messages are split into frames, each tagged with a stream id.
- **Multiplexing.** Many requests and responses are in flight on one connection, as interleaved streams. A slow response does not block a fast one at the HTTP level.
- **Header compression (HPACK).** Repeated headers such as `Cookie` or `User-Agent` are sent as small indexes after the first time.
- Server push existed in the spec; browsers have removed it, so ignore it.

HTTP/2 does not make one request faster. It makes many concurrent requests cheaper. A weakness remains: all streams share one TCP connection. If one packet is lost, TCP holds back *all* later bytes until the retransmission arrives, so every stream stalls: **HOL blocking at the TCP level.**

Node's `http` module speaks HTTP/1.1. HTTP/2 is available in `node:http2`. In practice, Node services sit behind a proxy that speaks HTTP/2 or HTTP/3 to clients and HTTP/1.1 to Node. This course uses HTTP/1.1 between you and your server.

### HTTP/3: HTTP over QUIC

HTTP/3 replaces TCP with **QUIC**, a transport built on UDP. QUIC has its own reliable streams, so a lost packet delays only the stream it belongs to. It builds TLS 1.3 into the transport, so setup takes one round trip combined (zero when resuming), and connections survive a client changing networks, because they are identified by a connection id and not by IP address and port. The costs: UDP is sometimes blocked or throttled by networks, and QUIC handling uses more CPU than TCP, which is mostly in kernel and hardware-assisted today.

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
| - | -------- | ------ | ------ |
| Transport | TCP | TCP | QUIC (UDP) |
| Format | Text | Binary frames | Binary frames |
| Concurrency on one connection | One request at a time | Multiplexed streams | Multiplexed streams |
| HOL blocking | HTTP level | TCP level | None across streams |
| Setup (TLS 1.3) | TCP + TLS: 2 RTT | TCP + TLS: 2 RTT | 1 RTT (0 on resume) |

### Where your server sits in all this

Your Express app deals with the last step only: it receives a parsed HTTP request and writes a response. Everything below is done by the operating system, a reverse proxy, or Node's `http` module. But when something is slow or fails, you must know which step to blame. Latency of 300 ms might be DNS, a cold TLS handshake, a slow query, or an overloaded event loop. Tools tell you which:

```bash
curl -o /dev/null -s -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' https://example.com
```

The numbers are cumulative seconds from the start. `connect - dns` is the TCP handshake, `tls - connect` is the TLS handshake, `ttfb - tls` is the request round trip plus server time.

## Code

### A tiny server

Create `~/express-lab/stockroom/day01/server.mjs`:

```js
import http from 'node:http';

const server = http.createServer((req, res) => {
  console.log(`${req.method} ${req.url} HTTP/${req.httpVersion}`);
  res.setHeader('Content-Type', 'application/json');
  res.end(JSON.stringify({ status: 'ok' }));
});

server.listen(3000, () => console.log('listening on http://localhost:3000'));
```

Run it, in one terminal:

```bash
node server.mjs
```

Expected output:

```text
listening on http://localhost:3000
```

### Read `curl -v`

In another terminal:

```bash
curl -v http://localhost:3000/health
```

Typical output (details vary by curl version). Lines starting with `*` are curl's own notes; `>` is what curl sent; `<` is what it received:

```text
*   Trying [::1]:3000...                        <- DNS gave ::1 first (IPv6)
* connect to ::1 port 3000 failed: Connection refused   <- nothing listens on IPv6? (see below)
*   Trying 127.0.0.1:3000...                    <- fallback to IPv4
* Connected to localhost (127.0.0.1) port 3000   <- TCP handshake done
> GET /health HTTP/1.1                           <- request line
> Host: localhost:3000                           <- required header in HTTP/1.1
> User-Agent: curl/8.5.0
> Accept: */*
>                                                <- blank line: end of request headers
< HTTP/1.1 200 OK                                <- status line
< Content-Type: application/json
< Date: Thu, 10 Dec 2026 08:00:00 GMT
< Connection: keep-alive                         <- connection stays open for the next request
< Keep-Alive: timeout=5                          <- Node closes it after 5 s idle
< Content-Length: 15                             <- Node computed it because we used res.end(string)
<                                                <- blank line: end of response headers
* Connection #0 to host localhost left intact
{"status":"ok"}
```

Whether you see the `::1` failure depends on how your OS resolves `localhost` and how `server.listen(3000)` binds. With no host given, Node listens on `::` (all IPv6 and IPv4 addresses, dual-stack) when IPv6 is available, so the first attempt often succeeds and the failure lines do not appear. On a machine without IPv6 you will see the fallback.

### Speak HTTP by hand over a raw TCP socket

`raw-client.mjs`:

```js
import net from 'node:net';

const socket = net.connect({ host: 'localhost', port: 3000 });

socket.on('connect', () => {
  // This string IS the HTTP request. \r\n is CRLF; the empty line ends the headers.
  socket.write('GET /health HTTP/1.1\r\nHost: localhost:3000\r\nConnection: close\r\n\r\n');
});

socket.on('data', (chunk) => process.stdout.write(chunk));
socket.on('end', () => console.log('\n[server closed the connection]'));
socket.on('error', (err) => console.error('socket error:', err.message));
```

Run it (the server from before must be running):

```bash
node raw-client.mjs
```

Expected output:

```text
HTTP/1.1 200 OK
Content-Type: application/json
Date: Thu, 10 Dec 2026 08:00:00 GMT
Connection: close
Content-Length: 15

{"status":"ok"}
[server closed the connection]
```

`Connection: close` told the server to close after this response, so the client sees the end of the stream. Remove that header and the connection stays open (keep-alive); `end` will not fire until the server's 5 s idle timeout closes it.

### Time each phase

```bash
curl -o /dev/null -s -w 'dns=%{time_namelookup} connect=%{time_connect} ttfb=%{time_starttransfer} total=%{time_total}\n' http://localhost:3000/health
```

Expected: all values tiny (milliseconds), `dns` near 0, because localhost has no network round trips. Run the same against a remote HTTPS site to see the cost of each phase.

## Build (20 min)

**Goal:** create the lab repository and prove you can see a request arrive at your own server and annotate the whole conversation.

**Steps**

1. In `~/express-lab/stockroom` (from [setup.md](../../setup.md)) create the folder `day01/` with `server.mjs` and `raw-client.mjs` from above. Commit: `git add . && git commit -m "day-001: tiny server and raw client"`.
2. Run `curl -v http://localhost:3000/health 2>&1 | tee notes/day-001-curl.txt`. Create `notes/` first.
3. Create `notes/day-001-curl-annotated.md`. Copy the curl output and annotate **every line** with the layer it belongs to (DNS, TCP, HTTP request, HTTP response) and what it means. Mark which headers the server added by itself (Node added `Date`, `Connection`, `Keep-Alive` and `Content-Length`) and which came from your code.
4. Change `server.mjs` to also log `req.headers['user-agent']` and `req.socket.remoteAddress`. Make the same request with `curl` and with `node raw-client.mjs` and note the difference.
5. Run the timing command from the Code section against `http://localhost:3000/health` and against one `https://` site of your choice. Put both lines in your notes and explain the difference in terms of DNS, TCP and TLS.

**Acceptance criteria**

```bash
curl -s localhost:3000/health
# {"status":"ok"}

curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/anything/else
# 200   (this server answers every path the same way; fixing that is Day 12's job)

node day01/raw-client.mjs | head -n 1
# HTTP/1.1 200 OK

test -s notes/day-001-curl-annotated.md && echo annotated
# annotated
```

Your annotated file must name which of the four layers each line belongs to, and explain why `Host:` is mandatory in HTTP/1.1 (hint: virtual hosting, one IP and many names).

<details>
<summary>Solution</summary>

`day01/server.mjs` with the extra log:

```js
import http from 'node:http';

const server = http.createServer((req, res) => {
  console.log(
    `${req.socket.remoteAddress} ${req.method} ${req.url} HTTP/${req.httpVersion} ua=${req.headers['user-agent'] ?? '-'}`,
  );
  res.setHeader('Content-Type', 'application/json');
  res.end(JSON.stringify({ status: 'ok' }));
});

server.listen(3000, () => console.log('listening on http://localhost:3000'));
```

Typical log:

```text
::1 GET /health HTTP/1.1 ua=curl/8.5.0
::ffff:127.0.0.1 GET /health HTTP/1.1 ua=-
```

The raw client sends no `User-Agent`, so the log shows `-`. `::ffff:127.0.0.1` is an IPv4 client seen through an IPv6 dual-stack socket.

Annotation skeleton for `notes/day-001-curl-annotated.md`:

| Line | Layer | Meaning |
| ---- | ----- | ------- |
| `* Trying 127.0.0.1:3000...` | DNS result, then TCP | curl resolved `localhost` and starts the TCP handshake |
| `* Connected to localhost` | TCP | handshake finished |
| `> GET /health HTTP/1.1` | HTTP request | method, target, version |
| `> Host: localhost:3000` | HTTP request | which site on this IP; required in HTTP/1.1 so one IP can serve many names |
| `< HTTP/1.1 200 OK` | HTTP response | version, status code, reason phrase |
| `< Content-Length: 15` | HTTP response | tells the client where the body ends; added by Node because `res.end(string)` knows the length |
| `* Connection #0 ... left intact` | TCP | keep-alive: curl would reuse this connection |

</details>

## Pitfalls

- **Confusing "refused" and "timed out".** Refused means the host answered and nothing listens on that port (or the server is bound to another address). A timeout means packets disappear: a firewall, a wrong IP, a dead host. Different causes, different fixes.
- **Server bound to `127.0.0.1` inside a container.** A server listening on `127.0.0.1` inside Docker is reachable only from inside the container. To accept traffic from outside, listen on `0.0.0.0` (or `::`). A frequent "works on my machine, fails in Docker" bug (Day 88).
- **`localhost` is not one address.** `localhost` may resolve to `::1` and `127.0.0.1`. A client and a server that disagree on the family fail confusingly.
- **Assuming HTTP/2 makes a single request faster.** It does not. It removes the need for many connections and the HTTP-level queueing.
- **Forgetting that TLS is usually terminated before Node.** Your code sees `http`, not `https`. The proxy tells you the original protocol in `X-Forwarded-Proto`.
- **Long-lived DNS results.** A process that resolved a name once may keep connecting to an address that is no longer valid after a failover.
- **Treating the URL fragment as server-visible.** It is never sent.

## Interview corner

**1. [J] What happens when you type a URL into the browser and press Enter?**
The client parses the URL, resolves the host name through DNS to an IP address, opens a TCP connection to the server's port (443 for HTTPS), performs the TLS handshake to agree on keys and verify the certificate, sends an HTTP request over that connection, and the server parses the request, runs the application code and returns a response with a status, headers and a body. The client then reads and uses the response, and the connection may be kept alive for later requests.
*Follow-up: where can this be slow?* Any step: a cold DNS lookup, the TCP and TLS round trips (each costs one RTT), the server's own processing time, or the transfer of the body. I would measure each phase separately, for example with curl's `-w` timing variables, before guessing.

**2. [J] What does HTTPS add over HTTP?**
TLS adds confidentiality (the traffic is encrypted), integrity (tampering is detected) and server authentication (the certificate proves the server owns the name). It does not hide which host you connect to entirely (SNI and the IP are visible unless extra features are used), and it does not make the application secure by itself.
*Follow-up: what is a certificate chain?* The server presents its certificate signed by an intermediate authority, which is signed by a root authority the client already trusts. The client verifies each signature up to a trusted root, checks the name and the validity dates.

**3. [J] What is the difference between a port and a socket?**
A port is a number the operating system uses to route incoming data to a process. A socket is the endpoint object a process holds: a listening socket is bound to an address and port; each accepted connection gets its own socket, identified by the four values source IP, source port, destination IP, destination port. That is why one server port can handle thousands of simultaneous clients.
*Follow-up: why can a server accept many connections on one port?* Because connections are distinguished by the whole four-value tuple, not by the server port alone.

**4. [M] Explain head-of-line blocking in HTTP/1.1 and how HTTP/2 and HTTP/3 address it.**
In HTTP/1.1 one connection handles one request at a time, so a slow response delays everything queued behind it, and clients open several connections to compensate. HTTP/2 multiplexes many streams over one connection, which removes the HTTP-level blocking. But all streams still share one TCP connection, so one lost packet stalls all of them until it is retransmitted. HTTP/3 runs over QUIC with independent streams, so a loss affects only the stream it belongs to.
*Follow-up: does HTTP/2 help a server that handles one request at a time per client?* Not meaningfully. Its benefit is concurrency on one connection and header compression. A single request costs about the same.

**5. [M] A client reports "connection refused" in one environment and "timeout" in another. What does each tell you?**
"Refused" means a host replied with a reset: the machine is reachable, but nothing is listening on that address and port. Typical causes are a crashed service, the wrong port, or a server bound to a different interface such as `127.0.0.1` in a container. A "timeout" means no reply came at all, so something drops the packets silently: a firewall or security group rule, a wrong IP, a routing problem or a dead host. I would check listening sockets on the server for the first case, and network rules and routes for the second.
*Follow-up: what is the backlog?* The length of the kernel queue of fully established connections waiting for the application to accept them. When it is full, new connections are dropped or refused, which looks like timeouts under load even though the app is up.

**6. [M] Why does keep-alive matter for performance?**
A new HTTPS connection costs a TCP handshake and a TLS handshake, two round trips before the first request. Reusing a persistent connection pays that cost once. Clients that call other services should keep connections alive and pool them; servers should keep idle timeouts compatible with their load balancer (Day 83).
*Follow-up: what goes wrong if the server's idle timeout is shorter than the proxy's?* The server closes a connection at the moment the proxy sends a request on it; the proxy sees a reset and returns a 502 for a request that was never processed.

**7. [S] Where does latency come from in a cold HTTPS request across continents, and how do you reduce it?**
The round trips: DNS, TCP, TLS and the request itself, each about one RTT, plus processing time. To reduce it, avoid repeating connection setup (keep-alive, connection pools, HTTP/2 multiplexing), shorten the path (CDN or edge termination close to the user), use TLS 1.3 and session resumption, use HTTP/3 on lossy networks, and cache so some requests do not travel at all. For service-to-service calls inside a region the RTT is under a millisecond, so processing and queueing dominate, and the fixes are different.
*Follow-up: what are the risks of 0-RTT?* The data sent in the first flight can be replayed by an attacker, so it is only safe for idempotent requests without side effects.

**8. [S] Why might you terminate TLS at a load balancer rather than in Node, and what does that change for the application?**
The proxy handles certificates and renewal centrally, offloads cryptographic work, and can speak HTTP/2 or HTTP/3 to clients. The cost is that traffic between the proxy and Node is plain HTTP, so it must stay on a trusted network (or be re-encrypted), and the application must read the original scheme and client IP from headers set by the proxy. Trusting those headers only from known proxies is a security requirement; otherwise clients can forge their IP.
*Follow-up: how does Express know the original client IP?* Only if `trust proxy` is configured; then `req.ip` is derived from `X-Forwarded-For` according to that setting (Day 17).

## In a real codebase

This repository's [src/server.ts](../../../../src/server.ts) shows the server side of today's lesson in a few lines. `app.listen(config.port, ...)` asks the OS to listen on a port and returns the Node `http.Server`. It passes no host, so Node binds to all interfaces, which is what lets a container's published port work. The `server` object is kept in a variable so that the `SIGINT` and `SIGTERM` handlers can call `server.close()`, which stops accepting new connections and waits for existing ones, a topic for Days 11 and 80. The file contains no TLS or HTTP/2 code: in production this service sits behind an API gateway, which terminates TLS, so Express only ever sees plain HTTP/1.1.

## Further reading

- MDN, "An overview of HTTP": https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- RFC 9110, HTTP Semantics: https://www.rfc-editor.org/rfc/rfc9110
- Node.js documentation, `http` module: https://nodejs.org/api/http.html
