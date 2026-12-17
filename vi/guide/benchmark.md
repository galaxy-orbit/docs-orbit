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

Kết quả được lưu vào `results/` dạng JSON + Markdown (`benchmark-<timestamp>.json/.md`) gồm metadata máy, methodology, conformance, requests/sec, latency, throughput, cold start và RSS idle/loaded.

## Các target (10)

| Target | Runtime | Nhóm | Stack |
|---|---|---|---|
| **Orbit** | Bun 1.4.5 | Full framework | orbit-core 0.2.4 + orbit-common 0.1.15 |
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

**Môi trường:** macOS (Darwin 25.6.0, x86_64), Intel Core i5-1038NG7 @ 2.00GHz (4 cores / 8 threads), 16 GB RAM; Bun 1.4.5, Node.js 26.9.0. **Tool:** autocannon 7.15.0, 10 connections, 6s/lượt, best-of-2 sau 1s warmup (`--connections=10 --duration=6 --runs=2 --warmup=1 --label=final`), cổng ephemeral, 80/80 kiểm tra conformance đạt, đo ngày 2026-12-17. **Orbit:** orbit-core 0.2.4 + orbit-common 0.1.15 — build từ workspace `packages/` (0.2.4 cộng các thay đổi core/common chưa release; không phải tarball npm 0.2.4). File JSON kết quả: `benchmarks/results/benchmark-2026-12-17T02-43-22-631Z-final.json` (bản sao giống hệt trong repo orbit-cli và packages).

> **Công bằng:** mọi framework chạy với security headers mặc định đều tắt (helmet/secure headers là plugin opt-in ở các framework khác) — Orbit chạy `security: false` để so sánh cùng điều kiện. Core Orbit vẫn bật secure headers mặc định cho người dùng thật. Tất cả server dùng chung schema SQLite, seed 100 row, prepared statement module-level và payload giống nhau, dùng SQLite native của từng runtime (`bun:sqlite` / `node:sqlite`). Giá trị là best-of-N sau warmup; timestamp được bỏ qua khi kiểm conformance.

> **Sửa methodology:** `db-sqlite` giờ gọi `/db/users/42` — row có thật trong seed. Trước đây `/db/users/123` không tồn tại và mỗi framework trả một kiểu kết quả rỗng khác nhau (Orbit 204, Elysia/Express 200 null…), nên số `db-sqlite` cũ không đo cùng một công việc.

### Requests/sec — càng cao càng tốt (đậm = cao nhất mỗi scenario)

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

Orbit so với target dẫn đầu mỗi scenario: hello-world **100%**, json-serialization 93%, path-params 70%, query-params 49%, body-parsing 71%, db-sqlite 73%, db-list 69%, db-insert 68%.

Target thắng từng scenario: hello-world **Orbit** (23,976); json-serialization **Raw Bun.serve fetch** (22,683); path-params **Elysia** (25,339); query-params **Elysia** (30,397); body-parsing **Raw Bun.serve routes** (21,539); db-sqlite **Elysia** (22,810); db-list **Raw Bun.serve routes** (13,980); db-insert **Raw Bun.serve fetch** (17,411).

### Cold start và bộ nhớ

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

Cold start đo từ lúc spawn tiến trình tới lần `GET /health` đầu tiên thành công; RSS đo bằng `ps` cho tiến trình server — idle (sau khi sẵn sàng) và loaded (sau khi đo xong).

## Orbit nhanh ở đâu

### So với các full framework (cùng mặt bằng: DI + decorators + pipeline)

- **NestJS Express**: Orbit thắng **8/8** scenario, nhanh hơn **2.12–4.16×** (ví dụ hello-world 23,976 vs 5,770; body-parsing 15,286 vs 5,345; db-list 9,592 vs 3,366).
- **NestJS Fastify**: Orbit thắng **7/8**, nhanh hơn **1.13–2.07×** ở các scenario thắng; chỉ query-params chậm hơn 3% (14,975 vs 15,477 = 0.97×).
- Cold start nhanh hơn **~17×** so với NestJS Express (121ms vs 2,054ms) và **~14×** so với NestJS Fastify (1,730ms); RSS idle thấp hơn **~4–5×** (20.4MB vs 87.6MB / 99.2MB).

### So với các framework Node

- **Express**: Orbit thắng **8/8**, nhanh hơn **2.17–3.77×** (ví dụ query-params 14,975 vs 6,915; db-list 9,592 vs 2,685).
- **Fastify**: Orbit thắng **7/8**, nhanh hơn **1.08–2.20×** ở các scenario thắng; chỉ query-params chậm hơn 12% (14,975 vs 17,048 = 0.88×). Orbit khởi động nhanh hơn ~5× (121ms vs 621ms) và dùng RSS idle ít hơn ~3× (20.4MB vs 66.7MB).
- **Raw node:http**: Orbit thắng **7/8**, **0.91–2.24×** (chỉ db-insert chậm hơn: 11,831 vs 12,995 = 0.91×) — một full framework trên Bun vượt server HTTP Node thuần ở 7/8 scenario. Để tham chiếu: raw node:http thắng Express và NestJS Express 8/8, nhưng thua Fastify và NestJS Fastify 7/8 (chỉ thắng db-insert).

### So với baseline Bun thuần và micro-framework

- **Raw Bun.serve** (fetch/routes): Orbit nằm trong khoảng **0.68–1.08×** so với trần runtime — hello-world thực tế nhanh nhất toàn bảng (23,976 vs 22,640 / 22,267; trong ngưỡng nhiễu); các scenario còn lại raw Bun nhanh hơn ~1.08–1.47× (json cách 7%, db-sqlite 25%, path 26%, query 29%, body 29%, db-list 31%, db-insert 32%).
- **Elysia / Hono** (không DI, không decorators, không pipeline): Orbit thắng hello-world (+11% so với cả hai) và giữ trong khoảng 0.68–1.11× so với Hono, 0.49–1.11× so với Elysia; Elysia dẫn 7/8 scenario (mọi scenario trừ hello-world, tới 2.0× ở query-params). Với một framework có DI + pipeline đầy đủ, Orbit nằm cùng dải throughput với micro-framework trong khi cold start và bộ nhớ gần với baseline Bun thuần.

### Đọc kết quả cho công bằng

- **Nhóm full-featured** (DI + decorators + pipeline): Orbit, NestJS Express, NestJS Fastify — so sánh cùng mặt bằng.
- **Baseline raw**: không DI, decorators hay pipeline; khoảng cách tới Orbit là chi phí framework trên Bun (và khoảng cách từ raw node:http tới Express/Fastify là chi phí framework trên Node).
- **Micro-framework**: điểm tham chiếu throughput thuần.
- **Cold start & RSS** quan trọng cho serverless/edge và mật độ container; NestJS khởi động chậm hơn hàng chục lần và tốn bộ nhớ gấp nhiều lần.
- **Số đo có nhiễu.** Run này chạy trên máy macOS share/virtualize. Trong run cuối, hai lượt Orbit hello-world là 21.6k và 24.0k; Elysia query-params là 30.4k một lượt và 15.2k lượt kia. Qua các run lịch sử 2026-09-22/23, Orbit hello-world dao động 18.7k–32.6k. Trong run cuối, độ lệch max/min trung vị giữa hai lượt đo là 1.05×; 5/80 cặp target×scenario vượt 1.25× (Elysia query-params 2.00×, NestJS Express hello-world 1.74×, Raw Bun routes db-list 1.68×, Elysia body-parsing 1.26×, NestJS Express db-list 1.25×), còn độ lệch lớn nhất của chính Orbit là 1.11×. Số liệu là best-of-2 × 6s trên một máy — không phải benchmark thống kê. Hãy coi các giá trị sát nhau là hòa và chỉ so trong cùng file JSON kết quả.
- **Cấu hình đo ảnh hưởng lớn.** Run cũ hơn (2026-09-23, best-of-3 × 10s, Bun 1.3.14) cho req/s hello-world cao hơn ở mọi framework (1.18–1.86×); trên cả 8 scenario có 3 ô Elysia/Hono thực ra thấp hơn ở run cũ (Elysia db-insert 12,815 vs 16,455 = 0.78×; Hono body-parsing 19,672 vs 19,863 = 0.99×; Hono db-list 11,533 vs 12,089 = 0.95×). Cửa sổ đo và tải máy khác nhau, nên đừng so số tuyệt đối giữa các run. Thứ tự vẫn nhất quán: ở run cũ Orbit vẫn thắng NestJS Express, NestJS Fastify, Fastify và Express 8/8, Hono 5/8 và Elysia 2/8.

Kết quả phụ thuộc vào máy — hãy luôn chạy lại bộ benchmark trên máy của bạn trước khi kết luận cho workload cụ thể.

Xem thêm: [Kiến trúc & Trạng thái](/vi/guide/architecture), [Bắt đầu nhanh](/vi/guide/quick-start), và bản tiếng Anh tại [/guide/benchmark](/guide/benchmark).
