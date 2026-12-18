# Benchmark hiệu năng

Orbit được đo hiệu năng thực tế so với các framework JS phổ biến và các baseline runtime thuần: **Elysia, Hono, Fastify, Express, NestJS (Express/Fastify)** cùng **Raw Bun.serve (fetch), Raw Bun.serve (routes) và Raw node:http**. Bộ benchmark đầy đủ nằm trong repo [orbit-cli](https://github.com/galaxy-orbit/orbit-cli) tại thư mục `benchmarks/` (được đồng bộ sang `benchmarks/` trong repo packages) — hãy clone về và chạy lại trên máy của bạn.

## Yêu cầu

- **Bun ≥ 1.2** (khuyến nghị 1.4.x) — chạy Orbit, Elysia, Hono và các baseline Bun thuần
- **Node.js ≥ 22.5** (khuyến nghị 26.x) — chạy Express, Fastify, NestJS và Raw node:http (cần module `node:sqlite` tích hợp sẵn)
- `autocannon` (7.15.0) được cài cục bộ qua `bun install`; runner tìm `node_modules/.bin/autocannon` và fallback sang `autocannon` trên `PATH`

## Cài đặt và chạy

```bash
git clone https://github.com/galaxy-orbit/orbit-cli.git
cd orbit-cli/benchmarks
bun install

# Full suite: 10 target x 8 scenario, warmup + best-of-N
bun run src/runner.ts

# Lệnh dùng cho kết quả bên dưới (6s/lượt, best-of-2, warmup 1s)
bun run src/runner.ts --connections=10 --duration=6 --runs=2 --warmup=1 --label=final

# Chạy nhanh hơn
bun run src/runner.ts --duration=5

# Một hoặc vài scenario / target cụ thể
bun run src/runner.ts --scenario=db-sqlite
bun run src/runner.ts --scenario=hello-world,db-list --targets='Orbit,NestJS Express'

# Chỉ kiểm tra conformance (80/80 request mẫu)
bun run src/runner.ts --conformance-only
```

Kết quả được lưu vào `results/` dạng JSON + Markdown (`benchmark-<timestamp>.json/.md`) gồm metadata máy, methodology, conformance, requests/sec, latency, throughput, cold start và RSS idle/loaded. Xem `benchmarks/results/README.md` cho chỉ mục các run và `benchmarks/README.md` cho methodology đầy đủ.

## Các target (10)

| Target | Runtime | Nhóm | Stack |
|---|---|---|---|
| **Orbit** | Bun 1.4.5 | Full framework | orbit-core 0.3.2 + orbit-common 0.2.1 (package npm đã publish) |
| Elysia | Bun 1.4.5 | Micro framework | elysia 1.4.30 |
| Hono | Bun 1.4.5 | Micro framework | hono 4.13.8 |
| Fastify | Node 26.9.0 | Framework | fastify 5.12.5 |
| Express | Node 26.9.0 | Micro framework | express 5.2.1 |
| NestJS + Express | Node 26.9.0 | Full framework | @nestjs/* 12.0.4 + express 5.2.1 |
| NestJS + Fastify | Node 26.9.0 | Full framework | @nestjs/* 12.0.4 + fastify 5.12.5 |
| Raw Bun.serve (fetch) | Bun 1.4.5 | Baseline | một fetch handler, tự route |
| Raw Bun.serve (routes) | Bun 1.4.5 | Baseline | bảng `routes` gốc của `Bun.serve` |
| Raw node:http | Node 26.9.0 | Baseline | `node:http` + `node:sqlite` |

Baseline raw cho biết trần throughput của từng runtime khi không có framework nào — khoảng cách giữa Orbit và raw Bun chính là chi phí của DI + decorators + pipeline.

## Các scenario (8)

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

## Kết quả

::: warning Run 2026-12-18 đo trên host đang tải — hãy so tỷ lệ trong cùng run
Run này được đo khi máy macOS dùng chung đang bận (load average ~10–14; Chrome, VS Code và các session khác chạy song song). So với run 2026-12-17 08:37Z cùng flags, nhiều target giảm 20–41% (Raw Bun fetch/routes −33%, Elysia tới −22%, NestJS Fastify tới −41%, Orbit −15% hello-world / −35% db-insert) trong khi Fastify/Express/NestJS Express lại tăng 4–59% ở một số scenario. Chênh lệch đó là nhiễu host, **không phải Orbit chậm đi**. Hãy so **tỷ lệ trong cùng run** (các bảng bên dưới); chạy lại full suite trên máy yên tĩnh trước khi công bố số tuyệt đối cross-run. Một lượt recheck chỉ Orbit ngay sau đó (`benchmark-2026-12-18T17-37-33-934Z-orbit-recheck`) cho 27,363 hello-world / 23,701 json / 29,795 path-params / 23,997 query-params / 21,141 body-parsing / 24,979 db-sqlite / 14,485 db-list / 18,503 db-insert req/s — cao hơn run full ở 8/8 scenario, xác nhận nhiễu host.
:::

**Môi trường:** macOS (Darwin 25.6.0, x86_64), Intel Core i5-1038NG7 @ 2.00GHz (4 nhân vật lý / 8 luồng), 16 GB RAM; Bun 1.4.5, Node.js 26.9.0. **Tool:** autocannon 7.15.0, 10 connections, 6s/lượt, best-of-2 sau 1s warmup (`--connections=10 --duration=6 --runs=2 --warmup=1 --label=final`), cổng ephemeral, 80/80 kiểm tra conformance đạt, 0 lỗi/timeout, đo ngày 2026-12-18 (00:15–00:35 +07). **Orbit:** `@galaxy-stack/orbit-core@0.3.2` + `@galaxy-stack/orbit-common@0.2.1` **cài từ npm** trong suite canonical `orbit-cli/benchmarks` (pin `^0.3.2` / `^0.2.1`; đã xác nhận đúng 0.3.2 / 0.2.1 trong `node_modules`). File JSON kết quả: `benchmarks/results/benchmark-2026-12-18T17-34-59-978Z-final.json` (và bản `.md`; bản sao giống hệt trong orbit-cli và packages). Recheck: `benchmark-2026-12-18T17-37-33-934Z-orbit-recheck.json`. Run 2026-12-17 08:37Z (`orbit-core@0.3.0` + `orbit-common@0.2.0`, máy yên tĩnh hơn) và run workspace build 2026-12-17 02:43Z được giữ làm lịch sử trong `benchmarks/results/`.

> **Công bằng:** mọi framework chạy với security header mặc định tắt (helmet/secure headers là plugin tùy chọn ở nơi khác) — Orbit chạy `security: false` để so sánh tương đương. Orbit core bật secure headers mặc định cho người dùng thật. Mọi server dùng chung schema SQLite, seed data (users 1–100), prepared statement cấp module và payload; dùng binding SQLite gốc của runtime (`bun:sqlite` / `node:sqlite`). Giá trị là best-of-N sau warmup; timestamp bị loại khỏi conformance.

> **Sửa methodology (giữ từ run 2026-12-17):** `db-sqlite` gọi `/db/users/42` — row có thật trong seed. `/db/users/123` trước đây không tồn tại và mỗi framework trả kết quả rỗng khác nhau, nên số cũ không đo cùng công việc. `/json` tạo payload mới (kể cả timestamp) mỗi request cho mọi framework.

### Requests/sec — càng cao càng tốt (in đậm = nhanh nhất mỗi scenario)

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

Thắng scenario: hello-world **Raw Bun.serve routes** (34,133); json-serialization **Raw Bun.serve routes** (35,273); path-params **Raw Bun.serve routes** (36,233); query-params **Raw Bun.serve fetch** (35,276); body-parsing **Raw Bun.serve fetch** (32,924); db-sqlite **Raw Bun.serve routes** (34,620); db-list **Raw Bun.serve routes** (22,075); db-insert **Raw Bun.serve routes** (28,887).

### Cold start và bộ nhớ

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

## Nơi Orbit nhanh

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
- **Cấu hình đo ảnh hưởng lớn.** Run 2026-09-23 (best-of-3 × 10s, Bun 1.3.14) cho req/s hello-world cao hơn ở mọi framework. Run 2026-12-17 02:43Z trên workspace build (orbit-core 0.2.4 + thay đổi chưa release) cho Orbit 23,976 hello-world / 21,086 json / 16,753 db-sqlite. Dòng published 0.3.2 / 0.2.1 hiện tại được đo trên cùng bộ harness 10 target như run 08:37Z; hãy dùng thứ hạng tương đối trong cùng run thay vì số tuyệt đối giữa các run.

Kết quả phụ thuộc vào máy — hãy luôn chạy lại bộ benchmark trên máy của bạn trước khi kết luận cho workload cụ thể.

Xem thêm: [Kiến trúc & Trạng thái](/vi/guide/architecture), [Bắt đầu nhanh](/vi/guide/quick-start), và bản tiếng Anh tại [/guide/benchmark](/guide/benchmark).
