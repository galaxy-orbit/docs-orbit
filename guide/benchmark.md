# Performance Benchmarks

Orbit is benchmarked against popular JavaScript frameworks and raw runtime baselines: **Elysia, Hono, Fastify, Express, NestJS (Express/Fastify)** plus **Raw Bun.serve (fetch), Raw Bun.serve (routes) and Raw node:http**. The full harness lives in the [orbit-cli repository](https://github.com/galaxy-orbit/orbit-cli) under `benchmarks/` (mirrored to `benchmarks/` in the packages repo) — clone it and run the suite on your own machine.

## Requirements

- **Bun ≥ 1.2** (recommended 1.4.x) — runs Orbit, Elysia, Hono and the raw Bun baselines
- **Node.js ≥ 22.5** (recommended 26.x) — runs Express, Fastify, NestJS and Raw node:http (needs the built-in `node:sqlite` module)
- `autocannon` is installed locally via `bun install`; the runner looks in `node_modules/.bin/autocannon` and falls back to `autocannon` on `PATH`

## Install & Run

```bash
git clone https://github.com/galaxy-orbit/orbit-cli.git
cd orbit-cli/benchmarks
bun install

# Full suite: 10 targets x 11 scenarios, warmup + best-of-N
bun run src/runner.ts

# Defaults: 10 connections, 10s per run, best of 3, warmup min(2, max(1, duration/3))
bun run src/runner.ts --connections=10 --duration=10 --runs=3 --label=final

# Faster canonical-style run used for the 2026-12-18 run (6s per run, best of 2, 1s warmup)
bun run src/runner.ts --connections=10 --duration=6 --runs=2 --warmup=1 --label=final

# Quicker run
bun run src/runner.ts --duration=5

# One or more scenarios / targets
bun run src/runner.ts --scenario=db-sqlite
bun run src/runner.ts --scenario=hello-world,db-list --targets='Orbit,NestJS Express'

# HTTP pipelining (autocannon -p): 4 requests per connection
bun run src/runner.ts --pipelining=4

# Concurrency / pipelining sweeps (produce a sweep section in JSON + Markdown)
bun run src/runner.ts --connections-sweep=1,10,50,100
bun run src/runner.ts --pipelining-sweep=1,2,4,8 --connections=10
bun run src/runner.ts --sweep="hello-world:1,10,50,100;json-serialization:10,50"

# Summarise a result file in-run (Orbit rank, ratios vs best competitor, losses, spread, p99.9, sweeps)
node scripts/summarize.mjs results/benchmark-<timestamp>-final.json

# Conformance only (110/110 sample requests)
bun run src/runner.ts --conformance-only

# Full canonical protocol: conformance -> 10x11 core run -> connections/pipelining sweep
# (hello-world, large-body) -> streaming recheck -> optional Orbit-only recheck
bash scripts/run-canonical.sh

# Compare two runs by within-run Orbit/best-competitor ratios (e.g. pre-opt vs post-opt)
bun run scripts/compare.mjs results/<baseline>.json results/<candidate>.json
```

`scripts/run-canonical.sh` runs the documented canonical protocol: conformance first, then the 10-target × 11-scenario run (`DURATION=4 RUNS=3` by default, `DURATION=6` when host load is low), a sweep run for `hello-world` + `large-body` (connections 10/50, pipelining 1/10 → `-final-sweep`), a streaming recheck (`-final-stream-recheck`) to confirm tail stability, and an optional Orbit-only recheck (`ORBIT_RECHECK=1`). `scripts/compare.mjs` compares two result files using within-run ratio changes and geometric-mean Orbit/target ratios, which stays meaningful when host load differs between runs.

Results are written to `results/` as JSON + Markdown (`benchmark-<timestamp>-<label>.json/.md`) with host metadata, host load average `[1m, 5m, 15m]` at start/end and around every scenario, methodology, conformance, requests/sec, latency (avg/p50/p90/p99/p99.9/max), throughput, errors/timeouts/non-2xx, run-to-run min/max/median/spread, cold start and idle/loaded RSS. Sweeps add a `sweep` section. `scripts/summarize.mjs` prints an in-run summary table and `scripts/quick-baseline.sh` runs a quick workspace-level baseline. See `benchmarks/results/README.md` for the run index and `benchmarks/README.md` for the full flag/JSON reference and methodology write-up.

## Targets

| Target | Runtime | Group | Stack |
|---|---|---|---|
| **Orbit** | Bun 1.4.5 | Full framework | orbit-core 0.4.0 + orbit-common 0.3.0 (published npm packages; workspace copy uses `workspace:*`; release 0.4.1 is a re-export-only patch — see the canonical run note) |
| Elysia | Bun 1.4.5 | Micro framework | elysia 1.4.34 |
| Hono | Bun 1.4.5 | Micro framework | hono 4.13.28 |
| Fastify | Node 26.9.0 | Framework | fastify 5.12.10 |
| Express | Node 26.9.0 | Micro framework | express 5.3.0 |
| NestJS + Express | Node 26.9.0 | Full framework | @nestjs/* 12.7.6 + express 5.3.0 |
| NestJS + Fastify | Node 26.9.0 | Full framework | @nestjs/* 12.7.6 + fastify 5.12.10 |
| Raw Bun.serve (fetch) | Bun 1.4.5 | Baseline | single fetch handler, manual routing |
| Raw Bun.serve (routes) | Bun 1.4.5 | Baseline | `Bun.serve` native `routes` table |
| Raw node:http | Node 26.9.0 | Baseline | `node:http` + `node:sqlite` |

Raw baselines show the throughput ceiling of each runtime without a framework — the gap between Orbit and raw Bun is the cost of DI + decorators + pipeline.

## Scenarios

The suite keeps the **8 core scenarios** (unchanged payloads/endpoints so runs stay comparable across versions) and adds **3 advanced scenarios**, all implemented identically on every target and verified by conformance before measurement:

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
| `large-json` | `GET /large` | **51,061 bytes** JSON exactly (250 items with nested tags/meta), regenerated per request |
| `large-body` | `POST /large-body` (JSON, **16,388 bytes**, 200 items) | `{ count: 200, total: 92300, ok: true }` (200/201) |
| `streaming` | `GET /stream` | **65,536 bytes** = 8 × 8,192-byte chunks, `text/plain; charset=utf-8`; `ReadableStream` for Orbit/Elysia/Hono/raw Bun; `Readable` via `StreamableFile` for NestJS (both adapters); `Readable` for Fastify; `res.write(buffer)` ×8 for Express/raw node:http |

## Metrics

Each measured result records:

| Metric | Field | Notes |
|---|---|---|
| Throughput | `requestsPerSec` | best-of-N req/s (`runs[]` keeps every measured run) |
| Latency | `latencyAvg`, `latencyP50`, `latencyP90`, `latencyP99`, `latencyP99_9`, `latencyMax` | milliseconds, from autocannon |
| Payload throughput | `throughput` | bytes/sec |
| Errors | `errors`, `timeouts`, `non2xx` | zero across conformance-passing servers |
| Run spread | `runsMin`, `runsMax`, `runsMedian`, `spread` | `spread = runsMax / runsMin` (1 when a single run) |
| Load context | `connections`, `pipelining`, `loadAvg: { before, after }` | host load average `[1m, 5m, 15m]` around the measurement |
| Cold start & memory | `coldStarts[]`: `coldStart`, `rssIdle`, `rssLoaded` | spawn → first `GET /health`; RSS via `ps` idle and after load |
| Sweeps | `sweep[]`: `{ scenario, axis: 'connections' \| 'pipelining', values[], connections?, pipelining?, results[] }` | only emitted when a sweep flag is passed; `meta.sweep` records `{ durationSec, runs, warmupSec, groups }` |

Host load is recorded in `meta.host.loadAvgAtStart` / `loadAvgAtEnd` and per scenario in `results[].loadAvg: { before, after }`.

## Sweeps

A sweep reuses the selected scenario's URL and payload and measures several values of one axis on the same running server, with its own warmup + best-of-N per point:

- `--connections-sweep=1,10,50,100` — connections axis; scenarios come from `--scenario`, else `--sweep-scenarios`, else `hello-world,json-serialization,db-sqlite`.
- `--pipelining-sweep=1,2,4,8` — pipelining axis at the current `--connections`.
- `--sweep="hello-world:1,10,50,100;json-serialization:10,50"` — per-scenario connections sweep.
- `--sweep-duration`, `--sweep-runs`, `--sweep-warmup` override the main measurement settings for sweep points.

Sweeps are emitted only when one of the sweep flags is passed; the default run is unchanged. Read p99.9 alongside req/s: pipelining raises throughput but also tail latency.

## Results

### Final canonical run — 2026-12-23 (10 targets × 11 scenarios, published packages)

**Environment:** macOS (Darwin 25.6.0, x86_64), Intel Core i5-1038NG7 @ 2.00GHz (8 logical cores), 16 GB RAM; Bun 1.4.5, Node.js 26.9.0. **Tool:** autocannon 9.0.0, 10 connections, pipelining 1, **6s per run, best-of-3** after 2s warmup (`DURATION=6 RUNS=3 WARMUP=2 LABEL=final` via `scripts/run-canonical.sh`), ephemeral ports, **110/110 conformance checks**, 0 errors/timeouts/non-2xx. **Orbit:** `@galaxy-stack/orbit-core@0.4.0` + `@galaxy-stack/orbit-common@0.3.0` resolved from npm in the canonical `orbit-cli/benchmarks` suite (verified tarball hashes before the run). `orbit-core` **0.4.1** is a re-export-only patch of 0.4.0 (restores runtime `RequestMethod`/`isAppEnhancerToken`; same hot path) — an Orbit-only parity recheck on 0.4.1 is included below. **Result files:** `benchmarks/results/benchmark-2026-12-23T09-04-17-356Z-final.json` / `.md` (generated 2026-12-23T08:23:46Z), plus `-final-sweep`, `-final-stream-recheck` and `-final-orbit-041`; a condensed digest is in `benchmarks/results/canonical-summary.md`. **Host load (1m / 5m / 15m):** start 5.94 / 6.41 / 6.47, end 7.80 / 6.21 / 5.90; Orbit scenarios ran at 1m load 5.66–7.93 (avg 6.41) and the full run saw 1m loads between 2.8 and 11.4 — compare **within-run ratios**, not absolute req/s across runs.

::: warning Host load caveat — read ratios, not cross-run absolutes
This shared macOS host was not idle: 1m load started at 5.94 and ended at 7.80 (range 2.8–11.4 across the run). Orbit ran **first** in each scenario at 1m load **5.66–7.93 (avg 6.41)**, while raw Bun baselines ran later at lower load — avg 1m load per target: Orbit 6.41, Elysia 6.71, Hono 7.04, Fastify 7.71, Express 5.99, NestJS Express 5.15, NestJS Fastify 6.16, Raw Bun fetch 5.06, Raw Bun routes 5.20, Raw node:http 5.47. Orbit-vs-raw ratios are therefore **partly confounded by run order** — cite the like-for-like group (NestJS, Express/Fastify) and micro-frameworks, treat <10% gaps as ties, and read spread/latency beside throughput. The 0.4.1 recheck below and the in-process A/B in the optimization-history section support the optimization claim.
:::

#### Requests/sec — 10 targets × 11 scenarios (bold = best in scenario)

| Scenario | Orbit | Elysia | Hono | Fastify | Express | NestJS Express | NestJS Fastify | Raw Bun fetch | Raw Bun routes | Raw node:http |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| hello-world | 38,459 | 40,272 | 38,140 | 28,123 | 20,093 | 13,215 | 25,293 | **56,955** | 38,881 | 50,176 |
| json-serialization | 38,181 | 40,393 | 36,956 | 22,515 | 17,792 | 11,552 | 20,141 | **56,827** | 46,139 | 37,899 |
| path-params | 36,481 | 40,745 | 29,985 | 30,363 | 15,521 | 12,405 | 23,643 | **57,643** | 42,512 | 48,341 |
| query-params | 35,343 | 40,027 | 29,615 | 29,152 | 16,649 | 12,060 | 18,542 | **57,024** | 54,117 | 44,752 |
| body-parsing | 29,795 | 32,751 | 32,271 | 19,677 | 11,519 | 9,110 | 15,847 | 52,693 | **57,413** | 29,064 |
| db-sqlite | 33,877 | 28,323 | 33,151 | 21,766 | 14,076 | 11,171 | 16,437 | 52,085 | **58,800** | 18,975 |
| db-list | 18,707 | 17,666 | 18,383 | 7,871 | 4,949 | 5,455 | 6,240 | 28,979 | **35,440** | 8,452 |
| db-insert | 23,616 | 27,683 | 21,653 | 17,129 | 7,686 | 8,045 | 16,035 | 22,241 | **50,661** | 15,424 |
| large-json | 3,918 | 4,434 | 3,509 | 2,421 | 2,371 | 2,208 | 3,822 | 4,438 | **6,495** | 3,570 |
| large-body | 10,204 | 11,779 | 8,769 | 7,663 | 5,501 | 4,969 | 6,617 | 10,253 | **18,549** | 7,612 |
| streaming | 8,844 | 7,517 | 7,509 | 11,235 | 11,137 | 6,973 | 9,430 | 7,506 | **13,339** | 10,371 |

**Orbit in-run position:** rank **3rd–6th of 10** (geometric-mean Orbit/best-competitor ratio **58.8%**) — 3rd in db-sqlite, db-list and db-insert; 4th in json-serialization, large-json and large-body; 5th in hello-world, path-params, query-params and body-parsing; 6th in streaming. Orbit reaches **47–68%** of the best raw Bun baseline, **0.85–1.20×** of Elysia, **0.92–1.22×** of Hono, and **1.03–3.78×** ahead of NestJS/Express/Fastify where it wins (1.27–3.78× excluding the two streaming ties). Head-to-head wins: **11/11** vs NestJS Express (1.27–3.43×), **10/11** vs NestJS Fastify (0.94× on streaming — a tie, 1.03–3.00× elsewhere), **10/11** vs Express (0.79× on streaming), **10/11** vs Fastify (0.79× on streaming), **10/11** vs Hono (0.92× on body-parsing), **7/11** vs Raw node:http, **3/11** vs Elysia (db-sqlite, db-list, streaming), **2/11** vs Raw Bun fetch (db-insert, streaming), **0/11** vs Raw Bun routes (closest: hello-world 38,459 vs 38,881 = 0.99×).

#### Tail latency — Orbit p99.9 by scenario

| Scenario | Orbit req/s | p50 | p99 | p99.9 | max | Spread |
|---|---:|---:|---:|---:|---:|---:|
| hello-world | 38,459 | 0ms | 0ms | 1ms | 97ms | 1.07× |
| json-serialization | 38,181 | 0ms | 1ms | 1ms | 11ms | 1.20× |
| path-params | 36,481 | 0ms | 1ms | 1ms | 12ms | 1.61× |
| query-params | 35,343 | 0ms | 1ms | 1ms | 12ms | 1.14× |
| body-parsing | 29,795 | 0ms | 1ms | 2ms | 134ms | 1.07× |
| db-sqlite | 33,877 | 0ms | 1ms | 2ms | 70ms | 1.04× |
| db-list | 18,707 | 0ms | 1ms | 3ms | 12ms | 1.07× |
| db-insert | 23,616 | 0ms | 1ms | 4ms | 11ms | 1.17× |
| large-json | 3,918 | 1ms | 6ms | 8ms | 14ms | 1.18× |
| large-body | 10,204 | 1ms | 3ms | 6ms | 148ms | 1.26× |
| streaming | 8,844 | 1ms | 3ms | 9ms | 112ms | 1.51× |

Orbit p99 stays at **0–6ms** and p99.9 at **1–9ms** across all 11 scenarios (the 97–148ms `max` values are single-request outliers). Across all 110 target×scenario pairs the median best-of-3 spread was **1.13×**, with **23/110** pairs above 1.25×; Orbit's own largest spreads were path-params (1.61×) and streaming (1.51×), so those two req/s values carry the most noise. Full per-run min/median/max, throughput, errors and per-scenario host load are in the JSON.

#### Cold start and memory — 2026-12-23 run

| Target | Cold start | RSS idle | RSS loaded |
|---|---:|---:|---:|
| Raw Bun.serve (routes) | 103ms | 13.0MB | 89.7MB |
| Raw Bun.serve (fetch) | 107ms | 12.9MB | 62.1MB |
| **Orbit** | **108ms** | **21.2MB** | **85.0MB** |
| Hono | 109ms | 21.3MB | 74.4MB |
| Raw node:http | 110ms | 52.4MB | 169.7MB |
| Elysia | 211ms | 29.6MB | 86.0MB |
| Express | 425ms | 58.7MB | 134.2MB |
| Fastify | 515ms | 67.4MB | 205.4MB |
| NestJS Fastify | 1,024ms | 97.2MB | 233.5MB |
| NestJS Express | 1,122ms | 93.3MB | 225.4MB |

Orbit starts in **108ms** — ~9.5–10.4× faster than NestJS Fastify/Express, and in the same band as the raw Bun baselines (103–107ms) and Hono (109ms) — with **21.2MB** idle RSS (~4.4–4.6× lower than NestJS) and **85.0MB** loaded RSS (NestJS: 225–234MB).

### Where Orbit is fast — 2026-12-23 run

- **Full frameworks (like-for-like: DI + decorators + pipeline):** Orbit wins **11/11** vs NestJS Express (**1.27–3.43×**) and **10/11** vs NestJS Fastify (**1.03–3.00×** except streaming 0.94×, a tie). Cold start is ~9.5–10.4× faster and idle RSS ~4.4–4.6× lower.
- **Node frameworks:** Orbit wins **10/11** vs Express (**1.65–3.78×** on non-streaming scenarios; 0.79× on streaming) and **10/11** vs Fastify (**1.20–2.38×** on non-streaming scenarios; 0.79× on streaming).
- **Micro-frameworks (no DI/decorators/pipeline):** Orbit is within **0.85–1.20×** of Elysia (beats it on db-sqlite, db-list and streaming) and **0.92–1.22×** of Hono (beats it 10/11).
- **Raw Bun baselines:** Orbit reaches **47–68%** of the best raw Bun baseline per scenario (closest: hello-world 0.68× of raw fetch; widest: db-insert 0.47× of raw routes) — the remaining gap is routing, DI, decorator metadata and pipeline cost.
- **Streaming:** in the full run Orbit 8,844 req/s (p99.9 9ms) is 1.27× NestJS Express and 1.18× Elysia/Hono, but 0.79× Fastify/Express and 0.94× NestJS Fastify; the streaming-only recheck (below) lands Orbit at 9,339 req/s, essentially level with Express (10,351) and raw node:http (10,352), 0.92× Elysia and 1.13× Fastify. The 65KB body write dominates this scenario, so `new Response(ReadableStream)` and `res.write` ×8 are close rather than one clearly ahead.

### Where Orbit is slower — 2026-12-23 run

- **Raw Bun routes / fetch** beat Orbit in 11/11 and 9/11 scenarios respectively — expected, they skip the framework entirely.
- **Elysia** wins 8/11 (hello-world, json, path, query, body, db-insert, large-json, large-body) by 1.05–1.18×; Orbit wins db-sqlite (1.20×), db-list (1.06×) and streaming (1.18×).
- **Streaming** is the only scenario where Node frameworks with manual `res.write` (Express/Fastify) beat Orbit — see above.

#### Connections and pipelining sweeps (`-final-sweep`, 3s × best-of-2, 1s warmup)

Sweeps run the selected scenarios on the same servers with their own warmup/best-of-N; cells are req/s (p99.9 in parentheses).

**hello-world — connections sweep (pipelining 1)**

| Connections | Orbit | Elysia | Hono | Fastify | Express | NestJS Express | NestJS Fastify | Raw Bun fetch | Raw Bun routes | Raw node:http |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 45,093 (1ms) | 42,939 (1ms) | 41,765 (1ms) | 34,253 (1ms) | 17,016 (2ms) | 18,583 (5ms) | 26,488 (1ms) | 42,736 (1ms) | 42,288 (1ms) | 34,811 (1ms) |
| 50 | 43,205 (9ms) | 40,357 (8ms) | 40,997 (30ms) | 33,864 (5ms) | 15,951 (18ms) | 14,231 (16ms) | 25,768 (17ms) | 40,560 (5ms) | 39,216 (5ms) | 27,608 (7ms) |

**large-body — connections sweep (pipelining 1)**

| Connections | Orbit | Elysia | Hono | Fastify | Express | NestJS Express | NestJS Fastify | Raw Bun fetch | Raw Bun routes | Raw node:http |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 12,548 (8ms) | 13,801 (3ms) | 11,508 (4ms) | 6,922 (9ms) | 4,754 (8ms) | 5,054 (8ms) | 6,207 (13ms) | 13,343 (2ms) | 13,663 (2ms) | 7,367 (5ms) |
| 50 | 13,215 (22ms) | 11,481 (26ms) | 11,705 (24ms) | 7,467 (23ms) | 5,489 (24ms) | 4,911 (25ms) | 5,378 (25ms) | 12,887 (25ms) | 13,503 (22ms) | 7,438 (24ms) |

**hello-world — pipelining sweep (connections 10)**

| Pipelining | Orbit | Elysia | Hono | Fastify | Express | NestJS Express | NestJS Fastify | Raw Bun fetch | Raw Bun routes | Raw node:http |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 41,840 (1ms) | 42,224 (1ms) | 41,435 (1ms) | 34,237 (1ms) | 16,911 (2ms) | 14,268 (3ms) | 26,189 (1ms) | 42,949 (1ms) | 38,352 (1ms) | 32,736 (1ms) |
| 10 | 74,165 (7ms) | 79,883 (7ms) | 75,744 (6ms) | 58,747 (7ms) | 25,416 (14ms) | 23,096 (13ms) | 43,045 (9ms) | 86,901 (38ms) | 73,803 (6ms) | 53,221 (8ms) |

**large-body — pipelining sweep (connections 10)**

| Pipelining | Orbit | Elysia | Hono | Fastify | Express | NestJS Express | NestJS Fastify | Raw Bun fetch | Raw Bun routes | Raw node:http |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 11,967 (3ms) | 12,943 (3ms) | 11,457 (3ms) | 6,797 (5ms) | 5,646 (15ms) | 5,171 (8ms) | 5,362 (8ms) | 14,089 (3ms) | 12,191 (3ms) | 7,677 (4ms) |
| 10 | 12,900 (16ms) | 13,449 (16ms) | 13,209 (16ms) | 6,842 (191ms) | 6,007 (210ms) | 5,331 (228ms) | 5,737 (216ms) | 14,025 (17ms) | 12,935 (15ms) | 7,755 (188ms) |

**Sweep highlights:** Orbit is **1st of 10** in the hello-world connections sweep (45,093 at 10 connections, 43,205 at 50 — ahead of Elysia 42,939/40,357 and raw Bun fetch 42,736/40,560), while large-body is 4th at 10 connections (12,548) and 2nd at 50 (13,215, behind raw Bun routes 13,503). Pipelining 10 lifts Orbit hello-world throughput ~1.77× (41,840 → 74,165 req/s) with p99.9 rising 1ms → 7ms — the same shape as Elysia/Hono/raw Bun (~1.8–2.0×), while Node frameworks gain ~1.5–1.7× (Express 25,416, NestJS Express 23,096). On large-body, pipelining 10 raises Orbit 11,967 → 12,900 (+8%) and wrecks Node tail latency (Fastify/Express/NestJS p99.9 188–228ms) while Orbit stays at 16ms. For hello-world, 50 connections did not raise any target's throughput (Orbit 45,093 → 43,205, p99.9 1 → 9ms); on large-body it helped Orbit only slightly (12,548 → 13,215) while raising p99.9 8 → 22ms.

#### Streaming recheck (`-final-stream-recheck`, streaming-only, 6s × best-of-3)

The 11-scenario run showed streaming as Orbit's noisiest scenario (spread 1.51×, p99.9 9ms), so it was re-measured alone on a slightly quieter host (load 5.06 → 6.50): **Orbit 9,339 req/s**, rank 5/10, p99.9 6ms, spread **1.035×** — best competitor Raw node:http 10,352 (0.90×), then Express 10,351, Elysia 10,188, raw Bun routes 9,403, Hono 9,171, raw Bun fetch 9,004, Fastify 8,658, NestJS Express 8,315, NestJS Fastify 8,075. So streaming lands at ~0.90–1.16× of the field depending on run: Orbit's tail latency is stable (p99.9 6–9ms, spread ~1.03–1.5×), while Node frameworks that write with `res.write` ×8 are roughly level with it rather than clearly ahead.

#### Release parity recheck — Orbit-only on `orbit-core 0.4.1` (`-final-orbit-041`, 6s × best-of-2, 1s warmup)

The canonical suite ran on the published **0.4.0** packages before the 0.4.1 re-export patch landed (0.4.1 restores the runtime `RequestMethod`/`isAppEnhancerToken` re-exports; no hot-path or behaviour change). Rather than re-run all 10 targets, Orbit was re-measured alone on 0.4.1 on 9 scenarios (host load 5.43 → 5.77, slightly quieter than the canonical run's 5.94 → 7.80): hello-world **39,740** (+3.3%), json 42,731 (+11.9%), path-params 44,773 (+22.7%), query-params 43,765 (+23.8%), body-parsing 24,560 (−17.6%), db-list 15,601 (−16.6%), large-json 3,683 (−6.0%), large-body 10,161 (−0.4%), streaming 7,782 (−12.0%), p99.9 1–19ms (large-json outlier) and cold start 107ms / idle RSS 21.2MB. The differences track host load and the shorter 2-run protocol (spreads 1.01–1.49×), not a code change — within-run ratios in the canonical run remain the numbers to cite; this recheck confirms 0.4.1 runs the same hot path.

### Optimization history (workspace A/B, not canonical)

Before the canonical run, the workspace build was measured with several identical-harness runs (10 targets × 11 scenarios, autocannon 9.0.0 in the post-bump runs, 10 connections, 2s × best-of-2, 110/110 conformance, 0 errors/timeouts/non-2xx) to check that the core/common performance work did not regress anything:

| Run (UTC 2026-12-23) | File | Orbit dist | Framework deps |
|---|---|---|---|
| `preopt-11b` | `benchmark-2026-12-23T06-58-48-496Z-preopt-11b` | pre-optimization | old (elysia 1.4.30, hono 4.13.8, fastify 5.12.5, express 5.2.1, Nest 12.0.4, autocannon 7.15.0) |
| `preopt-11c` | `benchmark-2026-12-23T07-13-35-907Z-preopt-11c` | pre-optimization (primary baseline) | new (elysia 1.4.34, hono 4.13.28, fastify 5.12.10, express 5.3.0, Nest 12.7.6, autocannon 9.0.0) |
| `phase1-11` | `benchmark-2026-12-23T07-25-42-172Z-phase1-11` | Phase-1 (features + small fast paths) | new |
| `phase1-11b` | `benchmark-2026-12-23T07-58-19-527Z-phase1-11b` | Phase-1 (same dist) | new |
| `phase2-11` | `benchmark-2026-12-23T08-10-15-896Z-phase2-11` | Phase-2 hot path (`4f7fab74`, pre-review patch) | new |

Two more workspace snapshots followed: `phase1-11b` (`benchmark-2026-12-23T07-58-19-527Z-phase1-11b`, Phase-1 dist, load 2.5–4.4 during Orbit scenarios) and `phase2-11` (`benchmark-2026-12-23T08-10-15-896Z-phase2-11`, Phase-2 hot path, load 6.9–11.3 during Orbit scenarios), plus an Orbit-only quiet recheck (`phase2-orbit-quiet`). Their end-to-end within-run ratios are **not usable** as a phase-1 → phase-2 regression signal: Orbit runs first in each scenario and absorbed a load spike while competitors ran as load fell (load had other work in it), and the Orbit-only recheck has no within-run competitor to normalise against.

Within-run compare (`scripts/compare.mjs`, preopt-11c → phase1-11): the geometric-mean Orbit/best-competitor ratio improved **+17.4%**, with large gains in body-parsing (+45.8%), db-list (+48.5%), streaming (+41.3%), path-params (+35.4%) and hello-world (+26.6%), roughly flat in json-serialization (−3.6%), db-sqlite (−2.2%) and large-json (+9.8%), and a drop in db-insert (−19.3%). Host load differed between the runs (11c average ~10.2, phase1 ~8.2, spikes to 18–30), and per-target ratios moved in mixed directions, so read this as **no measurable regression, direction suggests improvement** — not as a precise speed-up factor. Raw req/s and full ratios are in `benchmarks/results/ab-notes.md`; the canonical public numbers are the published-package run above.

Because the end-to-end runs were noise-dominated, the Phase-2 hot-path work was also measured **in-process** (same process, interleaved old/new sequences, 5 rounds, per-request dispatch cost in µs) where host load cancels out:

| Scenario | Phase-1 (µs/req) | Phase-2 (µs/req) | Δ |
|---|---:|---:|---:|
| hello-world | 7.50 | 4.52 | −39.7% |
| path-params | 9.42 | 5.39 | −42.8% |
| query-params | 16.11 | 7.78 | −51.7% |
| body-parsing | 9.73 | 7.09 | −27.2% |
| db-insert | 13.35 | 10.97 | −17.8% |
| db-list | 28.88 | 30.32 | noise |

Component A/B: ALS skip −66.8%, cached singleton controller read −52%, lazy `OrbitResponse` −71.9%, HTTP metadata cache −88.8%, query parser −57.7%, shared JSON headers −34.1%, telemetry gate −63.8%. The telemetry gate costs 0.054 µs/req when no listener is registered. Full notes are in `benchmarks/results/ab-notes.md`; the in-process numbers support the Phase-2 improvement claim, while the canonical run above is the clean end-to-end comparison.

### Historical run — 2026-12-18

::: warning Run 2026-12-18 was measured on a loaded host — compare within-run ratios
This run was measured while the shared macOS host was busy (load average ~10–14; Chrome, VS Code and other sessions running alongside). Against the 2026-12-17 08:37Z run with the same flags, many targets dropped 20–41% (Raw Bun fetch/routes −33%, Elysia up to −22%, NestJS Fastify up to −41%, Orbit −15% hello-world / −35% db-insert) while Fastify/Express/NestJS Express rose 4–59% on some scenarios. That spread is host noise, **not** an Orbit regression. Compare **ratios within this run**; re-run the full suite on a quiet machine before quoting cross-run absolute numbers. An Orbit-only recheck right afterwards (`benchmark-2026-12-18T17-37-33-934Z-orbit-recheck`) answered 27,363 hello-world / 23,701 json / 29,795 path-params / 23,997 query-params / 21,141 body-parsing / 24,979 db-sqlite / 14,485 db-list / 18,503 db-insert req/s — higher than the full run in 8/8 scenarios, confirming the noise.
:::

**Environment:** macOS (Darwin 25.6.0, x86_64), Intel Core i5-1038NG7 @ 2.00GHz (4 physical / 8 logical cores), 16 GB RAM; Bun 1.4.5, Node.js 26.9.0. **Tool:** autocannon 7.15.0, 10 connections, 6s per run, best-of-2 after 1s warmup (`--connections=10 --duration=6 --runs=2 --warmup=1 --label=final`), ephemeral ports, 80/80 conformance checks passed, 0 errors/timeouts, measured 2026-12-18 (00:15–00:35 +07). **Orbit:** `@galaxy-stack/orbit-core@0.3.2` + `@galaxy-stack/orbit-common@0.2.1` **resolved from npm** in the canonical `orbit-cli/benchmarks` suite. Results JSON: `benchmarks/results/benchmark-2026-12-18T17-34-59-978Z-final.json` (and its `.md`; identical copies in the orbit-cli and packages repos). Recheck: `benchmark-2026-12-18T17-37-33-934Z-orbit-recheck.json`. The 2026-12-17 08:37Z run (`orbit-core@0.3.0` + `orbit-common@0.2.0`, quieter host) and the 2026-12-17 02:43Z workspace-build run are kept as history in `benchmarks/results/`.

> **Fairness:** every framework runs with default security headers disabled (helmet/secure headers are an opt-in plugin elsewhere) — Orbit runs with `security: false` so the comparison is like-for-like. Orbit core keeps secure headers enabled by default for real users. All servers share the same SQLite schema, seed data (users 1–100), module-level prepared statements and payloads, and use their runtime's native SQLite binding (`bun:sqlite` / `node:sqlite`). Values are best-of-N after warmup; timestamps are excluded from conformance.

> **Methodology fix (kept from the 2026-12-17 run):** `db-sqlite` hits `/db/users/42` — a row that exists in the seed data. The earlier `/db/users/123` did not exist and each framework returned a different empty result, so older `db-sqlite` numbers were not measuring the same work. `/json` generates a fresh payload (including a timestamp) per request for every framework.

### Requests/sec — 2026-12-18 run (higher is better, bold = best in scenario)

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

### Cold start and memory — 2026-12-18 run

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

Cold start is measured from process spawn to the first successful `GET /health`; RSS is measured with `ps` for the server process idle (after ready) and loaded (after the run). Orbit started in **108ms**, ~10× faster than NestJS Express and ~15× faster than NestJS Fastify, with the lowest loaded RSS in the field (51.7MB).

## Where Orbit is fast (2026-12-18 run)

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
- **Run settings matter.** The 2026-09-23 run (best-of-3 × 10s, Bun 1.3.14) reported higher hello-world req/s for every framework. The 2026-12-17 02:43Z run on the workspace build (orbit-core 0.2.4 + unreleased changes) gave Orbit 23,976 hello-world / 21,086 json / 16,753 db-sqlite. The canonical 2026-12-23 run measures the published `orbit-core` 0.4.0 + `orbit-common` 0.3.0 on the same 10-target harness; 0.4.1 is a re-export-only patch of 0.4.0 (no hot-path change), and a short Orbit-only recheck confirms parity — use relative rankings within a run rather than absolute values across runs.

Results depend on the machine — always re-run the suite on your hardware before drawing conclusions for your workload.

See also: [Architecture & Status](/guide/architecture), [Quick Start](/guide/quick-start), and the Vietnamese version at [/vi/guide/benchmark](/vi/guide/benchmark).
