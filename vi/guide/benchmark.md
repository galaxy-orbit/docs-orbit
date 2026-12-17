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
| **Orbit** | Bun 1.4.5 | Full framework | orbit-core 0.3.0 + orbit-common 0.2.0 (package npm đã publish) |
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

**Môi trường:** macOS (Darwin 25.6.0, x86_64), Intel Core i5-1038NG7 @ 2.00GHz (4 cores / 8 threads), 16 GB RAM; Bun 1.4.5, Node.js 26.9.0. **Tool:** autocannon 7.15.0, 10 connections, 6s/lượt, best-of-2 sau 1s warmup (`--connections=10 --duration=6 --runs=2 --warmup=1 --label=final`), cổng ephemeral, 80/80 kiểm tra conformance đạt, 0 lỗi/timeout, đo ngày 2026-12-17. **Orbit:** `@galaxy-stack/orbit-core@0.3.0` + `@galaxy-stack/orbit-common@0.2.0` **cài từ npm** trong suite canonical `orbit-cli/benchmarks` (pin `^0.3.0` / `^0.2.0`; đã xác nhận đúng 0.3.0 / 0.2.0 trong `node_modules`). File JSON kết quả: `benchmarks/results/benchmark-2026-12-17T08-37-32-516Z-final.json` (bản sao giống hệt trong repo orbit-cli và packages). Các file `benchmark-2026-12-17T02-43-22-631Z-final` là run workspace build trước đó (0.2.4 + thay đổi chưa release), giữ lại làm lịch sử.

> **Công bằng:** mọi framework chạy với security headers mặc định đều tắt (helmet/secure headers là plugin opt-in ở các framework khác) — Orbit chạy `security: false` để so sánh cùng điều kiện. Core Orbit vẫn bật secure headers mặc định cho người dùng thật. Tất cả server dùng chung schema SQLite, seed 100 row, prepared statement module-level và payload giống nhau, dùng SQLite native của từng runtime (`bun:sqlite` / `node:sqlite`). Giá trị là best-of-N sau warmup; timestamp được bỏ qua khi kiểm conformance.

> **Sửa methodology:** `db-sqlite` gọi `/db/users/42` — row có thật trong seed. Trước đây `/db/users/123` không tồn tại và mỗi framework trả một kiểu kết quả rỗng khác nhau (Orbit 204, Elysia/Express 200 null…), nên số `db-sqlite` cũ không đo cùng một công việc.

### Requests/sec — càng cao càng tốt (đậm = cao nhất mỗi scenario)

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

Orbit so với target dẫn đầu mỗi scenario (đều là baseline raw Bun): hello-world 65%, json-serialization 56%, path-params 49%, query-params 47%, body-parsing 48%, db-sqlite 44%, db-list 47%, db-insert 55%.

Target thắng từng scenario: hello-world **Raw Bun.serve fetch** (43,019); json-serialization **Raw Bun.serve fetch** (38,567); path-params **Raw Bun.serve fetch** (46,933); query-params **Raw Bun.serve routes** (46,604); body-parsing **Raw Bun.serve routes** (44,581); db-sqlite **Raw Bun.serve routes** (51,851); db-list **Raw Bun.serve routes** (31,036); db-insert **Raw Bun.serve routes** (39,697).

### Cold start và bộ nhớ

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

Cold start đo từ lúc spawn tiến trình tới lần `GET /health` đầu tiên thành công; RSS đo bằng `ps` cho tiến trình server — idle (sau khi sẵn sàng) và loaded (sau khi đo xong).

## Orbit nhanh ở đâu

### So với các full framework (cùng mặt bằng: DI + decorators + pipeline)

- **NestJS Express**: Orbit thắng **8/8** scenario, nhanh hơn **3.10–6.15×** (ví dụ hello-world 27,795 vs 8,969; body-parsing 21,536 vs 4,300; db-list 14,432 vs 2,345).
- **NestJS Fastify**: Orbit thắng **6/8**, nhanh hơn **1.03–2.16×** ở các scenario thắng (body-parsing 1.74×, db-list 2.16×, db-insert 1.47×); chậm hơn hello-world 7% (27,795 vs 30,033 = 0.93×) và query-params 3% (22,059 vs 22,762 = 0.97×) — coi như hòa.
- Cold start nhanh hơn **~15×** so với NestJS Express (110ms vs 1,625ms) và **~17×** so với NestJS Fastify (1,924ms); RSS idle thấp hơn **~4–5×** (21.5MB vs 88.7MB / 100.0MB). p99 latency của Orbit là 1–2ms so với 3–15ms của NestJS Express.

### So với các framework Node

- **Express**: Orbit thắng **8/8**, nhanh hơn **2.74–4.08×** (ví dụ query-params 22,059 vs 7,145; db-list 14,432 vs 3,741).
- **Fastify**: Orbit thắng **8/8**, nhanh hơn **1.09–2.61×** (sát nhất: query-params 22,059 vs 20,219 = 1.09×; rộng nhất db-list 14,432 vs 5,520 = 2.61×). Orbit khởi động nhanh hơn ~6.6× (110ms vs 723ms) và dùng RSS idle ít hơn ~3.1× (21.5MB vs 67.3MB).
- **Raw node:http**: Orbit thắng **5/8** (db-list 2.08×, db-insert 1.78×, json 1.16×, body-parsing 1.15×, db-sqlite 1.14×) và thua hello-world (27,795 vs 29,223 = 0.95×), path-params (22,923 vs 24,843 = 0.92×), query-params (22,059 vs 25,456 = 0.87×). Để tham chiếu: raw node:http thắng Express 8/8, Fastify 8/8 và NestJS Express 8/8, nhưng chỉ thắng NestJS Fastify 5/8.

### So với baseline Bun thuần và micro-framework

- **Raw Bun.serve** (fetch/routes): trần runtime. Orbit đạt **44–65%** baseline raw Bun tốt nhất mỗi scenario — raw Bun routes nhanh hơn 1.42–2.29× và raw Bun fetch nhanh hơn 1.06–2.05× (sát nhất: db-list 14,432 vs 15,277 fetch = 0.94×). Khoảng cách đó là chi phí routing/param/DI/pipeline.
- **Elysia / Hono** (không DI, không decorators, không pipeline): Elysia dẫn **8/8** scenario 1.01–1.69× (sát nhất db-insert 21,787 vs 22,093 = 0.99×; rộng nhất json 21,560 vs 36,543 = 0.59×). Hono dẫn 6/8 scenario 1.08–1.37× trong khi Orbit thắng db-list (14,432 vs 13,620 = 1.06×) và db-insert (21,787 vs 17,717 = 1.23×). Với một framework có DI + pipeline đầy đủ, Orbit nằm cùng dải throughput với micro-framework trong khi cold start và bộ nhớ gần với baseline Bun thuần.

### Đọc kết quả cho công bằng

- **Nhóm full-featured** (DI + decorators + pipeline): Orbit, NestJS Express, NestJS Fastify — so sánh cùng mặt bằng.
- **Baseline raw**: không DI, decorators hay pipeline; khoảng cách tới Orbit là chi phí framework trên Bun (và khoảng cách từ raw node:http tới Express/Fastify là chi phí framework trên Node).
- **Micro-framework**: điểm tham chiếu throughput thuần.
- **Cold start & RSS** quan trọng cho serverless/edge và mật độ container; NestJS khởi động chậm hơn hàng chục lần và tốn bộ nhớ gấp nhiều lần.
- **Số đo có nhiễu.** Run này chạy trên máy macOS share. Trong run cuối, độ lệch max/min trung vị giữa hai lượt đo là 1.09×; 15/80 cặp target×scenario vượt 1.25× (lớn nhất: NestJS Express db-insert 3,073 vs 4,890 = 1.59×; Raw node:http db-insert 8,250 vs 12,261 = 1.49×; Raw Bun routes db-insert 28,304 vs 39,697 = 1.40×). Độ lệch lớn nhất của chính Orbit là 1.19× (trung vị 1.08×). Số liệu là best-of-2 × 6s trên một máy — không phải benchmark thống kê. Hãy coi các giá trị sát nhau là hòa và chỉ so trong cùng file JSON kết quả.
- **Cấu hình đo ảnh hưởng lớn.** Run cũ hơn (2026-09-23, best-of-3 × 10s, Bun 1.3.14) cho req/s hello-world cao hơn ở mọi framework (1.18–1.86×). Run 2026-12-17 trước đó trên workspace build (orbit-core 0.2.4 + thay đổi chưa release) cho Orbit 23,976 hello-world / 21,086 json / 16,753 db-sqlite, tức tarball 0.3.0/0.2.0 đã publish nhanh hơn 1.16–1.38× ở ba scenario này. Cửa sổ đo và tải máy khác nhau, nên đừng so số tuyệt đối giữa các run.

Kết quả phụ thuộc vào máy — hãy luôn chạy lại bộ benchmark trên máy của bạn trước khi kết luận cho workload cụ thể.

Xem thêm: [Kiến trúc & Trạng thái](/vi/guide/architecture), [Bắt đầu nhanh](/vi/guide/quick-start), và bản tiếng Anh tại [/guide/benchmark](/guide/benchmark).
