# Rate Limiting

Protect your API from abuse with rate limiting.

## Installation

```bash
bun add @galaxy-stack/orbit-throttler
```

## Global Rate Limiting

`ThrottlerGuard` reads its context through `getRequest()`, `getResponse()`, `getHandler()` and `getClass()` — compatible with core's `ExecutionContext`. `ThrottlerModule.forRoot` registers a configured `ThrottlerGuard` in DI; expose it as a global guard with `APP_GUARD`. `useClass`, `useExisting` and `@UseGuards(ThrottlerGuard)` all work:

```typescript
import { Module, APP_GUARD } from '@galaxy-stack/orbit-core';
import { ThrottlerModule, ThrottlerGuard } from '@galaxy-stack/orbit-throttler';

@Module({
  imports: [
    ThrottlerModule.forRoot({
      ttl: 60,    // seconds
      limit: 100, // 100 requests per window
    }),
  ],
  providers: [
    {
      provide: APP_GUARD,
      useClass: ThrottlerGuard, // or useExisting: ThrottlerGuard
    },
  ],
})
export class AppModule {}
```

`ThrottlerGuard` is `@Injectable()` and injects `THROTTLER_OPTIONS` (optional, with safe defaults `limit: 100`, `ttl: 60` if constructed bare), so `{ provide: APP_GUARD, useClass: ThrottlerGuard }` and `{ provide: APP_GUARD, useExisting: ThrottlerGuard }` both resolve a working guard. `@UseGuards(ThrottlerGuard)` on a controller or handler uses the module's configured instance.

`ThrottlerModule.forRoot(options)` (or `forRootAsync({ imports?, useFactory, inject? })`) is global, provides/exports `ThrottlerGuard`, `THROTTLER_GUARD`, `THROTTLER_OPTIONS` and `THROTTLER_STORAGE`. `ThrottlerModuleOptions`: `{ ttl, limit, storage?, errorMessage?, ignoreUserAgents?, skipIf?, getTracker? }`. `ttl` is in seconds. `generateKey(context, tracker)` (protected) builds `ClassName-handlerName-tracker`.

## Request tracking in Orbit

The default tracker reads, in order: `req.ip` (Node-style request objects), the **first** address in `x-forwarded-for`, then `x-real-ip`, otherwise `'unknown'`. It handles both plain-object `headers` and Web `Headers` (`headers.get(...)`), so it works with Orbit's Web `Request` out of the box — clients sending `X-Forwarded-For`/`X-Real-IP` get separate buckets (verified: `1.1.1.1` and `2.2.2.2` counted independently). Requests without any of those headers still share the `'unknown'` bucket.

If your proxy does not sanitize `X-Forwarded-For`, pass your own tracker:

```typescript
ThrottlerModule.forRoot({
  ttl: 60,
  limit: 100,
  getTracker: (request: Request) =>
    request.headers.get('x-forwarded-for')?.split(',')[0]?.trim()
    ?? request.headers.get('x-real-ip')
    ?? 'anonymous',
})
```

`getTracker` is an option, not a protected method to override. `generateKey(context, tracker)` is protected and builds `ClassName-handlerName-tracker`.

## Route-Specific Limits

```typescript
import { Controller, Get } from '@galaxy-stack/orbit-core';
import { Throttle, SkipThrottle } from '@galaxy-stack/orbit-throttler';

@Controller('users')
export class UserController {
  @Get()
  @Throttle({ limit: 10, ttl: 60 }) // 10 requests/minute
  findAll() {
    return [];
  }

  @Get('public')
  @SkipThrottle() // No rate limit
  publicEndpoint() {
    return { public: true };
  }
}
```

`@Throttle(limit, ttl)` (seconds) or `@Throttle({ limit, ttl })`; works at class or method level. `@SkipThrottle(skip = true)`. Method-level `@Throttle` overrides the class-level value; class-level overrides module defaults.

## Controller-Level Limits

```typescript
@Controller('api')
@Throttle({ limit: 50, ttl: 60 })
export class ApiController {
  @Get('fast')
  @Throttle({ limit: 100, ttl: 60 }) // Override
  fastEndpoint() {
    return {};
  }
}
```

## Custom Storage

### Redis Storage

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ThrottlerModule, ThrottlerRedisStorage } from '@galaxy-stack/orbit-throttler';

const storage = new ThrottlerRedisStorage({
  host: 'localhost',
  port: 6379,
  keyPrefix: 'throttler:',
});
await storage.connect();

@Module({
  imports: [
    ThrottlerModule.forRoot({
      ttl: 60,
      limit: 100,
      storage,
    }),
  ],
})
export class AppModule {}
```

`ThrottlerRedisStorage` (not `RedisThrottlerStorage`) accepts `{ host?, port?, password?, db?, keyPrefix?, url?, commandTimeoutMs? }` and must call `connect()` before use; `ThrottlerMemoryStorage` is the default. Both implement `ThrottlerStorage` (`increment(key, ttl)`, `get(key)`, `reset(key)`). Call `storage.disconnect()` (Redis) or `storage.destroy()` (memory) on shutdown to clear timers/sockets.

::: info Redis live tests
`ThrottlerRedisStorage` is unit-tested against a fake RESP socket; live Redis storage tests are not part of the default suite yet. Verify against a real Redis instance before relying on distributed throttling in production.

## Sliding Window Algorithm

`@galaxy-stack/orbit-throttler` uses a fixed window per `ttl`. For a more precise sliding window, use `SlidingWindowRateLimiter` from `@galaxy-stack/orbit-security`:

```typescript
import { SlidingWindowRateLimiter } from '@galaxy-stack/orbit-security';

const limiter = new SlidingWindowRateLimiter({
  windowMs: 60000,  // 1 minute window
  maxRequests: 100, // 100 requests per window
});

// Synchronous check
const allowed = limiter.increment(clientId);
const info = limiter.getInfo(clientId); // { limit, current, remaining, resetTime }
```

`SlidingWindowRateLimiter` has `increment(key)`, `getInfo(key)`, `reset(key)`, `destroy()`, `createMiddleware()` (fetch-style middleware returning a 429 `Response`). `TokenBucketRateLimiter` is similar with `consume(key, tokens?)`. These classes have no `bucketCount` constructor option; call `limiter.destroy()` on shutdown to clear the timer.

## Multiple Rate Limits

Named/multiple throttlers are **not implemented**: `throttlers: [...]`, a `@Throttle({ keyGenerator })` option, and function-valued `limit`/`ttl` are not supported. `@Throttle` takes a single `limit`/`ttl` pair (`ThrottleOptions` is `{ limit?, ttl? }`); applying several `@Throttle` decorators overwrites metadata in application order — the last applied wins. The supported model is one module-wide `{ limit, ttl }` with per-route `@Throttle` overrides, plus the module-level `getTracker` and `skipIf` options (or a `ThrottlerGuard` subclass overriding `generateKey`). For multiple tiers, write a custom guard or combine storages.

## Response Headers

On every request the guard writes, through `context.getResponse()` (`OrbitResponse.header`/`setHeader`, or a plain `response.headers` bag for Nest-style mocks):

- `X-RateLimit-Limit` — the effective limit
- `X-RateLimit-Remaining` — `max(0, limit - hits)`
- `X-RateLimit-Reset` — window end in Unix seconds
- `Retry-After` — seconds, when the request is blocked (429)

Core creates an `OrbitResponse` for every request and merges its buffered headers into the final `Response`, so these headers appear on real HTTP `200` and `429` responses even when the handler does not use `@Res()` (verified: allowed requests show `X-RateLimit-*`; the 429 shows `Retry-After`).

## Error Response

When the limit is exceeded the guard throws `ThrottlerException` (extends core `HttpException`, status 429, carrying `retryAfter`). The pipeline renders it as:

```json
{
  "statusCode": 429,
  "message": "Too Many Requests"
}
```

`errorMessage` can be a string or a function `(context, retryAfter) => string`. `error.retryAfter` and `exception.toJSON()` (`{ statusCode: 429, message, error: 'Too Many Requests', retryAfter }`) carry the retry delay; the default HTTP error body from the pipeline is only `statusCode` + `message`, while `Retry-After` is already set as a header. Add an exception filter if you want `retryAfter` in the JSON body too.

See [@galaxy-stack/orbit-throttler](/packages/throttler), [Caching](/guide/caching), and [Security headers & CORS](/guide/security-headers).
