# Interface Pipeline

Interface cho guard, pipe, interceptor và bộ lọc ngoại lệ. Các hợp đồng chuẩn nằm trong `@galaxy-stack/orbit-common` và được `@galaxy-stack/orbit-core` re-export (import từ gói nào cũng tương đương).

## CanActivate (Guard)

```typescript
import type { CanActivate, ExecutionContext } from '@galaxy-stack/orbit-core';

interface CanActivate {
  canActivate(context: ExecutionContext): boolean | Promise<boolean>;
}

@Injectable()
export class AuthGuard implements CanActivate {
  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest<Request>();
    return Boolean(request.headers.get('authorization'));
  }
}
```

Guard trả `false` tạo ra `403 Forbidden`. Guard cũng có thể ném `HttpException` (ví dụ `UnauthorizedException`) — status của ngoại lệ đó được dùng.

## PipeTransform (Pipe)

```typescript
import type { PipeTransform, ArgumentMetadata } from '@galaxy-stack/orbit-core';

interface PipeTransform<T = any, R = any> {
  transform(value: T, metadata: ArgumentMetadata): R | Promise<R>;
}

interface ArgumentMetadata {
  type: 'body' | 'query' | 'param' | 'custom';
  metatype?: Type<any>;
  data?: string;
}
```

Router truyền `{ type, data, metatype }` — `metatype` lấy từ `design:paramtypes` được decorator tham số bắt lại. Pipe chạy **theo từng tham số** theo thứ tự: pipe toàn cục (APP_PIPE / `useGlobalPipes`) → pipe controller → pipe phương thức → pipe inline trên tham số (`@Param('id', ParseIntPipe)`).

## OrbitInterceptor (Interceptor)

Interceptor của Orbit dùng Promise (không có `Observable` của RxJS). `NestInterceptor` là alias của `OrbitInterceptor`, và `GalaxyInterceptor` là alias tương thích ngược của cùng dạng.

```typescript
import type { OrbitInterceptor, ExecutionContext, CallHandler } from '@galaxy-stack/orbit-core';

interface OrbitInterceptor<T = any, R = any> {
  intercept(context: ExecutionContext, next: CallHandler<T>): Promise<R> | R;
}

interface CallHandler<T = any> {
  handle(): Promise<T>;
}

@Injectable()
export class LoggingInterceptor implements OrbitInterceptor {
  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    const started = Date.now();
    const result = await next.handle();
    console.log(`${context.switchToHttp().getRequest<Request>().method} mất ${Date.now() - started}ms`);
    return result;
  }
}
```

Interceptor bọc nhau: toàn cục → controller → phương thức → handler, và phần sau `await next.handle()` chạy theo thứ tự ngược lại (phương thức → controller → toàn cục). Nếu interceptor ném lỗi, bộ lọc ngoại lệ sẽ xử lý.

## ExceptionFilter (Bộ lọc ngoại lệ)

```typescript
import type { ExceptionFilter, ArgumentsHost } from '@galaxy-stack/orbit-common';

interface ExceptionFilter<T = any> {
  catch(exception: T, host: ArgumentsHost): any;
}
```

Khi chạy, pipeline truyền instance `ExecutionContext` của nó (cài `ArgumentsHost`). Bộ lọc được khớp bằng `@Catch(...types)`: `@Catch(HttpException)` chỉ chạy cho `instanceof HttpException`; `@Catch()` hoặc không có `@Catch` bắt mọi lỗi. Bộ lọc khớp đầu tiên (toàn cục → controller → phương thức) trả về `Response` hoặc giá trị sẽ thắng; trả `undefined` để bộ lọc kế tiếp (hoặc ánh xạ lỗi mặc định) chạy.

```typescript
import { Catch, HttpException, type ExceptionFilter, type ArgumentsHost } from '@galaxy-stack/orbit-core';

@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const request = host.switchToHttp().getRequest<Request>();
    const status = exception.getStatus();

    return new Response(
      JSON.stringify({ statusCode: status, message: exception.message, path: new URL(request.url).pathname }),
      { status, headers: { 'Content-Type': 'application/json' } },
    );
  }
}
```

## ExecutionContext

`@galaxy-stack/orbit-common` định nghĩa `ArgumentsHost` và `ExecutionContext extends ArgumentsHost`; pipeline của core truyền một `ExecutionContextImpl` cài cả hai:

```typescript
interface ExecutionContext extends ArgumentsHost {
  getRequest<T = any>(): T;
  getResponse<T = any>(): T;
  getHandler(): Function;
  getClass<T = any>(): Type<T>;
  switchToHttp(): HttpArgumentsHost;
}

interface ArgumentsHost {
  getArgs<T extends any[] = any[]>(): T;
  getArgByIndex<T = any>(index: number): T;
  getType<T extends string = string>(): T; // 'http'
  switchToHttp(): HttpArgumentsHost;
  switchToRpc?(): RpcArgumentsHost;
  switchToWs?(): WsArgumentsHost;
}

interface HttpArgumentsHost {
  getRequest<T = any>(): T;
  getResponse<T = any>(): T;
  getNext<T = any>(): T;
}
```

`getArgs()` trả về `[request, orbitResponse, next]` và `getResponse()` / `switchToHttp().getResponse()` trả về controller `OrbitResponse` của request — khi route có enhancer (guard/pipe/interceptor/filter) hoặc handler khai `@Res()`, một `OrbitResponse` được cấp và truyền vào pipeline kể cả khi handler không khai `@Res()`; route tĩnh không enhancer đi fast path (không `ExecutionContext`, không `OrbitResponse`). Handler chỉ nhận nó làm tham số khi khai `@Res()`; guard, interceptor và filter có thể dùng `context.getResponse()` để đặt header (`setHeader(name, value)` / `header(name, value)`), và các header đó được gộp vào `Response` cuối — kể cả phản hồi từ chối của guard 403/401, phản hồi lỗi ném ra và phản hồi do filter trả về. Đây là cách `ThrottlerGuard` phát `X-RateLimit-*` và `Retry-After`. Helper `createMockExecutionContext()` của `@galaxy-stack/orbit-testing` tạo mock tương thích.

## Thứ tự pipeline

```text
Middleware (app.use / NestModule.configure)
  → Guard:      toàn cục (APP_GUARD → useGlobalGuards) → controller → phương thức
  → Interceptor: toàn cục → controller → phương thức → handler
  → Pipe:       toàn cục (APP_PIPE → useGlobalPipes) → controller → phương thức → inline
  → Handler route
  → Bộ lọc ngoại lệ (khi có lỗi): toàn cục → controller → phương thức (lọc theo @Catch)
```

Xem thêm [Guard](/vi/guide/guards), [Pipe](/vi/guide/pipes), [Interceptor](/vi/guide/interceptors) và [Bộ lọc ngoại lệ](/vi/guide/exception-filters).
