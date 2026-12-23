---
layout: home

hero:
  name: "Orbit"
  text: "Framework theo phong cách NestJS cho Bun"
  tagline: Nhanh, mô-đun và được xây dựng cho runtime Bun
  actions:
    - theme: brand
      text: Bắt đầu
      link: /vi/guide/introduction
    - theme: alt
      text: Xem trên GitHub
      link: https://github.com/galaxy-orbit

features:
  - icon: ⚡
    title: Tối ưu cho Bun
    details: Xây dựng cho runtime Bun. Dùng Bun.serve(), Bun.password và socket gốc để đạt hiệu suất tối đa — có benchmark so với NestJS, Fastify, Express, Elysia và Hono.

  - icon: 🧩
    title: Kiến trúc Mô-đun
    details: Tổ chức mã nguồn với module, controller và provider. Tiêm phụ thuộc đầy đủ với 3 phạm vi — singleton, request, transient — bong bóng phạm vi, vòng tròn DI với forwardRef và re-export module bắc cầu.

  - icon: 🎨
    title: Dựa trên Decorator
    details: Decorator theo phong cách NestJS cho routing, validation, caching, CQRS và hơn nữa. @Controller, @Get, @Injectable, @Module, @CommandHandler.

  - icon: 📡
    title: 6 Giao thức Microservice
    details: TCP, Redis, NATS, RabbitMQ, Kafka và gRPC trên HTTP/2 với định nghĩa protobuf tùy chọn — triển khai gốc không cần phụ thuộc bên ngoài.

  - icon: 🔮
    title: Hỗ trợ GraphQL
    details: GraphQL code-first với DataLoader, subscription, giới hạn bảo mật và hỗ trợ Federation v2.

  - icon: 🗄️
    title: Tích hợp Cơ sở dữ liệu
    details: Hỗ trợ Drizzle ORM cho PostgreSQL, MySQL, SQLite và MongoDB với mẫu Repository và giao dịch.

  - icon: 🔐
    title: Bảo mật tích hợp
    details: Secure header bật mặc định, xác thực JWT, giới hạn tốc độ với tier có tên/blockDuration/nhóm IPv6, bảo vệ CSRF, làm sạch đầu vào và API key.

  - icon: 📊
    title: Khả năng quan sát
    details: Truy vết kiểu OpenTelemetry, metric Prometheus, log có cấu trúc với ID tương quan và module telemetry.

  - icon: 🛠️
    title: Công cụ phát triển
    details: CLI chỉ chạy Bun, tiện ích VS Code, devtools dashboard, MCP server + skill cho AI agent và format lỗi đẹp mắt.
---

<style>
:root {
  --vp-home-hero-name-color: transparent;
  --vp-home-hero-name-background: -webkit-linear-gradient(120deg, #bd34fe 30%, #41d1ff);
}
</style>

## Ví dụ nhanh

```typescript
import { BunFactory, Module, Controller, Get, Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
class UserService {
  getUsers() {
    return [{ id: 1, name: 'John' }];
  }
}

@Controller('users')
class UserController {
  constructor(private userService: UserService) {}

  @Get()
  findAll() {
    return this.userService.getUsers();
  }
}

@Module({
  controllers: [UserController],
  providers: [UserService],
})
class AppModule {}

const app = await BunFactory.create(AppModule);
await app.listen(3000);
```

## Tại sao chọn Orbit?

| Tính năng | Orbit | NestJS |
|---------|-------|--------|
| Runtime | Bun (gốc) | Node.js |
| Máy chủ HTTP | `Bun.serve()` | Express/Fastify |
| Băm mật khẩu | `Bun.password` | bcrypt |
| Microservices | 6 transport gốc | Thư viện ngoài |
| Pipeline request | Dựa trên Promise, filter `@Catch(...types)` | Dựa trên RxJS |
| CQRS | Tích hợp (`@Saga()` + `ofType()`) | @nestjs/cqrs |
| AI agent | MCP server + skill | — |
| Benchmark | [Đo với 9 đối thủ](/vi/guide/benchmark) | — |

## Tổng quan về các gói

Orbit có **38 package công khai `@galaxy-stack/orbit-*`** (cùng 2 package workspace riêng tư: `@galaxy-stack/orbit-docs` và extension `orbit-vscode`). Monorepo riêng tư `galaxy-orbit/packages` là workspace phát triển; mỗi package công khai được phát hành từ repository riêng `galaxy-orbit/orbit-<name>` (xem [Phát hành & xuất bản](/vi/guide/architecture#phat-hanh-xuat-ban)), còn CLI (`@galaxy-stack/orbit-cli`) và MCP server (`@galaxy-stack/orbit-mcp`) nằm ở repository riêng:

- **Core**: `@galaxy-stack/orbit-core`, `@galaxy-stack/orbit-common`, `@galaxy-stack/orbit-config`, `@galaxy-stack/orbit-validation`, `@galaxy-stack/orbit-platform-bun`, `@galaxy-stack/orbit-mapped-types`, `@galaxy-stack/orbit-cqrs`
- **Dữ liệu & nhắn tin**: `@galaxy-stack/orbit-database`, `@galaxy-stack/orbit-cache`, `@galaxy-stack/orbit-event-bus`, `@galaxy-stack/orbit-queue`, `@galaxy-stack/orbit-sse`, `@galaxy-stack/orbit-http-client`, `@galaxy-stack/orbit-i18n`, `@galaxy-stack/orbit-file-storage`
- **Microservices**: `@galaxy-stack/orbit-microservices` + `tcp`, `redis`, `nats`, `rmq`, `kafka`, `grpc`
- **GraphQL & WebSocket**: `@galaxy-stack/orbit-graphql`, `@galaxy-stack/orbit-graphql-federation`, `@galaxy-stack/orbit-websockets`
- **Bảo mật**: `@galaxy-stack/orbit-auth`, `@galaxy-stack/orbit-security`, `@galaxy-stack/orbit-throttler`
- **Khả năng quan sát**: `@galaxy-stack/orbit-observability`, `@galaxy-stack/orbit-telemetry`, `@galaxy-stack/orbit-logger`, `@galaxy-stack/orbit-terminus`
- **Công cụ**: `@galaxy-stack/orbit-schedule`, `@galaxy-stack/orbit-swagger`, `@galaxy-stack/orbit-docs`, `@galaxy-stack/orbit-devtools`, `@galaxy-stack/orbit-runtime`, `@galaxy-stack/orbit-compression`, `@galaxy-stack/orbit-testing`

Xem [Kiến trúc & Trạng thái](/vi/guide/architecture) cho phiên bản và giới hạn đã biết.
