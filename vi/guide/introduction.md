# Giới thiệu

## Orbit là gì?

Orbit là một framework backend tiến bộ được tối ưu cho runtime [Bun](https://bun.sh). Nó theo mô hình phong cách NestJS — kiến trúc module, định tuyến dựa trên decorator và tiêm phụ thuộc — đồng thời tận dụng các khả năng hiệu suất gốc của Bun (`Bun.serve()`, `Bun.password`, socket gốc).

Dự án gồm nhiều repository: monorepo riêng tư `galaxy-orbit/packages` là workspace phát triển cho **38 package công khai `@galaxy-stack/orbit-*`** cộng 2 package workspace riêng tư (`orbit-docs`, `orbit-vscode`); mỗi package công khai được phát hành từ repository công khai riêng `galaxy-orbit/orbit-<name>` (xem [Phát hành & xuất bản](/vi/guide/architecture#phat-hanh-xuat-ban)), còn CLI (`@galaxy-stack/orbit-cli`) và MCP server (`@galaxy-stack/orbit-mcp`) nằm ở repository riêng `orbit-cli` / `orbit-mcp`. Xem [Kiến trúc & Trạng thái](/vi/guide/architecture) cho bản đồ package đầy đủ và giới hạn đã biết.

## Tại sao chọn Orbit?

### Hiệu suất Bun gốc

Không giống framework chạy trên Node.js qua adapter, Orbit được xây dựng cho Bun:

- **`Bun.serve()`**: Máy chủ HTTP gốc, không tốn chi phí Express/Fastify
- **`Bun.password`**: Băm mật khẩu tích hợp (Argon2id)
- **Socket gốc**: Transport microservice dùng TCP/WebSocket/HTTP gốc của Bun
- **`Bun.Transpiler` / `bun build`**: Chạy và đóng gói TypeScript nhanh

### Mô hình quen thuộc

Nếu đã dùng NestJS, bạn sẽ thấy quen ngay:

```typescript
@Controller('users')
class UserController {
  constructor(private userService: UserService) {}

  @Get()
  findAll() {
    return this.userService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.userService.findOne(id);
  }

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.userService.create(dto);
  }
}
```

### Bộ tính năng

- **Core**: Module với re-export bắc cầu (`exports: [OtherModule]`), Controller, Provider, Container DI (scope singleton/request/transient, bong bóng phạm vi, `forwardRef()` cho vòng tròn ở constructor và property), enhancer toàn cục (`APP_*` và `useGlobal*`), `app.get(token)`/`app.resolve(token)`
- **Pipeline**: Middleware, Guard, Pipe, Interceptor, Exception Filter (dựa trên Promise, khớp `@Catch(...types)`)
- **HTTP**: Decorator route/tham số gồm định tuyến theo host (`@Controller({ host })`, `@Get({ path, host })`, `@HostParam`), `@UploadedFile(s)`, `@Session`, `@Res()` response controller, `@Redirect`, `@Render`, `@Header`, `@HttpCode`, static asset, CORS, secure header mặc định; `app.setGlobalPrefix(prefix, { exclude })` và dạng viết tắt decorator tham số NestJS v12 (`@Body(pipe)`, `@Body({ pipes, schema })`)
- **Xác thực**: Zod (v4 hoặc v3) qua `ValidationPipe` / `ZodValidationPipe` và decorator transform; suy dẫn DTO qua `@galaxy-stack/orbit-mapped-types`
- **CQRS**: `@galaxy-stack/orbit-cqrs` — CommandBus/QueryBus/EventBus, EventPublisher, AggregateRoot, `@Saga()` + `ofType()` (luồng sự kiện RxJS; bus command/query async/await)
- **GraphQL**: Schema code-first, DataLoader, subscription, Federation v2
- **Cơ sở dữ liệu**: Tích hợp Drizzle ORM với mẫu Repository, transaction và migration
- **Microservices**: 6 transport (TCP, Redis, NATS, RabbitMQ, Kafka, gRPC trên HTTP/2 với định nghĩa protobuf `.proto` tùy chọn và fallback JSON) triển khai gốc
- **WebSocket**: Gateway với `@SubscribeMessage`, `@WebSocketServer`, hook vòng đời
- **Bảo mật**: Xác thực JWT, rate limit (`@galaxy-stack/orbit-throttler`: tier có tên, chặn `blockDuration`, nhóm subnet IPv6, module options dạng mảng/async; storage bộ nhớ/Redis), header kiểu Helmet, CSRF, làm sạch, API key
- **Khả năng quan sát**: Tracing, metric Prometheus, log có cấu trúc, health check
- **DevTools**: CLI, tiện ích VS Code, MCP server cho AI agent, devtools dashboard + dashboard React, docs playground/SDK generator

## Tổng quan kiến trúc

```text
HTTP Request ──▶ CORS ─▶ NestModule middleware ─▶ app.use() middleware
                    │
                    ▼
              Global guards ─▶ Controller guards ─▶ Method guards
                    │
                    ▼
              Global interceptors ─▶ Controller ─▶ Method ─▶ Handler
                    │                     (pipe bọc handler:
                    ▼                      global → controller → method → inline)
              Exception filters (global → controller → method, khớp @Catch)
```

Module được compile vào một container DI dùng chung theo mặc định; controller được khám phá từ mọi module và đăng ký vào router. Truyền `strictModuleBoundaries: true` cho `OrbitFactory.create()` để kiểm tra ranh giới imports/exports lúc bootstrap (xem [Ranh giới Module](/vi/guide/modules#ranh-gioi-module)). Xem [Kiến trúc & Trạng thái](/vi/guide/architecture) để biết chi tiết và giới hạn hiện tại.

## So sánh với NestJS

| Tính năng | Orbit | NestJS |
|---------|-------|--------|
| Runtime | Bun (gốc) | Node.js |
| Máy chủ HTTP | `Bun.serve()` | Express/Fastify |
| Hệ thống module | ✅ (container dùng chung; kiểm tra `strictModuleBoundaries` tùy chọn) | ✅ (có đóng gói) |
| Tiêm phụ thuộc | ✅ + bong bóng phạm vi | ✅ |
| Decorator | ✅ | ✅ |
| Guard/Pipe/Interceptor/Filter | ✅ dựa trên Promise | ✅ dựa trên RxJS |
| Microservices | 6 transport gốc | Thư viện ngoài |
| GraphQL | ✅ | ✅ |
| WebSocket | ✅ | ✅ |
| CLI / MCP | ✅ (CLI chỉ Bun, MCP stdio, skill) | ✅ Nest CLI |
| CQRS | ✅ (@Saga() + ofType()) | ✅ (@nestjs/cqrs) |
| Versioning & prefix | ✅ (`enableVersioning()`: URI/Header/Media-type/Custom; `setGlobalPrefix(prefix, { exclude })`) | ✅ |
| Định tuyến theo host | ✅ (`@Controller({ host })`, `@Get({ path, host })`, `@HostParam`; `:param` khớp một nhãn) | ✅ |
| Vòng tròn DI | ✅ (`@Inject(forwardRef(() => X))` ở constructor và property) | ✅ |
| Viết tắt decorator tham số | ✅ (`@Body(pipe)`, `@Body({ pipes, schema })`) | ✅ (v12) |
| Phụ thuộc ngoài | Tối thiểu | Nhiều |

## Yêu cầu

- **Bun** >= 1.0.0 (phát triển và kiểm thử trên Bun 1.4.x)
- **TypeScript** >= 5.0.0 (để phát metadata decorator, bật `experimentalDecorators` và `emitDecoratorMetadata`; Bun transpiler chạy được khi thiếu nhưng `tsc` cần)

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

## Các bước tiếp theo

- [Bắt đầu nhanh](/vi/guide/quick-start) — tạo ứng dụng đầu tiên
- [Cấu trúc dự án](/vi/guide/project-structure) — cách tổ chức dự án
- [Kiến trúc & Trạng thái](/vi/guide/architecture) — tầng package, runtime, giới hạn đã biết
- [Module](/vi/guide/modules), [Controller](/vi/guide/controllers), [Provider](/vi/guide/providers)
