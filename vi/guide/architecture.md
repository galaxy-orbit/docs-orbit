# Kiến trúc & Trạng thái

Trang này mô tả cách Orbit được ghép nối hiện nay: bố cục repository, các tầng package, runtime hỗ trợ và những giới hạn đã biết (cố ý hoặc còn trong roadmap).

## Repository

Orbit là monorepo-of-repos: `galaxy-orbit/packages` là workspace phát triển riêng tư, còn mỗi package công khai được phát hành từ repository công khai riêng (`galaxy-orbit/orbit-<name>`). Xem [Phát hành & xuất bản](#phat-hanh-xuat-ban) để biết cách cắt một bản phát hành.

| Repository | Nội dung |
|---|---|
| `galaxy-orbit/packages` (riêng tư) | Monorepo phát triển: 38 package công khai `@galaxy-stack/orbit-*` + 2 package workspace riêng tư (`@galaxy-stack/orbit-docs`, `orbit-vscode`), cùng app dashboard React (`apps/dashboard`) và bộ benchmark (`benchmarks/`). Chỉ chạy CI (`ci.yml`) — không có publish workflow |
| `galaxy-orbit/orbit-<name>` (công khai, một repo mỗi package) | Nguồn phát hành riêng cho từng package công khai (vd. `orbit-core`, `orbit-cache`, `orbit-graphql`); `.github/workflows/publish.yml` xuất bản lên npm qua OIDC trusted publishing |
| `orbit-cli/` | `@galaxy-stack/orbit-cli` — CLI chỉ chạy Bun (`orbit`): `new`, `generate`, `dev`, `build`, `test`, `migrate`, `info`; phát hành từ `galaxy-orbit/orbit-cli` |
| `orbit-mcp/` | `@galaxy-stack/orbit-mcp` — MCP server stdio (giao thức `2025-03-26`), không phụ thuộc runtime, chạy Bun hoặc Node ≥ 18; kèm `skills/orbit-framework/SKILL.md`; phát hành từ `galaxy-orbit/orbit-mcp` |
| `docs-orbit/` | Trang tài liệu VitePress này (tiếng Anh + tiếng Việt); tự động deploy lên Vercel mỗi khi push `main` |

## Hỗ trợ runtime

| Runtime | Hỗ trợ |
|---|---|
| Bun | Runtime chính — phát triển và kiểm thử trên Bun 1.4.x; mọi package nhắm tới Bun |
| Node.js | Chỉ MCP server và các package tiện ích thuần được kiểm thử dưới Node ≥ 18; framework, CLI và dự án tạo mới đều nhắm tới Bun |

Metadata decorator của TypeScript cần `experimentalDecorators` và `emitDecoratorMetadata` khi type-check hoặc compile bằng `tsc`; Bun chạy trực tiếp code mà không cần bước build riêng.

## Các tầng package

### Core

| Package | Phiên bản | Vai trò |
|---|---|---|
| `@galaxy-stack/orbit-core` | 0.4.1 | Factory ứng dụng (`OrbitFactory`/`BunFactory`), container DI, module compiler, router (API versioning tương thích NestJS qua `enableVersioning`), execution pipeline, decorator HTTP, tiện ích resilience/cluster |
| `@galaxy-stack/orbit-common` | 0.3.0 | Decorator dùng chung, ngoại lệ, pipe, hợp đồng thực thi, helper secure header (core re-export) |
| `@galaxy-stack/orbit-config` | 0.1.12 | `ConfigModule`/`ConfigService`, nạp .env, profile, namespace, xác thực Zod |
| `@galaxy-stack/orbit-validation` | 0.2.0 | Pipe xác thực Zod 4/3 và decorator transform |
| `@galaxy-stack/orbit-platform-bun` | 0.1.13 | `BunAdapter` — adapter `Bun.serve` mức thấp |
| `@galaxy-stack/orbit-mapped-types` | 0.2.1 | `PartialType`, `PickType`, `OmitType`, `IntersectionType` (dạng variadic + mảng) với kế thừa metadata/initializer |
| `@galaxy-stack/orbit-cqrs` | 0.2.1 | Command/Query/Event bus, `EventPublisher`, `AggregateRoot`, `@Saga()` + `ofType()` (`EventBus` dựa trên RxJS; bus command/query vẫn async/await) |

### Dữ liệu & nhắn tin

| Package | Phiên bản | Vai trò |
|---|---|---|
| `@galaxy-stack/orbit-database` | 0.1.14 | `DatabaseModule`, `BunDataSource`, `Repository`/`DrizzleRepository`, entity Drizzle, transaction |
| `@galaxy-stack/orbit-cache` | 0.1.13 | Cache bộ nhớ/Redis, `CacheInterceptor`, decorator kiểu `@Cacheable` |
| `@galaxy-stack/orbit-event-bus` | 0.7.3 | Event bus trong tiến trình (`EventBusModule`, `@OnEvent`) |
| `@galaxy-stack/orbit-queue` | 0.9.3 | Job queue (driver bộ nhớ/Redis) |
| `@galaxy-stack/orbit-sse` | 0.6.3 | Hỗ trợ Server-Sent Events |
| `@galaxy-stack/orbit-http-client` | 0.5.3 | HTTP client có kiểu |
| `@galaxy-stack/orbit-i18n` | 0.6.3 | Quốc tế hóa |
| `@galaxy-stack/orbit-file-storage` | 0.6.3 | Driver lưu trữ file (local/S3-style) |

### Microservices

| Package | Phiên bản | Transport |
|---|---|---|
| `@galaxy-stack/orbit-microservices` | 0.1.12 | Lớp cơ sở (`MicroserviceFactory`, `Server`, `ClientProxy`, decorator, client registry) |
| `@galaxy-stack/orbit-microservices-tcp` | 0.1.11 | JSON phân tách dòng trên TCP gốc của Bun |
| `@galaxy-stack/orbit-microservices-redis` | 0.1.11 | RESP + Pub/Sub |
| `@galaxy-stack/orbit-microservices-nats` | 0.1.11 | Giao thức NATS, queue group, wildcard |
| `@galaxy-stack/orbit-microservices-rmq` | 0.1.11 | AMQP 0-9-1 |
| `@galaxy-stack/orbit-microservices-kafka` | 0.1.11 | Giao thức nhị phân Kafka, consumer group |
| `@galaxy-stack/orbit-microservices-grpc` | 0.2.0 | HTTP/2 + đóng khung gRPC, protobuf qua `protoPath` (cấu hình bằng `protoLoader`), fallback JSON |

### GraphQL & WebSocket

| Package | Phiên bản | Vai trò |
|---|---|---|
| `@galaxy-stack/orbit-graphql` | 0.1.18 | Schema builder code-first, `GraphQLHandler`, DataLoader, subscription, giới hạn bảo mật |
| `@galaxy-stack/orbit-graphql-federation` | 0.1.14 | Helper subgraph Federation v2 |
| `@galaxy-stack/orbit-websockets` | 0.1.12 | Gateway, `@SubscribeMessage`, `BunWebSocketAdapter`, `WebSocketsModule` |

### Bảo mật

| Package | Phiên bản | Vai trò |
|---|---|---|
| `@galaxy-stack/orbit-auth` | 0.1.12 | JWT qua `jose`, `JwtAuthGuard`, `CurrentUser`, băm mật khẩu bằng `Bun.password` |
| `@galaxy-stack/orbit-security` | 0.1.12 | CSRF, pipe làm sạch, API key, helper crypto, nền tảng rate limit |
| `@galaxy-stack/orbit-throttler` | 0.2.0 | `ThrottlerModule`, `ThrottlerGuard`, `@Throttle`, `@SkipThrottle`, chặn `blockDuration`, nhóm subnet IPv6, options dạng mảng/async, storage bộ nhớ/Redis |

### Khả năng quan sát

| Package | Phiên bản | Vai trò |
|---|---|---|
| `@galaxy-stack/orbit-logger` | 0.6.3 | `LoggerModule`/`LoggerService`, transport, formatter, log buffer, middleware log request |
| `@galaxy-stack/orbit-observability` | 0.1.12 | `Tracer`, `MetricsRegistry`, `Logger` gắn correlation |
| `@galaxy-stack/orbit-telemetry` | 0.1.13 | Thu thập/báo cáo telemetry |
| `@galaxy-stack/orbit-terminus` | 0.1.12 | Health check (indicator bộ nhớ, HTTP, database) |

### Công cụ & DX

| Package | Phiên bản | Vai trò |
|---|---|---|
| `@galaxy-stack/orbit-schedule` | 0.1.12 | `@Cron`, `@Interval`, `@Timeout`, `SchedulerService` |
| `@galaxy-stack/orbit-swagger` | 0.2.0 | Document builder OpenAPI (nhận biết global prefix, route object theo host), Swagger UI, decorator |
| `@galaxy-stack/orbit-docs` (riêng tư) | 0.1.0 | API playground và SDK TypeScript generator |
| `@galaxy-stack/orbit-devtools` | 0.9.3 | `DevtoolsDashboard` + format lỗi/lỗi có kiểu |
| `@galaxy-stack/orbit-runtime` | 0.1.12 | Tối ưu runtime Bun |
| `@galaxy-stack/orbit-compression` | 0.2.1 | Middleware nén phản hồi HTTP (br/gzip/deflate qua `node:zlib`, thương lượng `Accept-Encoding`, mặc định đệm + streaming tùy chọn) |
| `@galaxy-stack/orbit-testing` | 0.2.0 | `Test`, helper E2E, snapshot, contract, load test |
| `orbit-vscode` (riêng tư) | 0.1.0 | Snippet, autocomplete, chẩn đoán cho VS Code |

**Metadata package & tree-shaking:** mọi package khai báo `keywords`, `author` và cờ `sideEffects` để bundler tree-shake an toàn. Package helper thuần dùng `"sideEffects": false`; entry bundle import `reflect-metadata` hoặc đăng ký transport (`orbit-core`, `orbit-common`, `orbit-swagger`, các transport microservice, …) dùng `"sideEffects": ["./dist/index.js"]` để giữ side effect của entry trong khi vẫn bỏ được module không dùng.

### Repository riêng

| Package | Phiên bản | Ghi chú |
|---|---|---|
| `@galaxy-stack/orbit-cli` | 0.1.20 | CLI chỉ chạy Bun; xem [Orbit CLI](/vi/ecosystem/cli) |
| `@galaxy-stack/orbit-mcp` | 0.4.5 | MCP server stdio + skill; xem [MCP](/vi/packages/mcp) |

## Phát hành & xuất bản

Một bản phát hành bắt đầu trong monorepo và kết thúc ở repository riêng của từng package — monorepo là workspace phát triển và chỉ chạy CI.

1. **Mô tả thay đổi** bằng changeset trong `packages/`: `bun run changeset` tạo `.changeset/*.md`; commit file đó.
2. **Tăng phiên bản monorepo** bằng `bunx changeset version` (bump version, cập nhật dải phụ thuộc nội bộ và `CHANGELOG.md` của từng package), rồi commit.
3. **Đồng bộ từng package đã đổi sang repository riêng**: `bash scripts/sync-repo.sh <thư-mục-package> push` (vd. `sync-repo.sh common push`, rồi `sync-repo.sh core push`, rồi các package phụ thuộc). Script clone hoặc copy `galaxy-orbit/orbit-<name>`, ghi đè nội dung package từ monorepo (giữ `.github/`, `.changeset/` và `CHANGELOG.md` của repo riêng), copy `scripts/build-types.sh` và `tsconfig.base.json` không có `paths`, sửa metadata `repository` trong `package.json` trỏ về repo riêng (bắt buộc cho npm provenance), commit `sync: <pkg>@<version> from orbit monorepo` rồi push `main`.
4. **Repository riêng tự xuất bản**: `.github/workflows/publish.yml` của repo đó chạy khi push `main` (hoặc `workflow_dispatch`), build JS + declaration, chạy `bunx changeset version` (bình thường là no-op vì version đã được bump trong monorepo), kiểm tra package có tồn tại trên npm không, rồi xuất bản bằng `bunx changeset publish` qua npm **OIDC trusted publishing** (`id-token: write`, `NPM_CONFIG_PROVENANCE: true`) — không cần `NPM_TOKEN`. Hãy xuất bản theo thứ tự phụ thuộc (`common`, rồi `core`, rồi các package phụ thuộc). `sync-repo.sh` tạo lại `publish.yml`/`ci.yml` cho từng repo riêng để workflow luôn cập nhật.

Lưu ý:

- **Monorepo không có publish workflow.** `galaxy-orbit/packages` là repo riêng tư nên OIDC trusted publishing không thể xác thực từ đó; workflow duy nhất là `ci.yml` (typecheck, build, unit test + coverage, e2e). `publish.yml` nằm ở từng repository riêng.
- **Tên package hoàn toàn mới** bắt đầu bằng một lần bootstrap thủ công: npm chưa có đăng ký trusted publisher cho package chưa tồn tại, nên bản đầu được publish thủ công (hoặc `npm stage publish` + maintainer duyệt), sau đó repo/workflow được đăng ký làm trusted publisher trên npmjs.com. `publish.yml` của repo riêng phát hiện package chưa có trên npm (`npm view <pkg> version` thất bại), bỏ qua bước publish kèm cảnh báo và trở lại publish qua OIDC khi package đã tồn tại. `orbit-compression`, `orbit-cqrs` và `orbit-mapped-types` đã hoàn tất bootstrap này (0.1.0 thủ công; **0.1.1 và dòng hiện tại 0.2.0 do CI publish** qua OIDC + npm provenance), nên mọi bản sau của các package đó dùng cùng luồng OIDC như các package cũ. Các dòng đã phát hành hiện tại đều đi qua pipeline này kèm attestation provenance: `orbit-core` 0.4.1, `orbit-common` 0.3.0, `orbit-database` 0.1.14, `orbit-graphql` 0.1.18, `orbit-swagger`/`orbit-throttler`/`orbit-validation`/`orbit-testing`/`orbit-microservices-grpc` 0.2.0, `orbit-cqrs` 0.2.1, `orbit-compression` 0.2.1 và `orbit-mapped-types` 0.2.1 (kiểm tra bằng `npm view <pkg> dist.attestations`). `orbit-core` 0.4.0 là bản hoàn thiện đầu tiên; **0.4.1** khôi phục hai runtime re-export (`RequestMethod`, `isAppEnhancerToken`) bị bundle standalone externalized làm rơi (có trong `dist/*.d.ts` nhưng thiếu ở `dist/index.js`), và thêm guard trước publish (`packages/core/scripts/check-standalone-exports.sh`) để bắt lệch export khai báo-vs-runtime trước khi phát hành.
- **`orbit-cli` và `orbit-mcp`** là repository riêng với `publish.yml` theo changeset (cũng OIDC trusted publishing); chúng chạy `bunx changeset version`, commit bump trở lại `main`, rồi xuất bản — `orbit-mcp` còn build lại bundle `.mcpb` trước khi xuất bản.
- **Trang tài liệu này** (`galaxy-orbit/docs-orbit`) tự động deploy lên Vercel mỗi khi push `main`; xem [Deploy docs lên Vercel](/vi/deploy-to-vercel).

## Vòng đời request (hiện tại)

1. **Middleware** — CORS (từ tùy chọn `OrbitFactory.create`), rồi middleware `NestModule.configure()`, rồi middleware `app.use()`. Đường dẫn middleware module được chuẩn hóa bắt đầu bằng `/`; `forRoutes(ControllerClass)` mở rộng thành route của controller.
2. **Request scope** — request chạy trong `container.runWithRequestScope(...)` (`AsyncLocalStorage`) với `REQUEST` gắn vào Web `Request` hiện tại khi đồ thị provider có provider scope request/transient (`container.hasRequestScopedProviders()`) **hoặc** route có enhancer (guard/pipe/interceptor/filter, global hoặc local, kể cả inline pipe ở tham số — enhancer scope REQUEST có thể chỉ được auto-register khi resolve lần đầu). App tĩnh không enhancer bỏ qua cấp phát ALS (GraphQL và module không-HTTP khác tự mở scope khi cần).
3. **Guard** — toàn cục (provider `APP_GUARD` từ mọi module trước, rồi `useGlobalGuards`) → controller → method. Guard đầu tiên trả/ném `false` sẽ chặn.
4. **Interceptor** — toàn cục → controller → method; ngoài cùng chạy trước, handler trong cùng. Dựa trên Promise: `intercept(context, next)`.
5. **Pipe** — toàn cục → controller → method → inline theo tham số; mỗi pipe chạy `transform(value, metadata)`. Pipe xác thực dùng `options.schema` hoặc `metadata.metatype.schema` (router đã điền `metatype` từ `design:paramtypes`, nên lớp DTO có `static schema` xác thực được).
6. **Handler** — decorator route/tham số được resolve; metadata `@HttpCode`/`@Header`/`@Redirect`/`@Render` đã cache được áp dụng; `@Res()` gom vào `OrbitResponse` (trả `Response` sẽ thắng; trả `undefined` gửi response đã gom hoặc 204). `OrbitResponse` chỉ được cấp phát khi handler khai báo `@Res()` hoặc route có enhancer (guard/interceptor/filter); khi tồn tại, nó được expose cho guard/interceptor/filter qua `context.getResponse()` và header ở đó (vd. header rate-limit) được gộp vào response cuối, kể cả response lỗi.
7. **Exception filter** — khi guard/pipe/interceptor/handler ném lỗi: toàn cục → controller → method; `@Catch(...types)` khớp bằng `instanceof` (`@Catch()` rỗng = bắt mọi); filter đầu tiên trả giá trị/`Response` sẽ thắng; nếu không, response lỗi mặc định được gửi.

## Giới hạn đã biết

Phần lớn được ghi trong ROADMAP của repo packages (`packages/ROADMAP.md`, mục "Known limitations"); số còn lại là lựa chọn thiết kế đã ghi rõ, không phải lỗi tài liệu:

- **Ranh giới module là kiểm tra tùy chọn, không phải viết lại container** — mặc định provider của mọi module vẫn nằm trong một container dùng chung (một instance mỗi token, chia sẻ giữa các module như lưu ý shared-instance của NestJS), nên provider nào cũng resolvable từ mọi nơi. Truyền `OrbitFactory.create(AppModule, { strictModuleBoundaries: true })` để bootstrap fail với `ModuleBoundaryError` khi provider/controller inject token không khai báo cục bộ, không được import export (kể cả module được re-export), không do module toàn cục cung cấp, không phải token framework, và không phải `@Optional()`. Re-export module (`exports: [OtherModule]`) được resolve bắc cầu; provider riêng tư vẫn là riêng tư. Xem [Ranh giới Module](/vi/guide/modules#ranh-gioi-module).
- **API versioning là tùy chọn trên ứng dụng, không tự động** — gọi `app.enableVersioning(options?)` trước `listen()` để đăng ký/khớp route theo phiên bản (`VersioningType.URI`/`HEADER`/`MEDIA_TYPE`/`CUSTOM`, `defaultVersion`, `prefix`, `@Controller({ version })`, `@Version()` với ghi đè cấp handler, `VERSION_NEUTRAL`, `@Version(['1','2'])`). Không gọi thì phiên bản route bị bỏ qua. Singleton `VersioningManager`/`versioningManager` và các helper vẫn được export cho wiring tùy chỉnh. `app.setGlobalPrefix(prefix, { exclude })` và định tuyến theo Host (`@Controller({ host })`, `@Get({ path, host })`, `@HostParam()`, mẫu chính xác/`:param`/`*`) được hỗ trợ và kết hợp với versioning; không có shortcut đăng ký route `app.get()` và host không phải tùy chọn versioning. Xem [Phiên bản API](/vi/guide/versioning) và [Định tuyến theo Host](/vi/guide/controllers#host-based-routing).
- **CQRS là package duy nhất dùng RxJS** — `@galaxy-stack/orbit-cqrs` có `@Saga()` và `ofType()` (từ 0.2.0; hiện tại 0.2.1) (phụ thuộc `rxjs ^7.8.2`): saga được khám phá từ provider DI singleton, nhận `EventBus` dưới dạng `Observable<IEvent>`, và giá trị truthy phát ra được thực thi qua `CommandBus.execute()` theo thứ tự. Command chạy bất đồng bộ so với `publish()`; lỗi saga/command được chuyển tới `UnhandledExceptionBus` khi có listener và được log nếu không. Host saga scope request/transient ném `UnsupportedSagaScopeException`; bus command/query vẫn dùng Promise. Xem [CQRS](/vi/packages/cqrs#saga).
- **Nén HTTP là tùy chọn, mặc định đệm và có streaming tùy chọn** — core không bật mặc định; hãy thêm `createCompressionMiddleware()` từ `@galaxy-stack/orbit-compression` bằng `app.use()` (br/gzip/deflate, threshold, Vary). Chế độ đệm nén toàn bộ body và đặt `Content-Length`; truyền `{ stream: true }` để pipe body phản hồi qua transform zlib gốc (bỏ `Content-Length`, chỉ áp `threshold` khi upstream khai báo `Content-Length` đã biết, và quay về đường đệm khi có hàm `compress` tùy chỉnh); xem [Nén](/vi/packages/compression#streaming-mode).
- **Phụ thuộc vòng tròn dùng `forwardRef()`** — vòng module dùng `imports: [forwardRef(() => OtherModule)]`; vòng provider dùng `@Inject(forwardRef(() => OtherService))` ở tham số constructor hoặc thuộc tính class (cả hai provider resolve thành cùng instance singleton; hai phía hoặc một phía, self-reference, vòng 3+, alias `useExisting` và factory `inject` đều chạy). Vòng lặp không có cạnh `forwardRef()` nào ném `Circular dependency detected: A -> B -> A`. `forwardRef` import từ `@galaxy-stack/orbit-core` (cũng được `@galaxy-stack/orbit-common` export). Xem [Tiêm phụ thuộc](/vi/guide/dependency-injection#phu-thuoc-vong-tron).
- **Decorator tham số nhận dạng viết tắt NestJS v12** — `@Body(pipe)`, `@Body({ pipes, schema })`, `@Body('field', pipe)` và `@Query(pipe)` đều được hỗ trợ (object có `pipes`/`schema` = options, chuỗi/nil = data, pipe class/instance = pipe); pipe inline không còn cần tên trường trước. Xem [Xác thực](/vi/guide/validation#dang-viet-tat-cua-decorator-nestjs-v12).
- **gRPC hỗ trợ định nghĩa protobuf thật** — khi truyền `protoPath` (`protoLoader` cấu hình cách parse), kiểu message request/response được resolve theo service/method và frame được encode protobuf trên HTTP/2 (`application/grpc+proto`, `grpc-status`/`grpc-message`); không có file `.proto` thì transport fallback sang đóng khung JSON (`application/grpc+json`). Xem [Giao thức gRPC](/vi/guide/microservices-grpc).
- **Guard và interceptor GraphQL chạy trong `GraphQLHandler`** (từ `orbit-graphql` 0.1.17, cần `orbit-core >= 0.3.1` cho global enhancer khai báo bằng `app.useGlobal*()` và resolver request-scoped) — `APP_GUARD`/`APP_INTERCEPTOR`, `app.useGlobal*()`, `guards`/`interceptors` cấp module, `@UseGuards()`/`@UseInterceptors()` trên resolver và decorator tham số Orbit áp dụng cho query, mutation, `@ResolveField` và subscription. Lỗi GraphQL vẫn trả HTTP 200 kèm mảng `errors`; xem [Guard và interceptor GraphQL](/vi/guide/graphql#guard-va-interceptor).
- **Đơn vị throttler khác NestJS** — `ttl` và `blockDuration` tính bằng **giây** (NestJS dùng mili-giây). Package hỗ trợ nhiều tier có tên (`throttlers: [...]`), `keyGenerator` cho `@Throttle`, `getTracker`/`skipIf`/`ignoreUserAgents` theo tier, `@SkipThrottle({ tier: true })`, `limit`/`ttl`/`blockDuration` dạng hàm, chặn bằng `blockDuration`, nhóm subnet IPv6 (`ipv6SubnetPrefix`, mặc định `/64`; IPv4-mapped/NAT64 thu về IPv4), và dạng mảng / async module options (`forRoot([...])`, `forRootAsync` với `useFactory`/`useClass`/`useExisting`). Xem [Giới hạn tốc độ](/vi/guide/rate-limiting).
- **Key tĩnh của cache được scope theo URL** — `@CacheKey('product')` trên `GET /products/:id` lưu dưới `product:GET:/products/1` (method + path + query); hàm key dùng nguyên văn. Context không có Web `Request` trong `getArgs()` giữ hậu tố hash args cũ. Khi nâng cấp từ bản cache cũ, các entry ghi dưới dạng hash cũ (`base:<hash>`) sẽ không được tra theo URL-scoped đọc tới — hãy xoá hoặc invalidate một lần sau khi nâng cấp. Xem [Bộ nhớ đệm](/vi/guide/caching) để biết chi tiết.
- **Test live là opt-in và tự bỏ qua khi thiếu service** — bộ mặc định giữ hermetic (SQLite trong bộ nhớ và socket RESP giả). Các bộ live đã có và đã verify với server thật: khối Redis cache/throttler chạy khi có Redis local tại `redis://127.0.0.1:6379/15` (tự bỏ qua nếu không có, đổi bằng `ORBIT_TEST_REDIS_URL` / `ORBIT_TEST_REDIS=0|1`), còn bộ database live chạy PostgreSQL, MySQL, LibSQL và MongoDB khi đặt `ORBIT_TEST_LIVE_DB=1` hoặc `ORBIT_TEST_PG_URL` / `ORBIT_TEST_MYSQL_URL` / `ORBIT_TEST_MONGO_URL` (xem [Database](/vi/packages/database#test-tich-hop-live)).

## Đọc tiếp

- [Bắt đầu nhanh](/vi/guide/quick-start) · [Cấu trúc dự án](/vi/guide/project-structure) · [Di chuyển từ NestJS](/vi/guide/migration)
- [Benchmark](/vi/guide/benchmark) · [Dashboard](/vi/guide/dashboard) · [MCP & AI agent](/vi/guide/ai-agents-mcp)
