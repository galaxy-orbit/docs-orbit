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

`ThrottlerModule.forRoot(options)` (or `forRootAsync({ imports?, useFactory, inject? })`) is global, provides/exports `ThrottlerGuard`, `THROTTLER_GUARD`, `THROTTLER_OPTIONS` and `THROTTLER_STORAGE`. `ThrottlerModuleOptions`: `{ throttlers?, limit?, ttl?, storage?, errorMessage?, ignoreUserAgents?, skipIf?, getTracker?, keyGenerator? }` — either the single-tier shorthand `{ limit, ttl }` or `throttlers: [...]` for named tiers (see [Named / Multiple Limits](#named-multiple-limits)). `ttl` is in seconds. `generateKey(context, tracker, suffix?)` (protected) builds `ClassName-handlerName-tracker` for the default tier and `…-tracker-<tier>` for named tiers.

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

`@Throttle(limit, ttl)` (seconds) or `@Throttle({ limit, ttl, keyGenerator?, getTracker?, skipIf?, ignoreUserAgents? })`; works at class or method level. `@SkipThrottle(skip = true)` skips all tiers, `@SkipThrottle({ short: true })` skips named tiers individually. Method-level `@Throttle` overrides the class-level value; class-level overrides module defaults. `limit` and `ttl` may also be functions resolved per request (see below).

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

`ThrottlerRedisStorage` (not `RedisThrottlerStorage`) accepts `{ host?, port?, password?, db?, keyPrefix?, url?, commandTimeoutMs? }`. It connects lazily on the first command (an explicit `await storage.connect()` still works), coalesces concurrent connects, and has `ping()`. `ThrottlerMemoryStorage` is the default. Both implement `ThrottlerStorage` (`increment(key, ttl)`, `get(key)`, `reset(key)`). Call `storage.disconnect()` (Redis) or `storage.destroy()` (memory) on shutdown to clear timers/sockets.

::: info Redis live tests
`ThrottlerRedisStorage` is unit-tested against a fake RESP socket **and** by a live Redis block in `packages/throttler/src/storage/redis.storage.test.ts`. The live block auto-skips when Redis is unreachable (fast TCP PING gate); it uses `redis://127.0.0.1:6379/15` by default (db 15 reserved, no `FLUSHDB`), overridable with `ORBIT_TEST_REDIS_URL=redis://[:pass@]host:port/db`. Force-skip with `ORBIT_TEST_REDIS=0`, force-enable for AUTH servers with `ORBIT_TEST_REDIS=1`. Verified against a local Redis: the live block runs **23 tests / 98 assertions** and passes (47 tests / 240 assertions combined with the cache live block).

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

## Named / Multiple Limits

`ThrottlerModule.forRoot({ throttlers: [...] })` enforces several tiers at once. Entries require both `limit` and `ttl` (seconds); `name` defaults to `'default'`, must be unique and may only contain letters, digits, `_` and `-` (used in keys and response headers). `throttlers` cannot be combined with top-level `limit`/`ttl`. Tiers are sorted by `ttl` ascending (function-valued `ttl` last) and evaluated in that order, so the tightest window trips first; the request is rejected on the first tier that exceeds its limit.

```typescript
ThrottlerModule.forRoot({
  throttlers: [
    { name: 'short', ttl: 1, limit: 3 },       // 3 req / 1s
    { name: 'medium', ttl: 60, limit: 100 },  // 100 req / 60s
    { name: 'long', ttl: 3600, limit: 1000 }, // 1000 req / hour
  ],
})
```

Per-tier decorator overrides use the named map form of `@Throttle` (class-level and method-level merge per tier, method wins; names not configured in the module are ignored):

```typescript
@Throttle({
  short: { limit: 3, ttl: 1 },
  long: { limit: 10, ttl: 60 },
})
findAll() {}
```

- A flat `@Throttle({ limit, ttl })` / `@Throttle(limit, ttl)` overrides the `default` tier. When the module configures **only** named tiers (no `default`), a flat decorator applies to every tier — include the tier suffix in any custom key (see below) so tiers do not share one counter.
- `@SkipThrottle({ short: true })` skips individual tiers; `@SkipThrottle()` / `@SkipThrottle(false)` targets all tiers.
- `keyGenerator(context, suffix?)` builds the storage key instead of the tracker-based default; `suffix` is `undefined` for the default tier and the tier name otherwise. `getTracker`, `skipIf` and `ignoreUserAgents` can be set per tier, per decorator (decorator > tier > module) and `getTracker` receives `(request, context)`. Every hook is validated: a key/tracker must be a non-empty string.
- `limit` and `ttl` may be functions resolved per request from the execution context (module options, named tiers or `@Throttle`):

```typescript
@Throttle({
  limit: (ctx) => (ctx.getRequest().headers['x-plan'] === 'pro' ? 1000 : 50),
  ttl: async () => 60,
})
search() {}
```

Resolved values are validated at request time (`limit` finite and `>= 0`, `ttl` finite and `> 0` seconds); invalid values throw a descriptive error instead of producing NaN expiries. Module `forRoot` and decorators also validate configuration eagerly (unknown option keys, non-finite/negative values, duplicate names, bad hook types). There is no `blockDuration`, IPv6 subnet prefix or array-form module shorthand.

## Response Headers

On every request the guard writes, through `context.getResponse()` (`OrbitResponse.header`/`setHeader`, or a plain `response.headers` bag for Nest-style mocks):

- `X-RateLimit-Limit` — the effective limit
- `X-RateLimit-Remaining` — `max(0, limit - hits)`
- `X-RateLimit-Reset` — window end in Unix seconds (`ceil(expiresAt / 1000)`)
- `Retry-After` — seconds (`max(1, ceil(timeToExpire / 1000))`), when the request is blocked (429)

With named tiers every header is suffixed with the tier name: `X-RateLimit-Limit-short`, `X-RateLimit-Remaining-short`, `X-RateLimit-Reset-short`, `Retry-After-short`. On a 429 the standard `Retry-After` is always mirrored too. There is no aggregate header; each tier is addressable by its suffix.

Core creates an `OrbitResponse` for every request and merges its buffered headers into the final `Response`, so these headers appear on real HTTP `200` and `429` responses even when the handler does not use `@Res()` (verified: allowed requests show `X-RateLimit-*`; the 429 shows `Retry-After`).

## Error Response

When the limit is exceeded the guard throws `ThrottlerException` (extends core `HttpException`, status 429, carrying `retryAfter` and `throttler`, the name of the tier that rejected the request). The pipeline renders it as:

```json
{
  "statusCode": 429,
  "message": "Too Many Requests"
}
```

`errorMessage` can be a string or a function `(context, retryAfter, detail) => string`, where `detail` is `{ throttler, limit, ttl, key, tracker, totalHits, timeToExpire, retryAfter }`. `error.retryAfter`, `error.throttler` and `exception.toJSON()` (`{ statusCode: 429, message, error: 'Too Many Requests', retryAfter }`) carry the retry delay; the default HTTP error body from the pipeline is only `statusCode` + `message`, while `Retry-After` is already set as a header. Add an exception filter if you want `retryAfter` in the JSON body too.

`ThrottlerGuard` and `@Throttle`/`@SkipThrottle` also apply to GraphQL fields and subscriptions: register `{ provide: APP_GUARD, useExisting: ThrottlerGuard }` or `@UseGuards(ThrottlerGuard)` on a resolver; rate-limit headers are written to the GraphQL HTTP response and rejections carry `extensions: { code: 'TOO_MANY_REQUESTS', statusCode: 429, retryAfter, throttler }`. Every field has its own bucket. See [GraphQL guards and interceptors](/guide/graphql#guards-and-interceptors).

See [@galaxy-stack/orbit-throttler](/packages/throttler), [Caching](/guide/caching), and [Security headers & CORS](/guide/security-headers).
