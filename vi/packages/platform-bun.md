# @galaxy-stack/orbit-platform-bun

Bộ điều hợp HTTP sử dụng Bun.serve() để đạt hiệu suất tối đa.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-platform-bun
```

## Tổng quan

Gói này cung cấp `BunHttpAdapter`, bộ điều hợp HTTP độc lập xây trực tiếp trên API `Bun.serve()` gốc của Bun. Ứng dụng tạo bằng `BunFactory` (hoặc `OrbitFactory`) dùng pipeline `Bun.serve()` riêng của Orbit; `BunHttpAdapter` hữu ích khi bạn cần bảng route tối giản hoặc muốn nhúng handler Orbit sau một adapter thủ công.

## Tính năng

- Tích hợp `Bun.serve()` gốc
- Không có phụ thuộc HTTP bên ngoài
- Đăng ký route với khớp `:param` và wildcard
- Chuỗi middleware (`use(middleware)`)
- Tùy chọn `reusePort` và `maxRequestBodySize`

## Sử dụng

```typescript
import { BunHttpAdapter } from '@galaxy-stack/orbit-platform-bun';

const adapter = new BunHttpAdapter({
  port: 3000,
  hostname: '0.0.0.0',
  development: process.env.NODE_ENV !== 'production',
});

adapter.use(async (request, next) => {
  const response = await next();
  response.headers.set('x-powered-by', 'orbit');
  return response;
});

adapter.addRoute('GET', '/health', () => Response.json({ status: 'ok' }));
adapter.addRoute('GET', '/users/:id', (request, params) =>
  Response.json({ id: params.id }),
);

const server = await adapter.listen();
await adapter.close();
```

## Tùy chọn cấu hình

```typescript
import type { BunAdapterOptions } from '@galaxy-stack/orbit-platform-bun';

const options: BunAdapterOptions = {
  port: 3000,
  hostname: '0.0.0.0',
  development: false,
  reusePort: true,
  maxRequestBodySize: 10 * 1024 * 1024, // 10 MB
};
```

Phương thức `BunHttpAdapter`: `addRoute(method, path, handler)`, `use(middleware)`, `listen()` (trả về Bun `Server`), `close()`, `getServer()`. `BunHttpAdapter` không cấu hình TLS gốc; hãy truyền `tls` trực tiếp cho `Bun.serve()` (hoặc kết thúc TLS ở proxy) khi cần.

## File tĩnh

Phục vụ file tĩnh nằm trong core qua `StaticMiddleware` của core (hoặc `app.useStaticAssets()` trên ứng dụng Orbit):

```typescript
import { StaticMiddleware } from '@galaxy-stack/orbit-core';

const app = await OrbitFactory.create(AppModule); // BunFactory là alias
app.useStaticAssets({
  root: './public',
  prefix: '/static',
  maxAge: 86400,
});

// Hoặc dùng middleware trực tiếp:
app.use(new StaticMiddleware({ root: './public', prefix: '/static', maxAge: 86400 }));
```

## Hỗ trợ WebSocket

Với ứng dụng Orbit, đăng ký gateway qua `WebSocketsModule` và lấy handler WebSocket của Bun:

```typescript
import { WebSocketsModule } from '@galaxy-stack/orbit-websockets';

const handlers = WebSocketsModule.getBunWebSocketHandlers();
// truyền handlers cho Bun.serve({ fetch, websocket: handlers })
```

`BunHttpAdapter` không tự cài handler WebSocket; dùng `server.upgrade(request)` từ handler tùy chỉnh nếu bạn tự quản lý server Bun.

## Hiệu suất

`BunHttpAdapter` tận dụng triển khai HTTP được tối ưu của Bun:

- Truy cập bộ nhớ trực tiếp
- Không có lớp tương thích Node.js
- Phân tích yêu cầu hiệu quả
