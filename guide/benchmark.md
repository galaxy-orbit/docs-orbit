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
| **Orbit** | Bun 1.4.5 | Full framework | orbit-core 0.2.4 + orbit-common 0.1.15 |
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

**Environment:** macOS (Darwin 25.6.0, x86_64), Intel Core i5-1038NG7 @ 2.00GHz (4 cores / 8 threads), 16 GB RAM; Bun 1.4.5, Node.js 26.9.0. **Tool:** autocannon 7.15.0, 10 connections, 6s per run, best-of-2 after 1s warmup (`--connections=10 --duration=6 --runs=2 --warmup=1 --label=final`), ephemeral ports, 80/80 conformance checks passed, measured 2026-12-17. **Orbit:** orbit-core 0.2.4 + orbit-common 0.1.15 — built from the workspace `packages/` tree (0.2.4 plus post-0.2.4 unreleased core/common changes; not the npm 0.2.4 tarball). Results JSON: `benchmarks/results/benchmark-2026-12-17T02-43-22-631Z-final.json` (identical copy in the orbit-cli and packages repos).

> **Fairness:** every framework runs with default security headers disabled (helmet/secure headers are an opt-in plugin elsewhere) — Orbit runs with `security: false` so the comparison is like-for-like. Orbit core keeps secure headers enabled by default for real users. All servers share the same SQLite schema, seed data (users 1–100), module-level prepared statements and payloads, and use their runtime's native SQLite binding (`bun:sqlite` / `node:sqlite`). Values are best-of-N after warmup; timestamps are excluded from conformance.

> **Methodology fix:** `db-sqlite` now hits `/db/users/42` — a row that exists in the seed data. The earlier `/db/users/123` did not exist and each framework returned a different empty result (Orbit 204, Elysia/Express 200 null…), so older `db-sqlite` numbers were not measuring the same work.

### Requests/sec — higher is better (bold = best in scenario)

| Scenario | Orbit | Raw Bun routes | Raw Bun fetch | Elysia | Hono | Fastify | NestJS Fastify | Raw node:http | Express | NestJS Express |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| hello-world | **23,976** | 22,640 | 22,267 | 21,674 | 21,694 | 19,821 | 17,676 | 11,652 | 6,359 | 5,770 |
| json-serialization | 21,086 | 21,995 | **22,683** | 21,395 | 21,219 | 12,343 | 12,888 | 10,385 | 6,097 | 5,673 |
| path-params | 17,813 | 24,093 | 20,531 | **25,339** | 24,157 | 16,458 | 15,710 | 14,871 | 7,818 | 6,962 |
| query-params | 14,975 | 21,165 | 21,019 | **30,397** | 21,933 | 17,048 | 15,477 | 11,728 | 6,915 | 7,063 |
| body-parsing | 15,286 | **21,539** | 21,421 | 20,463 | 19,863 | 11,468 | 9,345 | 8,125 | 4,533 | 5,345 |
| db-sqlite | 16,753 | 22,331 | 17,661 | **22,810** | 16,833 | 11,091 | 10,279 | 9,439 | 5,728 | 5,771 |
| db-list | 9,592 | **13,980** | 11,909 | 11,864 | 12,089 | 4,357 | 4,634 | 4,285 | 2,685 | 3,366 |
| db-insert | 11,831 | 14,208 | **17,411** | 16,455 | 16,021 | 7,538 | 7,985 | 12,995 | 3,835 | 5,063 |

Orbit as % of the best target per scenario: hello-world **100%**, json-serialization 93%, path-params 70%, query-params 49%, body-parsing 71%, db-sqlite 73%, db-list 69%, db-insert 68%.

Scenario winners: hello-world **Orbit** (23,976); json-serialization **Raw Bun.serve fetch** (22,683); path-params **Elysia** (25,339); query-params **Elysia** (30,397); body-parsing **Raw Bun.serve routes** (21,539); db-sqlite **Elysia** (22,810); db-list **Raw Bun.serve routes** (13,980); db-insert **Raw Bun.serve fetch** (17,411).

### Cold start and memory

| Target | Cold start | RSS idle | RSS loaded |
|---|---:|---:|---:|
| Raw Bun.serve (routes) | 105ms | 13.3MB | 51.6MB |
| Hono | 118ms | 20.0MB | 59.1MB |
| **Orbit** | **121ms** | **20.4MB** | **71.0MB** |
| Raw node:http | 219ms | 53.2MB | 105.2MB |
| Raw Bun.serve (fetch) | 322ms | 13.2MB | 50.2MB |
| Elysia | 336ms | 31.5MB | 74.5MB |
| Express | 519ms | 58.9MB | 94.9MB |
| Fastify | 621ms | 66.7MB | 100.5MB |
| NestJS Fastify | 1,730ms | 99.2MB | 177.7MB |
| NestJS Express | 2,054ms | 87.6MB | 124.7MB |

Cold start is measured from process spawn to the first successful `GET /health`; RSS is measured with `ps` for the server process idle (after ready) and loaded (after the run).

## Where Orbit is fast

### vs the full frameworks (same feature level: DI + decorators + pipeline)

- **NestJS Express**: Orbit wins **8/8** scenarios, **2.12–4.16×** faster (e.g. hello-world 23,976 vs 5,770; body-parsing 15,286 vs 5,345; db-list 9,592 vs 3,366).
- **NestJS Fastify**: Orbit wins **7/8**, **1.13–2.07×** faster where it wins; only query-params is behind, by 3% (14,975 vs 15,477 = 0.97×).
- Cold start is **~17× faster** than NestJS Express (121ms vs 2,054ms) and **~14× faster** than NestJS Fastify (1,730ms); idle RSS is **~4–5× lower** (20.4MB vs 87.6MB / 99.2MB).

### vs Node frameworks

- **Express**: Orbit wins **8/8**, **2.17–3.77×** faster (e.g. query-params 14,975 vs 6,915; db-list 9,592 vs 2,685).
- **Fastify**: Orbit wins **7/8**, **1.08–2.20×** faster where it wins; only query-params is behind, by 12% (14,975 vs 17,048 = 0.88×). Orbit is ~5× faster to start (121ms vs 621ms) and uses ~3× less idle RSS (20.4MB vs 66.7MB).
- **Raw node:http**: Orbit wins **7/8**, **0.91–2.24×** (only db-insert is behind: 11,831 vs 12,995 = 0.91×) — a full framework on Bun beating a raw Node HTTP server on 7 of 8 scenarios. For context, raw node:http beats Express and NestJS Express 8/8, but loses to Fastify and NestJS Fastify 7/8 (it only wins db-insert).

### vs raw Bun baselines and micro-frameworks

- **Raw Bun.serve** (fetch/routes): Orbit stays within **0.68–1.08×** of the runtime ceiling — hello-world is actually fastest overall (23,976 vs 22,640 / 22,267; within noise); for the other scenarios raw Bun is ~1.08–1.47× faster (json 7% gap, db-sqlite 25%, path 26%, query 29%, body 29%, db-list 31%, db-insert 32%).
- **Elysia / Hono** (no DI, no decorators, no pipeline): Orbit wins hello-world (+11% vs both) and stays within 0.68–1.11× of Hono and 0.49–1.11× of Elysia; Elysia leads 7/8 scenarios (all except hello-world, up to 2.0× on query-params). For a framework with DI + full pipeline, Orbit lands in the same throughput band as the micro-frameworks while keeping cold start and memory near the raw Bun baselines.

### Reading the results fairly

- **Full-featured group** (DI + decorators + pipeline): Orbit, NestJS Express, NestJS Fastify — the like-for-like comparison.
- **Raw baselines**: no DI, decorators or pipeline; the gap to Orbit is the framework cost on Bun (and the gap from raw node:http to Express/Fastify is the Node framework cost).
- **Micro-frameworks**: pure throughput reference points.
- **Cold start & RSS** matter for serverless/edge and container density; NestJS starts an order of magnitude slower and uses several times the memory.
- **Measurements are noisy.** This run used a shared/virtualized macOS host. Within the final run Orbit's hello-world runs were 21.6k and 24.0k; Elysia query-params was 30.4k on one run and 15.2k on the other. Across the 2026-09-22/23 historical runs Orbit hello-world ranged 18.7k–32.6k. Within the final run the median max/min spread between the two measured runs was 1.05×; 5 of 80 target×scenario pairs exceeded 1.25× (Elysia query-params 2.00×, NestJS Express hello-world 1.74×, Raw Bun routes db-list 1.68×, Elysia body-parsing 1.26×, NestJS Express db-list 1.25×), and Orbit's own largest spread was 1.11×. Numbers are best-of-2 × 6s on a single machine — not a statistical benchmark. Treat nearby values as ties and compare only within the same results JSON.
- **Run settings matter.** An earlier run (2026-09-23, best-of-3 × 10s, Bun 1.3.14) reported higher hello-world req/s for every framework (1.18–1.86×); across all 8 scenarios 3 Elysia/Hono cells were actually lower in the old run (Elysia db-insert 12,815 vs 16,455 = 0.78×; Hono body-parsing 19,672 vs 19,863 = 0.99×; Hono db-list 11,533 vs 12,089 = 0.95×). Measuring windows and host load differ, so do not compare absolute numbers across runs. Ordering is consistent: in the old run Orbit still beat NestJS Express, NestJS Fastify, Fastify and Express 8/8, Hono 5/8 and Elysia 2/8.

Results depend on the machine — always re-run the suite on your hardware before drawing conclusions for your workload.

See also: [Architecture & Status](/guide/architecture), [Quick Start](/guide/quick-start), and the Vietnamese version at [/vi/guide/benchmark](/vi/guide/benchmark).
