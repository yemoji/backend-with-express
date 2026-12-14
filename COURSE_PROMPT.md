Write a complete Express.js backend course for one learner, as Markdown files under `docs/backend-course/` in this repository.

If `docs/backend-course/PROGRESS.md` exists, a previous session already started: read it and continue from the first unchecked file.

## Context
- Learner: an experienced frontend developer becoming a full-stack engineer. Goal: go from junior to senior in Node.js/Express backend work and be able to answer backend and Express interview questions at every level.
- Time: 1 hour per day. The plan is `docs/backend-course/ROADMAP.md` (21 weeks, 147 days). Read it first. Follow its order and scope: one lesson file per day, with the same numbers. If you find a factual error or a missing interview-critical topic, fix it in ROADMAP.md and note the change in PROGRESS.md.
- This task only creates files in `docs/backend-course/`. Do not touch anything else: no changes to `src/`, `prisma/` or `package.json`, no installs, no git commits. The phase-gating rules in CLAUDE.md are about the service code. You may write the whole course without stopping for approval. Chat with me in Persian and write the course in English.
- `docs/course/` and `docs/learning/` are older guides about this project, and they use frontend analogies. Do not copy them or link to them.

## Hard rule: no frontend analogies
Never explain a backend concept by comparing it to frontend work (no React, components, hooks, state managers, the DOM, browser rendering, "like useEffect", "like Redux"). Teach each concept on its own terms: protocol, runtime, data, operating system. Mention the browser only where the server has to handle a browser behavior (CORS, cookies, CSRF, caching headers), and then from the server's side.

## Tech baseline
- Node.js 22+ LTS, TypeScript (strict), ESM, Express 5 (5.1+), run with `tsx`.
- Wherever Express 4 behaves differently (async errors, path syntax, `req.query`, the `req.body` default, removed methods), show both versions and label them. Interviewers still ask about Express 4.
- Use only the libraries the roadmap names for each topic.
- Accuracy over volume: do not invent APIs, options or defaults. If a version-specific detail is uncertain, check the package's types or the official docs, or mark it `> Verify:`. Prefer official sources (nodejs.org, expressjs.com, postgresql.org, prisma.io, owasp.org, RFCs).

## File layout
```
docs/backend-course/
  README.md          how to use the course, the daily 60-minute routine, level map, table of contents linking every file
  PROGRESS.md        checklist of every file to write; tick each when done
  ROADMAP.md         exists
  setup.md           toolchain and lab setup (Node, Docker Postgres + Redis, tsx, curl)
  glossary.md
  lab/
    README.md        full Stockroom spec
    checkpoints.md   the lab's state and acceptance criteria after each lab day
  phase-0-runtime/
    README.md        phase goals, what "done" means, lab checkpoint
    week-01/
      day-001-how-a-request-travels.md
      ...
      day-007-review.md
  phase-1-express-core/ ... (one folder per phase in ROADMAP.md, weeks inside, files day-NNN-<slug>.md)
  interview/
    question-bank-<topic>.md   one per phase topic, >= 40 questions each, tagged [J] / [M] / [S], with answers
    express-4-vs-5.md
    tricky-questions.md        predict-the-output, "what is wrong with this middleware", event-loop ordering
    live-coding.md             15 tasks with reference solutions
    system-design.md           the framework + 6 worked designs
    cheatsheet.md              one page of recall per phase
```

## Lesson template (every day file)
1. **Header:** Day N · Phase · Week · level (Junior / Mid / Senior).
2. **Goal:** 2–3 outcomes, phrased as "you can explain / build …".
3. **Recall (10 min):** 3 questions from earlier lessons (yesterday, about a week ago, about a month ago), with answers inside `<details>`.
4. **Concept (25 min, ~1200–2000 words):** start from first principles. Explain how it works underneath and why it was designed that way. Add Mermaid or ASCII diagrams where they help.
5. **Code:** complete, runnable TypeScript (imports included, file names given), plus the command to run it and the expected output. Small and focused.
6. **Build (20 min):** the day's step on the Stockroom lab, with acceptance criteria (curl commands and the expected status and body). Put the solution inside `<details>`.
7. **Pitfalls:** common mistakes and the production bugs this topic causes.
8. **Interview corner:** 5–8 questions tagged [J] / [M] / [S]. Each answer is what a strong candidate would say in 30–90 seconds, followed by a likely follow-up question and its answer. Senior questions cover trade-offs, failure modes and scale.
9. **In a real codebase (optional):** when this repository uses the topic, point to the file (for example `src/middlewares/error-handler.ts`, `src/lib/app-error.ts`, `src/lib/event-loop.ts`, `src/config/env.ts`, `prisma/schema.prisma`, `src/temporal/`) and explain the decision in 3–6 sentences. Read the file before citing it. Never quote `.env` or any secret.
10. **Further reading:** 1–3 official links.

**Review days** (day 7 of each week) contain a 15-question quiz across levels (answers in `<details>`), the lab checkpoint, a list of things to explain out loud, and a self-assessment checklist. The review that closes a phase also includes a mock interview at that phase's level.

## The lab: Stockroom
One project the learner builds over the whole course, outside this repo (`~/express-lab/stockroom`). It is an inventory and order API with users and roles, products, stock movements, orders (stock decremented safely under concurrency), a payment webhook, CSV report export, background jobs, live stock updates (SSE) and events through an outbox. Write `lab/README.md` first, then make each lab day one step on it. Every checkpoint must leave the app working.

## Work order
1. Read ROADMAP.md. Write README.md, setup.md, lab/README.md and PROGRESS.md, listing every file unchecked.
2. Write the phases in order, one week at a time: 6 lessons and the review, then the phase README. Tick PROGRESS.md after each file.
3. Then write `interview/` and glossary.md. Write cheatsheet.md last.
4. Before finishing, check that:
   - every link in README.md resolves;
   - every code block has a language tag;
   - every recall question refers to an earlier day that exists;
   - no frontend analogy slipped in: grep for React, component, useState, useEffect, Redux, DOM and browser, and make sure every hit is about a server-side concern.

If your context runs low, stop at a file boundary with PROGRESS.md up to date. A new session will resume from it with this same prompt. Do not shorten later lessons to fit: the quality of each lesson matters more than finishing in one session.

When you finish, report in Persian: the files you wrote, any changes to ROADMAP.md and why, and every fact you marked `> Verify:`.
