# Benchmark hiệu năng

Orbit được đo hiệu năng thực tế so với các framework JS phổ biến và các baseline runtime thuần: **Elysia, Hono, Fastify, Express, NestJS (Express/Fastify)** cùng **Raw Bun.serve (fetch), Raw Bun.serve (routes) và Raw node:http**. Bộ benchmark đầy đủ nằm trong repo [orbit-cli](https://github.com/galaxy-orbit/orbit-cli) tại thư mục `benchmarks/` (được đồng bộ sang `benchmarks/` trong repo packages) — hãy clone về và chạy lại trên máy của bạn.

## Yêu cầu

- **Bun ≥ 1.2** (khuyến nghị 1.4.x) — chạy Orbit, Elysia, Hono và các baseline Bun thuần
- **Node.js ≥ 22.5** (khuyến nghị 26.x) — chạy Express, Fastify, NestJS và Raw node:http (cần module `node:sqlite` tích hợp sẵn)
- `autocannon` được cài cục bộ qua `bun install`; runner tìm `node_modules/.bin/autocannon` và fallback sang `autocannon` trên `PATH`

## Cài đặt và chạy

```bash
git clone https://github.com/galaxy-orbit/orbit-cli.git
cd orbit-cli/benchmarks
bun install

# Full suite: 10 target x 11 scenario, warmup + best-of-N
bun run src/runner.ts

# Mặc định: 10 connection, 10s/lượt, best-of-3, warmup min(2, max(1, duration/3))
bun run src/runner.ts --connections=10 --duration=10 --runs=3 --label=final

# Lệnh nhanh kiểu canonical dùng cho run 2026-12-18 (6s/lượt, best-of-2, warmup 1s)
bun run src/runner.ts --connections=10 --duration=6 --runs=2 --warmup=1 --label=final

# Chạy nhanh hơn
bun run src/runner.ts --duration=5

# Một hoặc vài scenario / target cụ thể
bun run src/runner.ts --scenario=db-sqlite
bun run src/runner.ts --scenario=hello-world,db-list --targets='Orbit,NestJS Express'

# HTTP pipelining (autocannon -p): 4 request mỗi connection
bun run src/runner.ts --pipelining=4

# Quét concurrency / pipelining (thêm mục sweep trong JSON + Markdown)
bun run src/runner.ts --connections-sweep=1,10,50,100
bun run src/runner.ts --pipelining-sweep=1,2,4,8 --connections=10
bun run src/runner.ts --sweep="hello-world:1,10,50,100;json-serialization:10,50"

# Tóm tắt một file kết quả trong-run (hạng Orbit, tỷ lệ vs đối thủ tốt nhất, loss, spread, p99.9, sweep)
node scripts/summarize.mjs results/benchmark-<timestamp>-final.json

# Chỉ kiểm tra conformance (110/110 request mẫu)
bun run src/runner.ts --conformance-only

# Toàn bộ protocol canonical: conformance -> run chính 10x11 -> quét connections/pipelining
# (hello-world, large-body) -> recheck streaming -> recheck Orbit-only tùy chọn
bash scripts/run-canonical.sh

# So sánh 2 run bằng tỷ lệ trong-run Orbit/đối thủ tốt nhất (vd. trước tối ưu vs sau tối ưu)
bun run scripts/compare.mjs results/<baseline>.json results/<candidate>.json
```

`scripts/run-canonical.sh` chạy protocol canonical đã tài liệu hóa: conformance trước, rồi run 10 target × 11 scenario (`DURATION=4 RUNS=3` mặc định, `DURATION=6` khi host load thấp), run quét cho `hello-world` + `large-body` (connections 10/50, pipelining 1/10 → `-final-sweep`), recheck streaming (`-final-stream-recheck`) để xác nhận độ ổn định đuôi, và recheck Orbit-only tùy chọn (`ORBIT_RECHECK=1`). `scripts/compare.mjs` so sánh 2 file kết quả bằng thay đổi tỷ lệ trong-run và geometric mean tỷ lệ Orbit/target, vẫn có ý nghĩa khi host load khác nhau giữa hai run.

Kết quả được lưu vào `results/` dạng JSON + Markdown (`benchmark-<timestamp>-<label>.json/.md`) gồm metadata máy, load average host `[1m, 5m, 15m]` lúc đầu/cuối và quanh từng scenario, methodology, conformance, requests/sec, latency (avg/p50/p90/p99/p99.9/max), throughput, errors/timeouts/non-2xx, min/max/median/spread giữa các lượt, cold start và RSS idle/loaded. Chế độ quét thêm mục `sweep`. `scripts/summarize.mjs` in bảng tóm tắt trong-run và `scripts/quick-baseline.sh` chạy baseline nhanh trên bản workspace. Xem `benchmarks/results/README.md` cho chỉ mục các run và `benchmarks/README.md` cho đầy đủ flag/JSON và methodology.

## Các target (10)

| Target | Runtime | Nhóm | Stack |
|---|---|---|---|
| **Orbit** | Bun 1.4.5 | Full framework | orbit-core 0.4.0 + orbit-common 0.3.0 (package npm đã publish; bản workspace dùng `workspace:*`; bản phát hành 0.4.1 là patch chỉ khôi phục re-export — xem ghi chú run canonical) |
| Elysia | Bun 1.4.5 | Micro framework | elysia 1.4.34 |
| Hono | Bun 1.4.5 | Micro framework | hono 4.13.28 |
| Fastify | Node 26.9.0 | Framework | fastify 5.12.10 |
| Express | Node 26.9.0 | Micro framework | express 5.3.0 |
| NestJS + Express | Node 26.9.0 | Full framework | @nestjs/* 12.7.6 + express 5.3.0 |
| NestJS + Fastify | Node 26.9.0 | Full framework | @nestjs/* 12.7.6 + fastify 5.12.10 |
| Raw Bun.serve (fetch) | Bun 1.4.5 | Baseline | một fetch handler, tự route |
| Raw Bun.serve (routes) | Bun 1.4.5 | Baseline | bảng `routes` gốc của `Bun.serve` |
| Raw node:http | Node 26.9.0 | Baseline | `node:http` + `node:sqlite` |

Baseline raw cho biết trần throughput của từng runtime khi không có framework nào — khoảng cách giữa Orbit và raw Bun chính là chi phí của DI + decorators + pipeline.

## Các scenario

Bộ suite giữ **8 scenario cơ bản** (payload/endpoint không đổi để so sánh được xuyên phiên bản) và thêm **3 scenario nâng cao**, tất cả cài đặt giống nhau trên mọi target và được kiểm tra conformance trước khi đo:

| Scenario | Request | Kiểm tra |
|---|---|---|
| `hello-world` | `GET /` | `{ message: 'Hello World!' }` |
| `json-serialization` | `GET /json` | Object lồng nhau phức tạp (address, tags, metadata) |
| `path-params` | `GET /users/123` | `{ id: '123', name: 'User 123' }` |
| `query-params` | `GET /search?q=test&page=1&limit=10` | `{ q, page: 1, limit: 10 }` |
| `body-parsing` | `POST /users` (JSON) | Echo body + `id` số (200/201) |
| `db-sqlite` | `GET /db/users/42` | Row thật từ SQLite (seed 1..100) |
| `db-list` | `GET /db/users` | 50 row, ~2.7KB JSON |
| `db-insert` | `POST /db/users` (JSON) | INSERT prepared statement + trả row |
| `large-json` | `GET /large` | JSON **51.061 byte** chính xác (250 item có tags/meta lồng nhau), generate lại mỗi request |
| `large-body` | `POST /large-body` (JSON **16.388 byte**, 200 item) | `{ count: 200, total: 92300, ok: true }` (200/201) |
| `streaming` | `GET /stream` | **65.536 byte** = 8 × chunk 8.192 byte, `text/plain; charset=utf-8`; `ReadableStream` cho Orbit/Elysia/Hono/raw Bun; `Readable` qua `StreamableFile` cho NestJS (cả hai adapter); `Readable` cho Fastify; `res.write(buffer)` ×8 cho Express/raw node:http |

## Các chỉ số

Mỗi kết quả đo ghi lại:

| Chỉ số | Field | Ghi chú |
|---|---|---|
| Throughput | `requestsPerSec` | req/s best-of-N (`runs[]` giữ mọi lượt đo) |
| Latency | `latencyAvg`, `latencyP50`, `latencyP90`, `latencyP99`, `latencyP99_9`, `latencyMax` | mili-giây, từ autocannon |
| Throughput payload | `throughput` | byte/giây |
| Lỗi | `errors`, `timeouts`, `non2xx` | bằng 0 với server đạt conformance |
| Độ lệch giữa các lượt | `runsMin`, `runsMax`, `runsMedian`, `spread` | `spread = runsMax / runsMin` (1 nếu một lượt) |
| Ngữ cảnh tải | `connections`, `pipelining`, `loadAvg: { before, after }` | load average host `[1m, 5m, 15m]` trước/sau khi đo |
| Cold start & bộ nhớ | `coldStarts[]`: `coldStart`, `rssIdle`, `rssLoaded` | spawn → `GET /health` đầu tiên; RSS qua `ps` lúc idle và sau tải |
| Quét | `sweep[]`: `{ scenario, axis: 'connections' \| 'pipelining', values[], connections?, pipelining?, results[] }` | chỉ có khi truyền flag quét; `meta.sweep` ghi `{ durationSec, runs, warmupSec, groups }` |

Load average được ghi trong `meta.host.loadAvgAtStart` / `loadAvgAtEnd` và theo từng scenario trong `results[].loadAvg: { before, after }`.

## Quét (sweep)

Một sweep dùng lại URL/payload của scenario được chọn và đo nhiều giá trị của một trục trên cùng server đang chạy, với warmup + best-of-N riêng cho từng điểm:

- `--connections-sweep=1,10,50,100` — trục connections; scenario lấy từ `--scenario`, nếu không có thì `--sweep-scenarios`, nếu không thì `hello-world,json-serialization,db-sqlite`.
- `--pipelining-sweep=1,2,4,8` — trục pipelining tại `--connections` hiện tại.
- `--sweep="hello-world:1,10,50,100;json-serialization:10,50"` — sweep connections theo từng scenario.
- `--sweep-duration`, `--sweep-runs`, `--sweep-warmup` ghi đè cấu hình đo chính cho các điểm sweep.

Sweep chỉ được xuất khi truyền một trong các flag sweep; run mặc định không đổi. Đọc p99.9 song song với req/s: pipelining tăng throughput nhưng cũng tăng latency đuôi.

## Kết quả

### Run canonical cuối — 2026-12-23 (10 target × 11 scenario, package đã publish)

**Môi trường:** macOS (Darwin 25.6.0, x86_64), Intel Core i5-1038NG7 @ 2.00GHz (8 luồng), 16 GB RAM; Bun 1.4.5, Node.js 26.9.0. **Tool:** autocannon 9.0.0, 10 connections, pipelining 1, **6s/lượt, best-of-3** sau 2s warmup (`DURATION=6 RUNS=3 WARMUP=2 LABEL=final` qua `scripts/run-canonical.sh`), cổng ephemeral, **110/110 kiểm tra conformance**, 0 lỗi/timeout/non-2xx. **Orbit:** `@galaxy-stack/orbit-core@0.4.0` + `@galaxy-stack/orbit-common@0.3.0` cài từ npm trong suite canonical `orbit-cli/benchmarks` (đã xác minh hash tarball trước khi chạy). `orbit-core` **0.4.1** là patch chỉ khôi phục re-export của 0.4.0 (trả lại runtime `RequestMethod`/`isAppEnhancerToken`; không đổi hot path) — recheck tương đương chỉ chạy Orbit trên 0.4.1 nằm bên dưới. **File kết quả:** `benchmarks/results/benchmark-2026-12-23T09-04-17-356Z-final.json` / `.md` (sinh lúc 2026-12-23T08:23:46Z), kèm `-final-sweep`, `-final-stream-recheck` và `-final-orbit-041`; bản tóm tắt gọn nằm ở `benchmarks/results/canonical-summary.md`. **Host load (1m / 5m / 15m):** đầu 5.94 / 6.41 / 6.47 → cuối 7.80 / 6.21 / 5.90; Orbit chạy ở load 1m 5.66–7.93 (trung bình 6.41) và cả run dao động 2.8–11.4 — hãy so **tỷ lệ trong cùng run**, không so req/s tuyệt đối giữa các run.

::: warning Cảnh báo tải host — đọc tỷ lệ, không đọc số tuyệt đối cross-run
Máy macOS dùng chung này không yên tĩnh: load 1m đầu 5.94 → cuối 7.80 (dao động 2.8–11.4 trong run). Orbit chạy **đầu tiên** ở mỗi scenario với load 1m **5.66–7.93 (trung bình 6.41)**, trong khi baseline raw Bun chạy sau ở load thấp hơn — load 1m trung bình mỗi target: Orbit 6.41, Elysia 6.71, Hono 7.04, Fastify 7.71, Express 5.99, NestJS Express 5.15, NestJS Fastify 6.16, Raw Bun fetch 5.06, Raw Bun routes 5.20, Raw node:http 5.47. Tỷ lệ Orbit-vs-raw vì vậy **bị ảnh hưởng một phần bởi thứ tự chạy** — hãy trích dẫn nhóm like-for-like (NestJS, Express/Fastify) và micro-framework, coi chênh lệch <10% là hòa, và đọc spread/latency song song với throughput. Recheck 0.4.1 bên dưới và A/B in-process ở mục lịch sử tối ưu ủng hộ tuyên bố tối ưu.
:::

#### Requests/sec — 10 target × 11 scenario (in đậm = nhanh nhất mỗi scenario)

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

**Vị trí của Orbit trong run:** hạng **3–6/10** (geometric mean tỷ lệ Orbit/đối thủ tốt nhất **58,8%**) — hạng 3 ở db-sqlite, db-list, db-insert; hạng 4 ở json-serialization, large-json, large-body; hạng 5 ở hello-world, path-params, query-params, body-parsing; hạng 6 ở streaming. Orbit đạt **47–68%** baseline raw Bun tốt nhất mỗi scenario, **0,85–1,20×** Elysia, **0,92–1,22×** Hono, và **1,03–3,78×** trước NestJS/Express/Fastify ở các scenario thắng (1,27–3,78× nếu trừ hai trường hợp streaming coi như hòa). Đối đầu: **11/11** trước NestJS Express (1,27–3,43×), **10/11** trước NestJS Fastify (0,94× ở streaming — coi như hòa; 1,03–3,00× ở các scenario còn lại), **10/11** trước Express (0,79× ở streaming; 1,65–3,78× ở phần còn lại), **10/11** trước Fastify (0,79× ở streaming; 1,20–2,38× ở phần còn lại), **10/11** trước Hono (0,92× ở body-parsing), **7/11** trước Raw node:http, **3/11** trước Elysia (db-sqlite, db-list, streaming), **2/11** trước Raw Bun fetch (db-insert, streaming), **0/11** trước Raw Bun routes (sát nhất: hello-world 38,459 vs 38,881 = 0,99×).

#### Latency đuôi — p99.9 của Orbit theo scenario

| Scenario | Orbit req/s | p50 | p99 | p99.9 | max | Spread |
|---|---:|---:|---:|---:|---:|---:|
| hello-world | 38,459 | 0ms | 0ms | 1ms | 97ms | 1,072× |
| json-serialization | 38,181 | 0ms | 1ms | 1ms | 11ms | 1,195× |
| path-params | 36,481 | 0ms | 1ms | 1ms | 12ms | 1,608× |
| query-params | 35,343 | 0ms | 1ms | 1ms | 12ms | 1,136× |
| body-parsing | 29,795 | 0ms | 1ms | 2ms | 134ms | 1,074× |
| db-sqlite | 33,877 | 0ms | 1ms | 2ms | 70ms | 1,037× |
| db-list | 18,707 | 0ms | 1ms | 3ms | 12ms | 1,069× |
| db-insert | 23,616 | 0ms | 1ms | 4ms | 11ms | 1,172× |
| large-json | 3,918 | 2ms | 6ms | 8ms | 14ms | 1,183× |
| large-body | 10,204 | 0ms | 3ms | 6ms | 148ms | 1,258× |
| streaming | 8,844 | 0ms | 3ms | 9ms | 112ms | 1,514× |

p99 của Orbit giữ ở **0–6ms** và p99.9 ở **1–9ms** trên cả 11 scenario (các giá trị `max` 97–148ms là outlier một request). Trên cả 110 cặp target×scenario, median spread best-of-3 là **1,13×**, có **23/110** cặp vượt 1,25×; spread lớn nhất của riêng Orbit là path-params (1,61×) và streaming (1,51×), nên hai giá trị req/s đó mang nhiều nhiễu nhất. Min/median/max từng lượt, throughput, lỗi và load từng scenario nằm trong JSON.

#### Cold start và bộ nhớ — run 2026-12-23

| Target | Cold start | RSS idle | RSS loaded |
|---|---:|---:|---:|
| Raw Bun.serve (routes) | 103ms | 13MB | 89.7MB |
| Raw Bun.serve (fetch) | 107ms | 12.9MB | 62.1MB |
| **Orbit** | 108ms | 21.2MB | 85MB |
| Hono | 109ms | 21.3MB | 74.4MB |
| Raw node:http | 110ms | 52.4MB | 169.7MB |
| Elysia | 211ms | 29.6MB | 86MB |
| Express | 425ms | 58.7MB | 134.2MB |
| Fastify | 515ms | 67.4MB | 205.4MB |
| NestJS Fastify | 1024ms | 97.2MB | 233.5MB |
| NestJS Express | 1122ms | 93.3MB | 225.4MB |

Orbit khởi động trong **108ms** — nhanh hơn NestJS Fastify/Express **~9,5–10,4×**, cùng dải với baseline raw Bun (103–107ms) và Hono (109ms) — với **21,2MB** RSS idle (thấp hơn NestJS ~4,4–4,6×) và **85,0MB** RSS loaded (NestJS: 225–234MB).

### Orbit nhanh ở đâu — run 2026-12-23

- **Nhóm full framework (like-for-like: DI + decorators + pipeline):** Orbit thắng **11/11** trước NestJS Express (**1,27–3,43×**) và **10/11** trước NestJS Fastify (**1,03–3,00×**, trừ streaming 0,94× coi như hòa). Cold start nhanh hơn ~9,5–10,4× và RSS idle thấp hơn ~4,4–4,6×.
- **Nhóm framework Node:** Orbit thắng **10/11** trước Express (**1,65–3,78×** ở các scenario không streaming; 0,79× ở streaming) và **10/11** trước Fastify (**1,20–2,38×** ở các scenario không streaming; 0,79× ở streaming).
- **Micro-framework (không DI/decorator/pipeline):** Orbit trong khoảng **0,85–1,20×** Elysia (thắng ở db-sqlite, db-list, streaming) và **0,92–1,22×** Hono (thắng 10/11).
- **Baseline raw Bun:** Orbit đạt **47–68%** baseline raw Bun tốt nhất mỗi scenario (sát nhất: hello-world 0,68× raw fetch; rộng nhất: db-insert 0,47× raw routes) — phần khoảng cách còn lại là chi phí routing, DI, metadata decorator và pipeline.
- **Streaming:** ở run đầy đủ Orbit 8,844 req/s (p99.9 9ms) = 1,27× NestJS Express và 1,18× Elysia/Hono, nhưng 0,79× Fastify/Express và 0,94× NestJS Fastify; recheck riêng streaming (bên dưới) cho Orbit 9,339 req/s, ngang mức Express (10,351) và raw node:http (10,352), 0,92× Elysia và 1,13× Fastify. Body 65KB chi phối scenario này, nên `new Response(ReadableStream)` và `res.write` ×8 gần nhau chứ không bên nào áp đảo.

### Orbit chậm hơn ở đâu — run 2026-12-23

- **Raw Bun routes / fetch** thắng Orbit lần lượt 11/11 và 9/11 scenario — đúng kỳ vọng, chúng bỏ qua toàn bộ framework.
- **Elysia** thắng 8/11 (hello-world, json, path, query, body, db-insert, large-json, large-body) với 1,05–1,18×; Orbit thắng db-sqlite (1,20×), db-list (1,06×) và streaming (1,18×).
- **Streaming** là scenario duy nhất framework Node dùng `res.write` thủ công (Express/Fastify) vượt Orbit — xem ở trên.

#### Quét connections và pipelining (`-final-sweep`, 3s × best-of-2, warmup 1s)

Sweep chạy các scenario chọn trên cùng server với warmup/best-of-N riêng; ô là req/s (p99.9 trong ngoặc).

**hello-world — quét connections (pipelining 1)**

| Connections | Orbit | Elysia | Hono | Fastify | Express | NestJS Express | NestJS Fastify | Raw Bun fetch | Raw Bun routes | Raw node:http |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 45,093 (1ms) | 42,939 (1ms) | 41,765 (1ms) | 34,253 (1ms) | 17,016 (2ms) | 18,583 (5ms) | 26,488 (1ms) | 42,736 (1ms) | 42,288 (1ms) | 34,811 (1ms) |
| 50 | 43,205 (9ms) | 40,357 (8ms) | 40,997 (30ms) | 33,864 (5ms) | 15,951 (18ms) | 14,231 (16ms) | 25,768 (17ms) | 40,560 (5ms) | 39,216 (5ms) | 27,608 (7ms) |

**large-body — quét connections (pipelining 1)**

| Connections | Orbit | Elysia | Hono | Fastify | Express | NestJS Express | NestJS Fastify | Raw Bun fetch | Raw Bun routes | Raw node:http |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 12,548 (8ms) | 13,801 (3ms) | 11,508 (4ms) | 6,922 (9ms) | 4,754 (8ms) | 5,054 (8ms) | 6,207 (13ms) | 13,343 (2ms) | 13,663 (2ms) | 7,367 (5ms) |
| 50 | 13,215 (22ms) | 11,481 (26ms) | 11,705 (24ms) | 7,467 (23ms) | 5,489 (24ms) | 4,911 (25ms) | 5,378 (25ms) | 12,887 (25ms) | 13,503 (22ms) | 7,438 (24ms) |

**hello-world — quét pipelining (connections 10)**

| Pipelining | Orbit | Elysia | Hono | Fastify | Express | NestJS Express | NestJS Fastify | Raw Bun fetch | Raw Bun routes | Raw node:http |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 41,840 (1ms) | 42,224 (1ms) | 41,435 (1ms) | 34,237 (1ms) | 16,911 (2ms) | 14,268 (3ms) | 26,189 (1ms) | 42,949 (1ms) | 38,352 (1ms) | 32,736 (1ms) |
| 10 | 74,165 (7ms) | 79,883 (7ms) | 75,744 (6ms) | 58,747 (7ms) | 25,416 (14ms) | 23,096 (13ms) | 43,045 (9ms) | 86,901 (38ms) | 73,803 (6ms) | 53,221 (8ms) |

**large-body — quét pipelining (connections 10)**

| Pipelining | Orbit | Elysia | Hono | Fastify | Express | NestJS Express | NestJS Fastify | Raw Bun fetch | Raw Bun routes | Raw node:http |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 11,967 (3ms) | 12,943 (3ms) | 11,457 (3ms) | 6,797 (5ms) | 5,646 (15ms) | 5,171 (8ms) | 5,362 (8ms) | 14,089 (3ms) | 12,191 (3ms) | 7,677 (4ms) |
| 10 | 12,900 (16ms) | 13,449 (16ms) | 13,209 (16ms) | 6,842 (191ms) | 6,007 (210ms) | 5,331 (228ms) | 5,737 (216ms) | 14,025 (17ms) | 12,935 (15ms) | 7,755 (188ms) |

**Điểm đáng chú ý của sweep:** Orbit **hạng 1/10** trong quét connections của hello-world (45,093 ở 10 connections, 43,205 ở 50 — trên Elysia 42,939/40,357 và raw Bun fetch 42,736/40,560), còn large-body hạng 4 ở 10 connections (12,548) và hạng 2 ở 50 (13,215, sau raw Bun routes 13,503). Pipelining 10 nâng hello-world của Orbit ~1,77× (41,840 → 74,165 req/s, p99.9 1ms → 7ms) — cùng dạng với Elysia/Hono/raw Bun (~1,8–2,0×), trong khi framework Node tăng ~1,5–1,7× (Express 25,416, NestJS Express 23,096). Với large-body, pipelining 10 nâng Orbit 11,967 → 12,900 (+8%) và làm latency đuôi của Node tệ đi rõ rệt (Fastify/Express/NestJS p99.9 188–228ms) trong khi Orbit giữ 16ms. Với hello-world, 50 connections không nâng throughput của bất kỳ target nào (Orbit 45,093 → 43,205, p99.9 1 → 9ms); với large-body nó chỉ giúp Orbit nhẹ (12,548 → 13,215) nhưng đẩy p99.9 từ 8 → 22ms.

#### Recheck streaming (`-final-stream-recheck`, chỉ streaming, 6s × best-of-3)

Run 11 scenario cho thấy streaming là scenario nhiễu nhất của Orbit (spread 1,51×, p99.9 9ms), nên được đo lại riêng trên host yên hơn (load 5.06 → 6.50): **Orbit 9,339 req/s**, hạng 5/10, p99.9 6ms, spread **1,035×** — đối thủ tốt nhất Raw node:http 10,352 (0,90×), rồi Express 10,351, Elysia 10,188, raw Bun routes 9,403, Hono 9,171, raw Bun fetch 9,004, Fastify 8,658, NestJS Express 8,315, NestJS Fastify 8,075. Vậy streaming nằm ở ~0,90–1,16× mặt bằng tùy run: latency đuôi của Orbit ổn định (p99.9 6–9ms, spread ~1,03–1,5×), còn framework Node ghi bằng `res.write` ×8 chỉ ngang mức chứ không vượt rõ.

#### Recheck tương đương bản phát hành — chỉ Orbit trên `orbit-core 0.4.1` (`-final-orbit-041`, 6s × best-of-2, warmup 1s)

Suite canonical chạy trên package publish **0.4.0** trước khi bản vá re-export 0.4.1 lên npm (0.4.1 trả lại runtime re-export `RequestMethod`/`isAppEnhancerToken`; không đổi hot path hay hành vi). Thay vì chạy lại cả 10 target, Orbit được đo riêng trên 0.4.1 ở 9 scenario (load 5.43 → 5.77, yên hơn canonical 5.94 → 7.80): hello-world **39,740** (+3,3%), json 42,731 (+11,9%), path-params 44,773 (+22,7%), query-params 43,765 (+23,8%), body-parsing 24,560 (−17,6%), db-list 15,601 (−16,6%), large-json 3,683 (−6,0%), large-body 10,161 (−0,4%), streaming 7,782 (−12,0%), p99.9 1–19ms (outlier ở large-json), cold start 107ms / RSS idle 21,2MB. Chênh lệch phản ánh load host và protocol 2 lượt ngắn hơn (spread 1,01–1,49×), không phải thay đổi code — tỷ lệ trong-run của canonical vẫn là số nên trích dẫn; recheck xác nhận 0.4.1 chạy cùng hot path.

### Lịch sử tối ưu (A/B trên workspace, không phải canonical)

Trước run canonical, bản workspace được đo với nhiều run cùng harness (10 target × 11 scenario, autocannon 9.0.0 ở các run sau khi bump, 10 connection, 2s × best-of-2, 110/110 conformance, 0 errors/timeouts/non-2xx) để kiểm tra công việc tối ưu core/common không gây hồi quy:

| Run (UTC 2026-12-23) | File | Dist Orbit | Dependency framework |
|---|---|---|---|
| `preopt-11b` | `benchmark-2026-12-23T06-58-48-496Z-preopt-11b` | trước tối ưu | cũ (elysia 1.4.30, hono 4.13.8, fastify 5.12.5, express 5.2.1, Nest 12.0.4, autocannon 7.15.0) |
| `preopt-11c` | `benchmark-2026-12-23T07-13-35-907Z-preopt-11c` | trước tối ưu (baseline chính) | mới (elysia 1.4.34, hono 4.13.28, fastify 5.12.10, express 5.3.0, Nest 12.7.6, autocannon 9.0.0) |
| `phase1-11` | `benchmark-2026-12-23T07-25-42-172Z-phase1-11` | Phase-1 (tính năng + fast path nhỏ) | mới |
| `phase1-11b` | `benchmark-2026-12-23T07-58-19-527Z-phase1-11b` | Phase-1 (cùng dist) | mới |
| `phase2-11` | `benchmark-2026-12-23T08-10-15-896Z-phase2-11` | hot path Phase-2 (`4f7fab74`, trước bản vá review) | mới |

Hai snapshot workspace nữa được đo tiếp: `phase1-11b` (`benchmark-2026-12-23T07-58-19-527Z-phase1-11b`, dist Phase-1, load 2,5–4,4 trong lúc chạy Orbit) và `phase2-11` (`benchmark-2026-12-23T08-10-15-896Z-phase2-11`, hot path Phase-2, load 6,9–11,3 trong lúc chạy Orbit), cùng recheck yên tĩnh chỉ chạy Orbit (`phase2-orbit-quiet`). Tỷ lệ trong-run end-to-end của chúng **không dùng được** làm tín hiệu hồi quy phase-1 → phase-2: Orbit chạy đầu tiên ở mỗi scenario và hứng đợt tăng load trong khi đối thủ chạy lúc load hạ (load còn việc của agent khác), còn recheck Orbit-only không có đối thủ trong-run để chuẩn hoá — nhiễu chiếm ưu thế.

So sánh trong-run (`scripts/compare.mjs`, preopt-11c → phase1-11): geometric mean tỷ lệ Orbit/đối thủ tốt nhất cải thiện **+17,4%**, tăng mạnh ở body-parsing (+45,8%), db-list (+48,5%), streaming (+41,3%), path-params (+35,4%) và hello-world (+26,6%), gần như đi ngang ở json-serialization (−3,6%), db-sqlite (−2,2%) và large-json (+9,8%), giảm ở db-insert (−19,3%). Host load khác nhau giữa các run (11c trung bình ~10,2, phase1 ~8,2, có lúc vọt 18–30) và tỷ lệ theo từng đối thủ biến động trái chiều, nên hãy đọc đây là **không có hồi quy đo được, xu hướng cho thấy cải thiện** — không phải hệ số tăng tốc chính xác. Req/s thô và đầy đủ tỷ lệ nằm ở `benchmarks/results/ab-notes.md`; số liệu công khai canonical là run package đã publish ở trên.

Vì các run end-to-end bị nhiễu chi phối, công việc hot path Phase-2 còn được đo **in-process** (cùng tiến trình, xen kẽ chuỗi cũ/mới, 5 vòng, chi phí dispatch mỗi request tính bằng µs) — nhiễu host triệt tiêu:

| Scenario | Phase-1 (µs/req) | Phase-2 (µs/req) | Δ |
|---|---:|---:|---:|
| hello-world | 7,50 | 4,52 | −39,7% |
| path-params | 9,42 | 5,39 | −42,8% |
| query-params | 16,11 | 7,78 | −51,7% |
| body-parsing | 9,73 | 7,09 | −27,2% |
| db-insert | 13,35 | 10,97 | −17,8% |
| db-list | 28,88 | 30,32 | nhiễu |

A/B theo thành phần: bỏ ALS −66,8%, đọc controller singleton có cache −52%, lazy `OrbitResponse` −71,9%, cache HTTP metadata −88,8%, query parser −57,7%, shared JSON headers −34,1%, telemetry gate −63,8%. Telemetry gate tốn 0,054 µs/req khi không có listener. Ghi chú đầy đủ ở `benchmarks/results/ab-notes.md`; số in-process ủng hộ tuyên bố cải thiện Phase-2, còn run canonical ở trên là so sánh end-to-end sạch.

### Run lịch sử — 2026-12-18

::: warning Run 2026-12-18 đo trên host đang tải — hãy so tỷ lệ trong cùng run
Run này được đo khi máy macOS dùng chung đang bận (load average ~10–14; Chrome, VS Code và các session khác chạy song song). So với run 2026-12-17 08:37Z cùng flags, nhiều target giảm 20–41% (Raw Bun fetch/routes −33%, Elysia tới −22%, NestJS Fastify tới −41%, Orbit −15% hello-world / −35% db-insert) trong khi Fastify/Express/NestJS Express lại tăng 4–59% ở một số scenario. Chênh lệch đó là nhiễu host, **không phải Orbit chậm đi**. Hãy so **tỷ lệ trong cùng run**; chạy lại full suite trên máy yên tĩnh trước khi công bố số tuyệt đối cross-run. Một lượt recheck chỉ Orbit ngay sau đó (`benchmark-2026-12-18T17-37-33-934Z-orbit-recheck`) cho 27,363 hello-world / 23,701 json / 29,795 path-params / 23,997 query-params / 21,141 body-parsing / 24,979 db-sqlite / 14,485 db-list / 18,503 db-insert req/s — cao hơn run full ở 8/8 scenario, xác nhận nhiễu host.
:::

**Môi trường:** macOS (Darwin 25.6.0, x86_64), Intel Core i5-1038NG7 @ 2.00GHz (4 nhân vật lý / 8 luồng), 16 GB RAM; Bun 1.4.5, Node.js 26.9.0. **Tool:** autocannon 7.15.0, 10 connections, 6s/lượt, best-of-2 sau 1s warmup (`--connections=10 --duration=6 --runs=2 --warmup=1 --label=final`), cổng ephemeral, 80/80 kiểm tra conformance đạt, 0 lỗi/timeout, đo ngày 2026-12-18 (00:15–00:35 +07). **Orbit:** `@galaxy-stack/orbit-core@0.3.2` + `@galaxy-stack/orbit-common@0.2.1` **cài từ npm** trong suite canonical `orbit-cli/benchmarks`. File JSON kết quả: `benchmarks/results/benchmark-2026-12-18T17-34-59-978Z-final.json` (và bản `.md`; bản sao giống hệt trong orbit-cli và packages). Recheck: `benchmark-2026-12-18T17-37-33-934Z-orbit-recheck.json`. Run 2026-12-17 08:37Z (`orbit-core@0.3.0` + `orbit-common@0.2.0`, máy yên tĩnh hơn) và run workspace build 2026-12-17 02:43Z được giữ làm lịch sử trong `benchmarks/results/`.

> **Công bằng:** mọi framework chạy với security header mặc định tắt (helmet/secure headers là plugin tùy chọn ở nơi khác) — Orbit chạy `security: false` để so sánh tương đương. Orbit core bật secure headers mặc định cho người dùng thật. Mọi server dùng chung schema SQLite, seed data (users 1–100), prepared statement cấp module và payload; dùng binding SQLite gốc của runtime (`bun:sqlite` / `node:sqlite`). Giá trị là best-of-N sau warmup; timestamp bị loại khỏi conformance.

> **Sửa methodology (giữ từ run 2026-12-17):** `db-sqlite` gọi `/db/users/42` — row có thật trong seed. `/db/users/123` trước đây không tồn tại và mỗi framework trả kết quả rỗng khác nhau, nên số cũ không đo cùng công việc. `/json` tạo payload mới (kể cả timestamp) mỗi request cho mọi framework.

### Requests/sec — run 2026-12-18 (càng cao càng tốt, in đậm = nhanh nhất mỗi scenario)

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

Orbit xếp **5–7/10** trong run này (hạng 6 ở hello-world, json, path-params, query-params, body-parsing, db-insert; hạng 7 ở db-sqlite; hạng 5 ở db-list). Orbit so với target tốt nhất mỗi scenario: hello-world 69%, json-serialization 60%, path-params 67%, query-params 61%, body-parsing 55%, db-sqlite 49%, db-list 46%, db-insert 49%.

### Cold start và bộ nhớ — run 2026-12-18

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

Cold start đo từ lúc spawn process đến `GET /health` thành công đầu tiên; RSS đo bằng `ps` cho process server lúc idle (sau ready) và loaded (sau khi đo xong). Orbit khởi động trong **108ms**, nhanh hơn NestJS Express ~10× và NestJS Fastify ~15×, với RSS loaded thấp nhất trong nhóm (51.7MB).

## Nơi Orbit nhanh (run 2026-12-18)

### So với nhóm full framework (cùng mức tính năng: DI + decorators + pipeline)

- **NestJS Express**: Orbit thắng **8/8** scenario, nhanh **2.27–2.91×** (vd. hello-world 23,541 vs 10,267; body-parsing 18,127 vs 6,223; db-list 10,071 vs 3,681).
- **NestJS Fastify**: Orbit thắng **8/8**, nhanh **1.13–1.84×** (sát nhất: json-serialization 21,258 vs 18,854 = 1.13×; rộng nhất db-list 10,071 vs 5,485 = 1.84×).
- Cold start nhanh hơn **~10×** so với NestJS Express (108ms vs 1,122ms) và **~15×** so với NestJS Fastify (1,630ms); RSS idle **thấp hơn ~4.1–4.7×** (21.4MB vs 88.3MB / 100.8MB) và RSS loaded 51.7MB vs 118.9–158.1MB. p99 latency của Orbit là 1–3ms so với 2–7ms (NestJS Express) và 1–5ms (NestJS Fastify).

### So với framework Node

- **Express**: Orbit thắng **8/8**, nhanh **1.58–2.36×** (vd. body-parsing 18,127 vs 7,671; db-list 10,071 vs 5,287).
- **Fastify**: Orbit thắng **7/8**, nhanh **1.01–1.46×** ở các scenario thắng (sát nhất: hello-world 23,541 vs 22,800 = 1.03×; rộng nhất db-list 10,071 vs 6,892 = 1.46×); thua db-sqlite (16,793 vs 18,771 = 0.89×) — coi như hòa trong nhiễu host. Orbit khởi động nhanh hơn ~4.8× (108ms vs 516ms) và dùng RSS idle ít hơn ~3.1× (21.4MB vs 67.3MB).
- **Raw node:http**: Orbit thắng **1/8** (db-list 10,071 vs 7,275 = 1.38×) và thua 7 scenario còn lại (0.74–0.96×; db-sqlite 0.74×, query-params 0.81×, hello-world 0.86×, path-params 0.92×, json 0.94×, body-parsing 0.96×, db-insert 0.96×). Để tham chiếu, trong run này raw node:http thắng Express 8/8, Fastify 8/8, NestJS Express 8/8 và NestJS Fastify 8/8.

### So với baseline raw Bun và micro-framework

- **Raw Bun.serve** (fetch/routes): trần của runtime. Orbit đạt **46–69%** baseline raw Bun tốt nhất mỗi scenario — raw Bun routes nhanh hơn 1.45–2.19× và raw Bun fetch nhanh hơn 1.22–2.00× (sát nhất: hello-world 23,541 vs 28,604 fetch = 0.82×). Khoảng cách đó là chi phí routing/param/DI/pipeline.
- **Elysia / Hono** (không DI, không decorator, không pipeline): Elysia dẫn **8/8** scenario với 1.00–1.83× (sát nhất hello-world 23,541 vs 23,619 = 1.00×; rộng nhất db-sqlite 16,793 vs 30,695 = 0.55×). Hono dẫn **8/8** với 1.06–1.40× (sát nhất query-params 21,371 vs 22,669 = 0.94×). Với một framework có DI + pipeline đầy đủ, Orbit nằm cùng dải throughput với micro-framework trong khi cold start và bộ nhớ gần với baseline raw Bun.

### Đọc kết quả thế nào cho công bằng?

- **Nhóm full-featured** (DI + decorators + pipeline): Orbit, NestJS Express, NestJS Fastify — so sánh quan trọng nhất vì cùng mặt bằng tính năng.
- **Baseline raw**: không DI, decorator hay pipeline; khoảng cách tới Orbit là chi phí framework trên Bun (và khoảng cách từ raw node:http tới Express/Fastify là chi phí framework trên Node).
- **Micro-frameworks**: điểm tham chiếu throughput thuần.
- **Cold start & RSS** quan trọng cho serverless/edge và mật độ container; NestJS khởi động chậm hơn hàng chục lần và tốn bộ nhớ gấp nhiều lần.
- **Tải máy ảnh hưởng lớn.** Run này đo trên host macOS dùng chung đang bận (load average ~10–14; xem cảnh báo phía trên). So với run 2026-12-17 08:37Z yên tĩnh hơn, phần lớn target giảm 20–41% trong khi một số target Node lại tăng, nên chênh lệch tuyệt đối cross-run bị chi phối bởi nhiễu; recheck chỉ Orbit (27,363 hello-world, 24,979 db-sqlite, 18,503 db-insert req/s) cao hơn run full ở 8/8 scenario và cao hơn run 08:37Z ở 5/8 (thấp hơn nhẹ ở 3/8: hello-world −1.6%, body-parsing −1.8%, db-insert −15.1%). Ưu tiên tỷ lệ trong cùng run; chạy lại trên máy yên tĩnh (best-of-3 × 10s) nếu cần số tuyệt đối để công bố.
- **Độ biến thiên trong run.** Median spread max/min giữa 2 lượt đo là 1.06×; 4/80 cặp target×scenario vượt 1.25× (lớn nhất: NestJS Express db-sqlite 4,370 vs 7,387 = 1.69×; Orbit body-parsing 13,232 vs 18,127 = 1.37×; Orbit db-insert 11,229 vs 14,133 = 1.26×; NestJS Fastify json 14,991 vs 18,854 = 1.26×). Median spread của riêng Orbit là 1.06×. Số là best-of-2 × 6s trên một máy — không phải benchmark thống kê. Coi các giá trị gần nhau là hòa và chỉ so trong cùng một file JSON.
- **Cấu hình đo ảnh hưởng lớn.** Run 2026-09-23 (best-of-3 × 10s, Bun 1.3.14) cho req/s hello-world cao hơn ở mọi framework. Run 2026-12-17 02:43Z trên workspace build (orbit-core 0.2.4 + thay đổi chưa release) cho Orbit 23,976 hello-world / 21,086 json / 16,753 db-sqlite. Run canonical 2026-12-23 đo bản publish `orbit-core` 0.4.0 + `orbit-common` 0.3.0 trên cùng bộ harness 10 target; 0.4.1 là patch chỉ khôi phục re-export của 0.4.0 (không đổi hot path), và recheck ngắn chỉ chạy Orbit xác nhận tương đương — hãy dùng thứ hạng tương đối trong cùng run thay vì số tuyệt đối giữa các run.

Kết quả phụ thuộc vào máy — hãy luôn chạy lại bộ benchmark trên máy của bạn trước khi kết luận cho workload cụ thể.

Xem thêm: [Kiến trúc & Trạng thái](/vi/guide/architecture), [Bắt đầu nhanh](/vi/guide/quick-start), và bản tiếng Anh tại [/guide/benchmark](/guide/benchmark).
