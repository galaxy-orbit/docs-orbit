# Middleware

Middleware chạy trước bộ xử lý route. Middleware của Orbit theo kiểu **fetch**: `(request: Request, next: () => Promise<Response>) => Promise<Response>`, trong đó `request` là Web `Request` gốc và `next()` trả về `Response` cuối cùng. Middleware dạng class cài `NestMiddleware` (`use(request, next)`).

## Tạo Middleware

### Middleware hàm

```typescript
import type { MiddlewareFunction } from '@galaxy-stack/orbit-core';

export const loggerMiddleware: MiddlewareFunction = async (request, next) => {
  console.log(`[${new Date().toISOString()}] ${request.method} ${request.url}`);
  return next();
};
```

### Middleware class

`NestMiddleware` được định nghĩa trong `@galaxy-stack/orbit-common` và cũng có sẵn từ `@galaxy-stack/orbit-core` khi barrel middleware re-export; nếu phiên bản core đang cài chưa re-export, hãy import từ `@galaxy-stack/orbit-common`. Class bất kỳ có `use(request, next)` cũng hoạt động mà không cần cài interface.

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import type { NestMiddleware } from '@galaxy-stack/orbit-common';

@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(request: Request, next: () => Promise<Response>): Promise<Response> {
    console.log(`Yêu cầu: ${request.method} ${request.url}`);
    return next();
  }
}
```

## Áp dụng Middleware

### Middleware toàn cục

```typescript
const app = await BunFactory.create(AppModule);
app.use(loggerMiddleware);
```

`app.use(middleware, { forRoutes, exclude })` nhận mảng mẫu đường dẫn (chuỗi như `'/users/*'`). `app.use()` cũng nhận `CorsMiddleware`, `StaticMiddleware`, middleware class và instance.

### Middleware dựa trên Module

`NestModule`, `MiddlewareConsumer` và `RequestMethod` được export từ `@galaxy-stack/orbit-core`:

```typescript
import { Module, type MiddlewareConsumer, type NestModule } from '@galaxy-stack/orbit-core';

@Module({
  controllers: [UserController],
})
export class UserModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(LoggerMiddleware)
      .forRoutes('/users', '/posts');
  }
}
```

`consumer.apply(...middlewares).forRoutes(...routes)` và `.exclude(...routes)` nhận:

- chuỗi đường dẫn — `'/users'`, `'/users/*'`, `'*'` (thiếu `/` đầu sẽ được chuẩn hóa, nên `'users'` cũng khớp)
- object route `{ path, method }` — `path` được chuẩn hóa tương tự; `method` nhận tên phương thức, mảng, hoặc `RequestMethod.ALL`
- lớp controller — mở rộng thành tiền tố `@Controller()` (`'/users'`), hoặc thành từng đường dẫn route đã trang trí khi controller không có tiền tố (thành `'*'` khi không có cả hai)

### Middleware cho route cụ thể

```typescript
import { Module, RequestMethod, type MiddlewareConsumer, type NestModule } from '@galaxy-stack/orbit-core';

@Module({})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(AuthMiddleware)
      .forRoutes(
        { path: '/users', method: RequestMethod.ALL },
        { path: '/posts', method: RequestMethod.POST },
      );
  }
}
```

### Loại trừ Route

```typescript
consumer
  .apply(AuthMiddleware)
  .exclude(
    { path: '/auth/login', method: RequestMethod.POST },
    { path: '/auth/register', method: RequestMethod.POST },
  )
  .forRoutes('*');
```

`exclude` và `forRoutes` được đánh giá theo pathname và phương thức HTTP trước khi middleware chạy. `exclude` thắng `forRoutes`. Khi đặt `app.setGlobalPrefix(prefix)`, đường dẫn middleware đi theo route đã cấu hình: `getRoutes()` gồm prefix, nên mẫu `forRoutes` khớp path có prefix (vd. `/api/users`), và luật khớp raw/đã bỏ version của [Phiên bản API](/vi/guide/versioning) vẫn áp dụng.

## Thứ tự Middleware

Thứ tự thực thi thực tế cho một yêu cầu:

1. `CorsMiddleware` nếu `OrbitFactory.create(AppModule, { cors: ... })` được cấu hình
2. Middleware cấu hình từ `NestModule.configure()` (theo thứ tự module/provider được biên dịch)
3. Middleware đăng ký bằng `app.use(...)` sau `create()` (theo thứ tự đăng ký)

Mọi middleware chạy trước guard, interceptor, pipe và bộ xử lý route. Trong cùng danh sách, middleware chạy theo thứ tự đăng ký và await `next()`; mã trước `await next()` chạy khi đi vào, mã sau chạy khi đi ra.

```typescript
app.use(requestIdMiddleware);   // Thứ 1 trong app.use()
app.use(timingMiddleware);      // Thứ 2
app.use(loggerMiddleware);      // Thứ 3
```

## Middleware tích hợp

### Middleware CORS

```typescript
import { BunFactory, CorsMiddleware } from '@galaxy-stack/orbit-core';

const app = await BunFactory.create(AppModule);
app.use(new CorsMiddleware({
  origin: ['https://example.com'],
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,
}));
// Shortcut: app.enableCors({ origin: ['https://example.com'] });
```

### Middleware file tĩnh

```typescript
import { StaticMiddleware } from '@galaxy-stack/orbit-core';

app.use(new StaticMiddleware({
  root: './public',
  prefix: '/static',
  maxAge: 86400,
  etag: true,
}));
// Shortcut: app.useStaticAssets({ root: './public', prefix: '/static' });
```

`StaticMiddleware` chỉ xử lý đường dẫn tĩnh khớp và gọi `next()` nếu không khớp.

## Ví dụ Middleware phổ biến

### Middleware xác thực

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import type { NestMiddleware } from '@galaxy-stack/orbit-common';

@Injectable()
export class AuthMiddleware implements NestMiddleware {
  constructor(private authService: AuthService) {}

  async use(request: Request, next: () => Promise<Response>): Promise<Response> {
    const token = request.headers.get('authorization')?.replace('Bearer ', '');

    if (token) {
      try {
        const user = await this.authService.validateToken(token);
        (request as any).user = user;
      } catch {
        // Token không hợp lệ — tiếp tục không có user
      }
    }

    return next();
  }
}
```

### Middleware ID yêu cầu

```typescript
export const requestIdMiddleware: MiddlewareFunction = async (request, next) => {
  const requestId = request.headers.get('x-request-id') || crypto.randomUUID();
  const response = await next();
  const headers = new Headers(response.headers);
  headers.set('x-request-id', requestId);
  return new Response(response.body, { status: response.status, headers });
};
```

### Middleware đo thời gian

```typescript
export const timingMiddleware: MiddlewareFunction = async (request, next) => {
  const start = Date.now();
  const response = await next();
  const headers = new Headers(response.headers);
  headers.set('x-response-time', `${Date.now() - start}ms`);
  return new Response(response.body, { status: response.status, headers });
};
```

(`Response.headers` là immutable, nên sửa header cần clone response như trên, hoặc dùng các helper secure-header của core.)

## Middleware bất đồng bộ

Middleware có thể là bất đồng bộ:

```typescript
export const asyncMiddleware: MiddlewareFunction = async (request, next) => {
  await someAsyncOperation();
  const response = await next();
  await anotherAsyncOperation();
  return response;
};
```

Xem [NestModule và MiddlewareConsumer](/vi/api/module-interfaces) và [api/pipeline-interfaces](/vi/api/pipeline-interfaces).
