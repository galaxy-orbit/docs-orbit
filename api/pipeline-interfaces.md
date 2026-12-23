# Pipeline Interfaces

Interfaces for guards, pipes, interceptors, and exception filters. The canonical contracts live in `@galaxy-stack/orbit-common` and are re-exported from `@galaxy-stack/orbit-core` (importing from either package is equivalent).

## CanActivate (Guards)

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

A guard that returns `false` produces `403 Forbidden`. A guard may also throw an `HttpException` (for example `UnauthorizedException`) — the status of that exception is used.

## PipeTransform (Pipes)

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

The router passes `{ type, data, metatype }` — `metatype` comes from `design:paramtypes` captured by the parameter decorator. Pipes run **per parameter** in order: global pipes (APP_PIPE / `useGlobalPipes`) → controller pipes → method pipes → inline parameter pipes (`@Param('id', ParseIntPipe)`).

## OrbitInterceptor (Interceptors)

Orbit interceptors are promise-based (there is no RxJS `Observable`). `NestInterceptor` is an alias of `OrbitInterceptor`, and `GalaxyInterceptor` is a backwards-compatible alias of the same shape.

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
    console.log(`${context.switchToHttp().getRequest<Request>().method} took ${Date.now() - started}ms`);
    return result;
  }
}
```

Interceptors wrap each other: global → controller → method → handler, and the `await next.handle()` resumes in reverse order (method → controller → global). If an interceptor throws, the error is handled by the exception filters.

## ExceptionFilter (Filters)

```typescript
import type { ExceptionFilter, ArgumentsHost } from '@galaxy-stack/orbit-common';

interface ExceptionFilter<T = any> {
  catch(exception: T, host: ArgumentsHost): any;
}
```

At runtime the pipeline passes its `ExecutionContext` instance (which implements `ArgumentsHost`). Filters are matched with `@Catch(...types)`: `@Catch(HttpException)` only runs for `instanceof HttpException`; `@Catch()` or no `@Catch` catches everything. The first matching filter (global → controller → method) that returns a `Response` or a value wins; `undefined` lets the next filter (or the default error mapping) run.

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

`@galaxy-stack/orbit-common` defines `ArgumentsHost` and `ExecutionContext extends ArgumentsHost`; the core pipeline passes an `ExecutionContextImpl` that implements them:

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

`getArgs()` returns `[request, orbitResponse, next]` and `getResponse()` / `switchToHttp().getResponse()` return the request's `OrbitResponse` controller — whenever a route has enhancers (guards/pipes/interceptors/filters) or the handler declares `@Res()`, an `OrbitResponse` is allocated and passed to the pipeline even when the handler does not declare `@Res()`; a static enhancer-free route takes the fast path (no `ExecutionContext`, no `OrbitResponse`). The handler only receives it as an argument when it declares `@Res()`; guards, interceptors and filters can use `context.getResponse()` to set headers (`setHeader(name, value)` / `header(name, value)`), and those headers are merged into the final `Response` — including 403/401 guard rejections, thrown-exception responses and responses returned by filters. This is how `ThrottlerGuard` emits `X-RateLimit-*` and `Retry-After`. The `@galaxy-stack/orbit-testing` `createMockExecutionContext()` helper produces a compatible mock.

## Pipeline order

```text
Middleware (app.use / NestModule.configure)
  → Guards:      global (APP_GUARD → useGlobalGuards) → controller → method
  → Interceptors: global → controller → method → handler
  → Pipes:       global (APP_PIPE → useGlobalPipes) → controller → method → inline
  → Route handler
  → Exception filters (when anything throws): global → controller → method (@Catch filtered)
```

See [Guards](/guide/guards), [Pipes](/guide/pipes), [Interceptors](/guide/interceptors), and [Exception Filters](/guide/exception-filters).
