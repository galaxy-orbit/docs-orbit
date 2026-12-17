# Interceptors

Interceptors wrap the route handler: they can inspect the request before it executes and transform the result (or catch errors) afterwards. Orbit interceptors are **promise-based** — `next.handle()` returns a `Promise`, not an RxJS `Observable`. `NestInterceptor` is an alias of `OrbitInterceptor` (and `GalaxyInterceptor` is a backwards-compatible alias of the same shape).

## Basic Interceptor

```typescript
import { Injectable, type NestInterceptor, type ExecutionContext, type CallHandler } from '@galaxy-stack/orbit-core';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    const now = Date.now();
    const request = context.switchToHttp().getRequest<Request>();

    console.log(`[${request.method}] ${request.url} - Started`);

    const result = await next.handle();

    console.log(`[${request.method}] ${request.url} - ${Date.now() - now}ms`);

    return result;
  }
}
```

## Using Interceptors

### Controller Level

```typescript
import { Controller, UseInterceptors } from '@galaxy-stack/orbit-core';

@Controller('users')
@UseInterceptors(LoggingInterceptor)
export class UserController {}
```

### Method Level

```typescript
@Controller('users')
export class UserController {
  @Get()
  @UseInterceptors(LoggingInterceptor)
  findAll() {
    return [];
  }
}
```

### Global Interceptors

```typescript
// 1. APP_INTERCEPTOR provider (collected from every module, DI-resolved per request)
import { Module, APP_INTERCEPTOR } from '@galaxy-stack/orbit-core';

@Module({
  providers: [{ provide: APP_INTERCEPTOR, useClass: LoggingInterceptor }],
})
export class AppModule {}

// 2. Imperative
const app = await BunFactory.create(AppModule);
app.useGlobalInterceptors(new LoggingInterceptor());
await app.listen(3000);
```

Global interceptors are the outermost layer: `APP_INTERCEPTOR` providers first (collection order), then `useGlobalInterceptors()` instances.

## Response Transformation

```typescript
@Injectable()
export class TransformInterceptor implements NestInterceptor {
  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    const data = await next.handle();

    return {
      success: true,
      data,
      timestamp: new Date().toISOString(),
    };
  }
}
```

Whatever the interceptor returns becomes the handler result and is serialized by the pipeline (a `Response` is passed through unchanged; `null`/`undefined` yields `204`).

## Caching Interceptor

With real caching, use `CacheInterceptor` from `@galaxy-stack/orbit-cache` (needs `CacheService` from `CacheModule.register(...)`):

```typescript
import { Controller, Get, UseInterceptors } from '@galaxy-stack/orbit-core';
import { CacheInterceptor, CacheKey, CacheTTL } from '@galaxy-stack/orbit-cache';

@Controller('users')
@UseInterceptors(CacheInterceptor)
export class UserController {
  @Get()
  @CacheKey('users')
  @CacheTTL(60)
  findAll() {
    return this.usersService.findAll();
  }
}
```

A minimal in-memory example:

```typescript
@Injectable()
export class SimpleCacheInterceptor implements NestInterceptor {
  private cache = new Map<string, { data: any; expiry: number }>();

  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    const request = context.switchToHttp().getRequest<Request>();
    const key = request.url;

    const cached = this.cache.get(key);
    if (cached && cached.expiry > Date.now()) {
      return cached.data;
    }

    const data = await next.handle();
    this.cache.set(key, { data, expiry: Date.now() + 60000 });
    return data;
  }
}
```

## Timeout Interceptor

```typescript
@Injectable()
export class TimeoutInterceptor implements NestInterceptor {
  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    const timeout = new Promise((_, reject) => {
      setTimeout(() => reject(new Error('Request timeout')), 5000);
    });

    return Promise.race([next.handle(), timeout]);
  }
}
```

## Error Mapping Interceptor

```typescript
@Injectable()
export class ErrorMappingInterceptor implements NestInterceptor {
  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    try {
      return await next.handle();
    } catch (error: any) {
      if (error.code === 'P2025') {
        throw new NotFoundException('Resource not found');
      }
      throw error;
    }
  }
}
```

Errors thrown by the handler (or by an interceptor) are caught by the pipeline and passed to matching exception filters; if no filter handles them they fall back to default `HttpException` mapping / `500`.

## Serialization Interceptor

```typescript
@Injectable()
export class ExcludeNullInterceptor implements NestInterceptor {
  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    const data = await next.handle();
    return this.removeNulls(data);
  }

  private removeNulls(obj: any): any {
    if (Array.isArray(obj)) {
      return obj.map((item) => this.removeNulls(item));
    }
    if (obj && typeof obj === 'object') {
      return Object.fromEntries(
        Object.entries(obj)
          .filter(([, v]) => v !== null)
          .map(([k, v]) => [k, this.removeNulls(v)]),
      );
    }
    return obj;
  }
}
```

## Execution Order

1. Global interceptors — before (`APP_INTERCEPTOR` providers, then `useGlobalInterceptors()`)
2. Controller interceptors — before
3. Method interceptors — before
4. **Route handler**
5. Method interceptors — after `await next.handle()`
6. Controller interceptors — after
7. Global interceptors — after

The pipeline builds the chain from `[...global, ...class, ...method]`; the first interceptor is the outermost wrapper.
