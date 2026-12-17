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

Results are written to `results/` as JSON + Markdown (`benchmark-<timestamp>.json/.md`) with host metadata, methodology, conformance, requests/sec, latency, throughput, cold start and idle/loaded RSS.

## Targets

| Target | Runtime | Group | Stack |
|---|---|---|---|
| **Orbit** | Bun 1.4.5 | Full framework | orbit-core 0.3.0 + orbit-common 0.2.0 (published npm packages) |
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

**Environment:** macOS (Darwin 25.6.0, x86_64), Intel Core i5-1038NG7 @ 2.00GHz (4 cores / 8 threads), 16 GB RAM; Bun 1.4.5, Node.js 26.9.0. **Tool:** autocannon 7.15.0, 10 connections, 6s per run, best-of-2 after 1s warmup (`--connections=10 --duration=6 --runs=2 --warmup=1 --label=final`), ephemeral ports, 80/80 conformance checks passed, 0 errors/timeouts, measured 2026-12-17. **Orbit:** `@galaxy-stack/orbit-core@0.3.0` + `@galaxy-stack/orbit-common@0.2.0` **resolved from npm** in the canonical `orbit-cli/benchmarks` suite (pinned `^0.3.0` / `^0.2.0`; installed versions verified as 0.3.0 / 0.2.0 in `node_modules`). Results JSON: `benchmarks/results/benchmark-2026-12-17T08-37-32-516Z-final.json` (identical copy in the orbit-cli and packages repos). The earlier `benchmark-2026-12-17T02-43-22-631Z-final` files are a workspace-build run (0.2.4 + unreleased changes) kept as history.

> **Fairness:** every framework runs with default security headers disabled (helmet/secure headers are an opt-in plugin elsewhere) — Orbit runs with `security: false` so the comparison is like-for-like. Orbit core keeps secure headers enabled by default for real users. All servers share the same SQLite schema, seed data (users 1–100), module-level prepared statements and payloads, and use their runtime's native SQLite binding (`bun:sqlite` / `node:sqlite`). Values are best-of-N after warmup; timestamps are excluded from conformance.

> **Methodology fix:** `db-sqlite` hits `/db/users/42` — a row that exists in the seed data. The earlier `/db/users/123` did not exist and each framework returned a different empty result (Orbit 204, Elysia/Express 200 null…), so older `db-sqlite` numbers were not measuring the same work.

### Requests/sec — higher is better (bold = best in scenario)

| Scenario | Orbit | Raw Bun routes | Raw Bun fetch | Elysia | Hono | Fastify | NestJS Fastify | Raw node:http | Express | NestJS Express |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| hello-world | 27,795 | 39,847 | **43,019** | 29,449 | 30,049 | 17,439 | 30,033 | 29,223 | 8,083 | 8,969 |
| json-serialization | 21,560 | 35,975 | **38,567** | 36,543 | 29,557 | 13,124 | 19,190 | 18,588 | 7,873 | 6,729 |
| path-params | 22,923 | 32,481 | **46,933** | 30,000 | 30,340 | 19,851 | 22,282 | 24,843 | 8,303 | 6,509 |
| query-params | 22,059 | **46,604** | 44,235 | 25,959 | 26,147 | 20,219 | 22,762 | 25,456 | 7,145 | 6,700 |
| body-parsing | 21,536 | **44,581** | 41,177 | 25,035 | 23,725 | 12,143 | 12,366 | 18,773 | 5,284 | 4,300 |
| db-sqlite | 22,673 | **51,851** | 45,477 | 26,893 | 25,320 | 13,961 | 17,614 | 19,891 | 6,647 | 5,817 |
| db-list | 14,432 | **31,036** | 15,277 | 16,009 | 13,620 | 5,520 | 6,672 | 6,929 | 3,741 | 2,345 |
| db-insert | 21,787 | **39,697** | 27,885 | 22,093 | 17,717 | 9,933 | 14,814 | 12,261 | 5,586 | 4,890 |

Orbit as % of the best target per scenario (all raw Bun baselines): hello-world 65%, json-serialization 56%, path-params 49%, query-params 47%, body-parsing 48%, db-sqlite 44%, db-list 47%, db-insert 55%.

Scenario winners: hello-world **Raw Bun.serve fetch** (43,019); json-serialization **Raw Bun.serve fetch** (38,567); path-params **Raw Bun.serve fetch** (46,933); query-params **Raw Bun.serve routes** (46,604); body-parsing **Raw Bun.serve routes** (44,581); db-sqlite **Raw Bun.serve routes** (51,851); db-list **Raw Bun.serve routes** (31,036); db-insert **Raw Bun.serve routes** (39,697).

### Cold start and memory

| Target | Cold start | RSS idle | RSS loaded |
|---|---:|---:|---:|
| Raw Bun.serve (routes) | 103ms | 13.5MB | 63.8MB |
| Raw Bun.serve (fetch) | 104ms | 13.7MB | 57.4MB |
| **Orbit** | **110ms** | **21.5MB** | **73.8MB** |
| Hono | 115ms | 21.1MB | 61.2MB |
| Elysia | 210ms | 28.0MB | 66.3MB |
| Raw node:http | 211ms | 53.2MB | 93.0MB |
| Express | 519ms | 59.1MB | 98.9MB |
| Fastify | 723ms | 67.3MB | 118.7MB |
| NestJS Express | 1,625ms | 88.7MB | 132.1MB |
| NestJS Fastify | 1,924ms | 100.0MB | 138.2MB |

Cold start is measured from process spawn to the first successful `GET /health`; RSS is measured with `ps` for the server process idle (after ready) and loaded (after the run).

## Where Orbit is fast

### vs the full frameworks (same feature level: DI + decorators + pipeline)

- **NestJS Express**: Orbit wins **8/8** scenarios, **3.10–6.15×** faster (e.g. hello-world 27,795 vs 8,969; body-parsing 21,536 vs 4,300; db-list 14,432 vs 2,345).
- **NestJS Fastify**: Orbit wins **6/8**, **1.03–2.16×** faster where it wins (body-parsing 1.74×, db-list 2.16×, db-insert 1.47×); it is behind on hello-world by 7% (27,795 vs 30,033 = 0.93×) and query-params by 3% (22,059 vs 22,762 = 0.97×) — treat those as ties.
- Cold start is **~15× faster** than NestJS Express (110ms vs 1,625ms) and **~17× faster** than NestJS Fastify (1,924ms); idle RSS is **~4–5× lower** (21.5MB vs 88.7MB / 100.0MB). p99 latency is 1–2ms for Orbit vs 3–15ms for NestJS Express.

### vs Node frameworks

- **Express**: Orbit wins **8/8**, **2.74–4.08×** faster (e.g. query-params 22,059 vs 7,145; db-list 14,432 vs 3,741).
- **Fastify**: Orbit wins **8/8**, **1.09–2.61×** faster (tightest: query-params 22,059 vs 20,219 = 1.09×; widest db-list 14,432 vs 5,520 = 2.61×). Orbit is ~6.6× faster to start (110ms vs 723ms) and uses ~3.1× less idle RSS (21.5MB vs 67.3MB).
- **Raw node:http**: Orbit wins **5/8** (db-list 2.08×, db-insert 1.78×, json 1.16×, body-parsing 1.15×, db-sqlite 1.14×) and loses hello-world (27,795 vs 29,223 = 0.95×), path-params (22,923 vs 24,843 = 0.92×) and query-params (22,059 vs 25,456 = 0.87×). For context, raw node:http beats Express 8/8, Fastify 8/8 and NestJS Express 8/8, but beats NestJS Fastify only 5/8.

### vs raw Bun baselines and micro-frameworks

- **Raw Bun.serve** (fetch/routes): the runtime ceiling. Orbit reaches **44–65%** of the best raw Bun baseline per scenario — raw Bun routes is 1.42–2.29× ahead and raw Bun fetch 1.06–2.05× ahead (closest: db-list 14,432 vs 15,277 fetch = 0.94×). That gap is the routing/param/DI/pipeline cost.
- **Elysia / Hono** (no DI, no decorators, no pipeline): Elysia leads **8/8** scenarios by 1.01–1.69× (closest db-insert 21,787 vs 22,093 = 0.99×; widest json 21,560 vs 36,543 = 0.59×). Hono leads 6/8 by 1.08–1.37× while Orbit wins db-list (14,432 vs 13,620 = 1.06×) and db-insert (21,787 vs 17,717 = 1.23×). For a framework with DI + full pipeline, Orbit lands in the same throughput band as the micro-frameworks while keeping cold start and memory close to the raw Bun baselines.

### Reading the results fairly

- **Full-featured group** (DI + decorators + pipeline): Orbit, NestJS Express, NestJS Fastify — the like-for-like comparison.
- **Raw baselines**: no DI, decorators or pipeline; the gap to Orbit is the framework cost on Bun (and the gap from raw node:http to Express/Fastify is the Node framework cost).
- **Micro-frameworks**: pure throughput reference points.
- **Cold start & RSS** matter for serverless/edge and container density; NestJS starts an order of magnitude slower and uses several times the memory.
- **Measurements are noisy.** This run used a shared macOS host. Within the final run the median max/min spread between the two measured runs was 1.09×; 15 of 80 target×scenario pairs exceeded 1.25× (largest: NestJS Express db-insert 3,073 vs 4,890 = 1.59×; Raw node:http db-insert 8,250 vs 12,261 = 1.49×; Raw Bun routes db-insert 28,304 vs 39,697 = 1.40×). Orbit's own largest spread was 1.19× (median 1.08×). Numbers are best-of-2 × 6s on a single machine — not a statistical benchmark. Treat nearby values as ties and compare only within the same results JSON.
- **Run settings matter.** An earlier run (2026-09-23, best-of-3 × 10s, Bun 1.3.14) reported higher hello-world req/s for every framework (1.18–1.86×). The earlier 2026-12-17 run on the workspace build (orbit-core 0.2.4 + unreleased changes) gave Orbit 23,976 hello-world / 21,086 json / 16,753 db-sqlite, so the published 0.3.0/0.2.0 tarball is 1.16–1.38× faster on those three scenarios. Measuring windows and host load differ, so do not compare absolute numbers across runs.

Results depend on the machine — always re-run the suite on your hardware before drawing conclusions for your workload.

See also: [Architecture & Status](/guide/architecture), [Quick Start](/guide/quick-start), and the Vietnamese version at [/vi/guide/benchmark](/vi/guide/benchmark).
