# Performance Benchmarks

Orbit is benchmarked against popular JavaScript frameworks and raw runtime baselines: **Elysia, Hono, Fastify, Express, NestJS (Express/Fastify)** plus **Raw Bun.serve (fetch), Raw Bun.serve (routes) and Raw node:http**. The full harness lives in the [orbit-cli repository](https://github.com/galaxy-orbit/orbit-cli) under `benchmarks/` (mirrored to `benchmarks/` in the packages repo) — clone it and run the suite on your own machine.

## Requirements

- **Bun ≥ 1.2** (recommended 1.4.x) — runs Orbit, Elysia, Hono and the raw Bun baselines
- **Node.js ≥ 22.5** (recommended 26.x) — runs Express, Fastify, NestJS and Raw node:http (needs the built-in `node:sqlite` module)
- `autocannon` (7.15.0) is installed locally via `bun install`; the runner looks in `node_modules/.bin/autocannon` and falls back to `autocannon` on `PATH`

## Install & Run

```bash
git clone https://github.com/galaxy-orbit/orbit-cli.git
cd orbit-cli/benchmarks
bun install

# Full suite: 10 targets x 8 scenarios, warmup + best-of-N
bun run src/runner.ts

# The command used for the results below (6s per run, best of 2, 1s warmup)
bun run src/runner.ts --connections=10 --duration=6 --runs=2 --warmup=1 --label=final

# Quicker run
bun run src/runner.ts --duration=5

# One or more scenarios / targets
bun run src/runner.ts --scenario=db-sqlite
bun run src/runner.ts --scenario=hello-world,db-list --targets='Orbit,NestJS Express'

# Conformance only (80/80 sample requests)
bun run src/runner.ts --conformance-only
```

Results are written to `results/` as JSON + Markdown (`benchmark-<timestamp>.json/.md`) with host metadata, methodology, conformance, requests/sec, latency, throughput, cold start and idle/loaded RSS. See `benchmarks/results/README.md` for the run index and `benchmarks/README.md` for the full methodology write-up.

## Targets

| Target | Runtime | Group | Stack |
|---|---|---|---|
| **Orbit** | Bun 1.4.5 | Full framework | orbit-core 0.3.2 + orbit-common 0.2.1 (published npm packages) |
| Elysia | Bun 1.4.5 | Micro framework | elysia 1.4.30 |
| Hono | Bun 1.4.5 | Micro framework | hono 4.13.8 |
| Fastify | Node 26.9.0 | Framework | fastify 5.12.5 |
| Express | Node 26.9.0 | Micro framework | express 5.2.1 |
| NestJS + Express | Node 26.9.0 | Full framework | @nestjs/* 12.0.4 + express 5.2.1 |
| NestJS + Fastify | Node 26.9.0 | Full framework | @nestjs/* 12.0.4 + fastify 5.12.5 |
| Raw Bun.serve (fetch) | Bun 1.4.5 | Baseline | single fetch handler, manual routing |
| Raw Bun.serve (routes) | Bun 1.4.5 | Baseline | `Bun.serve` native `routes` table |
| Raw node:http | Node 26.9.0 | Baseline | `node:http` + `node:sqlite` |

Raw baselines show the throughput ceiling of each runtime without a framework — the gap between Orbit and raw Bun is the cost of DI + decorators + pipeline.

## Scenarios

| Scenario | Request | Checks |
|---|---|---|
| `hello-world` | `GET /` | `{ message: 'Hello World!' }` |
| `json-serialization` | `GET /json` | Nested complex object (address, tags, metadata) |
| `path-params` | `GET /users/123` | `{ id: '123', name: 'User 123' }` |
| `query-params` | `GET /search?q=test&page=1&limit=10` | `{ q, page: 1, limit: 10 }` |
| `body-parsing` | `POST /users` (JSON) | Echo body + numeric `id` (200/201) |
| `db-sqlite` | `GET /db/users/42` | Real row from SQLite (seed 1..100) |
| `db-list` | `GET /db/users` | 50 rows, ~2.7KB JSON |
| `db-insert` | `POST /db/users` (JSON) | Prepared-statement INSERT + return row |

## Results

::: warning Run 2026-12-18 was measured on a loaded host — compare within-run ratios
This run was measured while the shared macOS host was busy (load average ~10–14; Chrome, VS Code and other sessions running alongside). Against the 2026-12-17 08:37Z run with the same flags, many targets dropped 20–41% (Raw Bun fetch/routes −33%, Elysia up to −22%, NestJS Fastify up to −41%, Orbit −15% hello-world / −35% db-insert) while Fastify/Express/NestJS Express rose 4–59% on some scenarios. That spread is host noise, **not** an Orbit regression. Compare **ratios within this run** (tables below); re-run the full suite on a quiet machine before quoting cross-run absolute numbers. An Orbit-only recheck right afterwards (`benchmark-2026-12-18T17-37-33-934Z-orbit-recheck`) answered 27,363 hello-world / 23,701 json / 29,795 path-params / 23,997 query-params / 21,141 body-parsing / 24,979 db-sqlite / 14,485 db-list / 18,503 db-insert req/s — higher than the full run in 8/8 scenarios, confirming the noise.
:::

**Environment:** macOS (Darwin 25.6.0, x86_64), Intel Core i5-1038NG7 @ 2.00GHz (4 physical / 8 logical cores), 16 GB RAM; Bun 1.4.5, Node.js 26.9.0. **Tool:** autocannon 7.15.0, 10 connections, 6s per run, best-of-2 after 1s warmup (`--connections=10 --duration=6 --runs=2 --warmup=1 --label=final`), ephemeral ports, 80/80 conformance checks passed, 0 errors/timeouts, measured 2026-12-18 (00:15–00:35 +07). **Orbit:** `@galaxy-stack/orbit-core@0.3.2` + `@galaxy-stack/orbit-common@0.2.1` **resolved from npm** in the canonical `orbit-cli/benchmarks` suite (pinned `^0.3.2` / `^0.2.1`; installed versions verified as 0.3.2 / 0.2.1 in `node_modules`). Results JSON: `benchmarks/results/benchmark-2026-12-18T17-34-59-978Z-final.json` (and its `.md`; identical copies in the orbit-cli and packages repos). Recheck: `benchmark-2026-12-18T17-37-33-934Z-orbit-recheck.json`. The 2026-12-17 08:37Z run (`orbit-core@0.3.0` + `orbit-common@0.2.0`, quieter host) and the 2026-12-17 02:43Z workspace-build run are kept as history in `benchmarks/results/`.

> **Fairness:** every framework runs with default security headers disabled (helmet/secure headers are an opt-in plugin elsewhere) — Orbit runs with `security: false` so the comparison is like-for-like. Orbit core keeps secure headers enabled by default for real users. All servers share the same SQLite schema, seed data (users 1–100), module-level prepared statements and payloads, and use their runtime's native SQLite binding (`bun:sqlite` / `node:sqlite`). Values are best-of-N after warmup; timestamps are excluded from conformance.

> **Methodology fix (kept from the 2026-12-17 run):** `db-sqlite` hits `/db/users/42` — a row that exists in the seed data. The earlier `/db/users/123` did not exist and each framework returned a different empty result, so older `db-sqlite` numbers were not measuring the same work. `/json` generates a fresh payload (including a timestamp) per request for every framework.

### Requests/sec — higher is better (bold = best in scenario)

| Scenario | Orbit | Raw Bun routes | Raw Bun fetch | Elysia | Hono | Fastify | NestJS Fastify | Raw node:http | Express | NestJS Express |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| hello-world | 23,541 | **34,133** | 28,604 | 23,619 | 31,843 | 22,800 | 17,673 | 27,371 | 12,835 | 10,267 |
| json-serialization | 21,258 | **35,273** | 33,347 | 28,419 | 29,584 | 17,481 | 18,854 | 22,531 | 11,128 | 8,125 |
| path-params | 24,162 | **36,233** | 35,328 | 32,555 | 28,197 | 21,893 | 19,301 | 26,317 | 10,927 | 9,584 |
| query-params | 21,371 | 34,251 | **35,276** | 28,429 | 22,669 | 21,197 | 17,957 | 26,344 | 10,864 | 8,601 |
| body-parsing | 18,127 | 31,931 | **32,924** | 27,389 | 21,565 | 16,611 | 11,074 | 18,851 | 7,671 | 6,223 |
| db-sqlite | 16,793 | **34,620** | 33,515 | 30,695 | 22,803 | 18,771 | 11,719 | 22,565 | 10,601 | 7,387 |
| db-list | 10,071 | **22,075** | 19,853 | 16,530 | 12,780 | 6,892 | 5,485 | 7,275 | 5,287 | 3,681 |
| db-insert | 14,133 | **28,887** | 26,608 | 21,437 | 19,835 | 13,431 | 9,744 | 14,691 | 7,830 | 5,073 |

Orbit ranks **5th–7th of 10** in this run (6th in hello-world, json, path-params, query-params, body-parsing, db-insert; 7th in db-sqlite; 5th in db-list). Orbit as % of the best target per scenario: hello-world 69%, json-serialization 60%, path-params 67%, query-params 61%, body-parsing 55%, db-sqlite 49%, db-list 46%, db-insert 49%.

Scenario winners: hello-world **Raw Bun.serve routes** (34,133); json-serialization **Raw Bun.serve routes** (35,273); path-params **Raw Bun.serve routes** (36,233); query-params **Raw Bun.serve fetch** (35,276); body-parsing **Raw Bun.serve fetch** (32,924); db-sqlite **Raw Bun.serve routes** (34,620); db-list **Raw Bun.serve routes** (22,075); db-insert **Raw Bun.serve routes** (28,887).

### Cold start and memory

| Target | Cold start | RSS idle | RSS loaded |
|---|---:|---:|---:|
| Raw Bun.serve (fetch) | 103ms | 13.9MB | 56.3MB |
| Raw Bun.serve (routes) | 103ms | 13.6MB | 62.4MB |
| Hono | 106ms | 20.8MB | 57.4MB |
| **Orbit** | **108ms** | **21.4MB** | **51.7MB** |
| Raw node:http | 210ms | 53.1MB | 94.2MB |
| Elysia | 212ms | 29.3MB | 72.4MB |
| Express | 415ms | 59.2MB | 101.5MB |
| Fastify | 516ms | 67.3MB | 112.0MB |
| NestJS Express | 1,122ms | 88.3MB | 118.9MB |
| NestJS Fastify | 1,630ms | 100.8MB | 158.1MB |

Cold start is measured from process spawn to the first successful `GET /health`; RSS is measured with `ps` for the server process idle (after ready) and loaded (after the run). Orbit starts in **108ms**, ~10× faster than NestJS Express and ~15× faster than NestJS Fastify, with the lowest loaded RSS in the field (51.7MB).

## Where Orbit is fast

### vs the full frameworks (same feature level: DI + decorators + pipeline)

- **NestJS Express**: Orbit wins **8/8** scenarios, **2.27–2.91×** faster (e.g. hello-world 23,541 vs 10,267; body-parsing 18,127 vs 6,223; db-list 10,071 vs 3,681).
- **NestJS Fastify**: Orbit wins **8/8**, **1.13–1.84×** faster (tightest: json-serialization 21,258 vs 18,854 = 1.13×; widest db-list 10,071 vs 5,485 = 1.84×).
- Cold start is **~10× faster** than NestJS Express (108ms vs 1,122ms) and **~15× faster** than NestJS Fastify (1,630ms); idle RSS is **~4.1–4.7× lower** (21.4MB vs 88.3MB / 100.8MB) and loaded RSS is 51.7MB vs 118.9–158.1MB. p99 latency is 1–3ms for Orbit vs 2–7ms (NestJS Express) and 1–5ms (NestJS Fastify).

### vs Node frameworks

- **Express**: Orbit wins **8/8**, **1.58–2.36×** faster (e.g. body-parsing 18,127 vs 7,671; db-list 10,071 vs 5,287).
- **Fastify**: Orbit wins **7/8**, **1.01–1.46×** faster where it wins (tightest: hello-world 23,541 vs 22,800 = 1.03×; widest db-list 10,071 vs 6,892 = 1.46×); it loses db-sqlite (16,793 vs 18,771 = 0.89×) — treat that as a tie within host noise. Orbit is ~4.8× faster to start (108ms vs 516ms) and uses ~3.1× less idle RSS (21.4MB vs 67.3MB).
- **Raw node:http**: Orbit wins **1/8** (db-list 10,071 vs 7,275 = 1.38×) and loses the other 7 (0.74–0.96×; db-sqlite 0.74×, query-params 0.81×, hello-world 0.86×, path-params 0.92×, json 0.94×, body-parsing 0.96×, db-insert 0.96×). For context, raw node:http beats Express 8/8, Fastify 8/8, NestJS Express 8/8 and NestJS Fastify 8/8 in this run.

### vs raw Bun baselines and micro-frameworks

- **Raw Bun.serve** (fetch/routes): the runtime ceiling. Orbit reaches **46–69%** of the best raw Bun baseline per scenario — raw Bun routes is 1.45–2.19× ahead and raw Bun fetch 1.22–2.00× ahead (closest: hello-world 23,541 vs 28,604 fetch = 0.82×). That gap is the routing/param/DI/pipeline cost.
- **Elysia / Hono** (no DI, no decorators, no pipeline): Elysia leads **8/8** scenarios by 1.00–1.83× (closest hello-world 23,541 vs 23,619 = 1.00×; widest db-sqlite 16,793 vs 30,695 = 0.55×). Hono leads **8/8** by 1.06–1.40× (closest query-params 21,371 vs 22,669 = 0.94×). For a framework with DI + full pipeline, Orbit lands in the same throughput band as the micro-frameworks while keeping cold start and memory close to the raw Bun baselines.

### Reading the results fairly

- **Full-featured group** (DI + decorators + pipeline): Orbit, NestJS Express, NestJS Fastify — the like-for-like comparison.
- **Raw baselines**: no DI, decorators or pipeline; the gap to Orbit is the framework cost on Bun (and the gap from raw node:http to Express/Fastify is the Node framework cost).
- **Micro-frameworks**: pure throughput reference points.
- **Cold start & RSS** matter for serverless/edge and container density; NestJS starts an order of magnitude slower and uses several times the memory.
- **Host load matters.** This run was taken on a busy shared macOS host (load average ~10–14; see the warning above). Against the quieter 2026-12-17 08:37Z run, most targets dropped 20–41% while some Node targets rose, so cross-run absolute deltas are dominated by noise; the Orbit-only recheck (27,363 hello-world, 24,979 db-sqlite, 18,503 db-insert req/s) landed above the full run in 8/8 scenarios and above the 08:37Z run in 5/8 (slightly below in 3/8: hello-world −1.6%, body-parsing −1.8%, db-insert −15.1%). Prefer within-run ratios; re-run on a quiet machine (best-of-3 × 10s) for publishable absolute numbers.
- **Run variance inside this run.** Median max/min spread between the two measured runs was 1.06×; 4 of 80 target×scenario pairs exceeded 1.25× (largest: NestJS Express db-sqlite 4,370 vs 7,387 = 1.69×; Orbit body-parsing 13,232 vs 18,127 = 1.37×; Orbit db-insert 11,229 vs 14,133 = 1.26×; NestJS Fastify json 14,991 vs 18,854 = 1.26×). Orbit's own median spread was 1.06×. Numbers are best-of-2 × 6s on a single machine — not a statistical benchmark. Treat nearby values as ties and compare only within the same results JSON.
- **Run settings matter.** The 2026-09-23 run (best-of-3 × 10s, Bun 1.3.14) reported higher hello-world req/s for every framework. The 2026-12-17 02:43Z run on the workspace build (orbit-core 0.2.4 + unreleased changes) gave Orbit 23,976 hello-world / 21,086 json / 16,753 db-sqlite. The current published 0.3.2 / 0.2.1 line is measured against the same 10-target harness as the 08:37Z run; use relative rankings within a run rather than absolute values across runs.

Results depend on the machine — always re-run the suite on your hardware before drawing conclusions for your workload.

See also: [Architecture & Status](/guide/architecture), [Quick Start](/guide/quick-start), and the Vietnamese version at [/vi/guide/benchmark](/vi/guide/benchmark).
