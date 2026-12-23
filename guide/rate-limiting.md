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

`ThrottlerModule.forRoot(options)` (or `forRootAsync(...)`) is global, provides/exports `ThrottlerGuard`, `THROTTLER_GUARD`, `THROTTLER_OPTIONS` and `THROTTLER_STORAGE`. `ThrottlerModuleOptions` accepts either the single-tier shorthand `{ limit, ttl }`, the object form `{ throttlers?, limit?, ttl?, blockDuration?, ipv6SubnetPrefix?, storage?, errorMessage?, ignoreUserAgents?, skipIf?, getTracker?, keyGenerator? }`, or the array form `[{ name?, limit, ttl, ... }]` for named tiers (see [Named / Multiple Limits](#named-multiple-limits) and [Array Form and Async Module Options](#array-form-and-async-module-options)). `ttl` and `blockDuration` are in **seconds**. `keyGenerator(context, suffix?)` can replace key generation (`suffix` is `undefined` for the default tier and the tier name otherwise); the protected `generateKey(context, tracker, suffix?)` builds `ClassName-handlerName-tracker` for the default tier and `…-tracker-<tier>` for named tiers.

## Request tracking in Orbit

The default tracker reads, in order: `req.ip` (Node-style request objects), the **first** address in `x-forwarded-for`, then `x-real-ip`, otherwise `'unknown'`. Each resolved address is normalized with `normalizeIp(ip, ipv6SubnetPrefix)` — IPv4 is kept as-is, IPv4-mapped/NAT64 collapse to IPv4, and IPv6 is grouped by subnet (default `/64`; see [IPv6 Subnet Grouping](#ipv6-subnet-grouping)). It handles both plain-object `headers` and Web `Headers` (`headers.get(...)`), so it works with Orbit's Web `Request` out of the box — clients sending `X-Forwarded-For`/`X-Real-IP` get separate buckets (verified: `1.1.1.1` and `2.2.2.2` counted independently). Requests without any of those headers still share the `'unknown'` bucket.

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

`getTracker` is an option, not a protected method to override; a custom tracker receives the raw request (no automatic IP normalization — call `normalizeIp` yourself if you want subnet grouping). `keyGenerator(context, suffix?)` replaces key generation; the protected `generateKey(context, tracker, suffix?)` remains available to subclasses and builds `ClassName-handlerName-tracker` (plus `-<tier>` for named tiers).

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

`@Throttle(limit, ttl)` (seconds) or `@Throttle({ limit, ttl, blockDuration?, keyGenerator?, getTracker?, skipIf?, ignoreUserAgents? })`; works at class or method level. `ttl` and `blockDuration` are in **seconds** (NestJS uses milliseconds). `@SkipThrottle(skip = true)` skips all tiers, `@SkipThrottle({ short: true })` skips named tiers individually. Method-level `@Throttle` overrides the class-level value; class-level overrides module defaults. `limit` and `ttl` may also be functions resolved per request (see below).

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

`ThrottlerRedisStorage` (not `RedisThrottlerStorage`) accepts `{ host?, port?, password?, db?, keyPrefix?, url?, commandTimeoutMs? }`. It connects lazily on the first command (an explicit `await storage.connect()` still works), coalesces concurrent connects, and has `ping()`. `ThrottlerMemoryStorage` is the default. Both implement `ThrottlerStorage` (`increment(key, ttl, limit?, blockDuration?, throttlerName?)`, `get(key)`, `reset(key)`) — the extra `increment` arguments are optional so existing custom storages with the original `(key, ttl)` signature keep working, and the built-in storages use them for `blockDuration`. Call `storage.disconnect()` (Redis) or `storage.destroy()` (memory) on shutdown to clear timers/sockets.

::: info Redis live tests
`ThrottlerRedisStorage` is unit-tested against a fake RESP socket **and** by a live Redis block in `packages/throttler/src/storage/redis.storage.test.ts`. The live block auto-skips when Redis is unreachable (fast TCP PING gate); it uses `redis://127.0.0.1:6379/15` by default (db 15 reserved, no `FLUSHDB`), overridable with `ORBIT_TEST_REDIS_URL=redis://[:pass@]host:port/db`. Force-skip with `ORBIT_TEST_REDIS=0`, force-enable for AUTH servers with `ORBIT_TEST_REDIS=1`. Verified against a local Redis: the live block runs **14 tests / 101 assertions** and passes (26 live tests / 196 assertions combined with the cache live block).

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

Resolved values are validated at request time (`limit` finite and `>= 0`, `ttl` finite and `> 0` seconds); invalid values throw a descriptive error instead of producing NaN expiries. Module `forRoot` and decorators also validate configuration eagerly (unknown option keys, non-finite/negative values, duplicate names, bad hook types).

## Blocking (`blockDuration`)

By default a client that exceeds its limit is rejected for the rest of the current window and starts fresh in the next one. `blockDuration` (seconds) changes that: once a client exceeds `limit`, it stays blocked for `blockDuration` seconds, with `Retry-After` reflecting the remaining block time. It defaults to each tier's `ttl`.

```typescript
ThrottlerModule.forRoot({
  ttl: 60,
  limit: 100,
  blockDuration: 300, // after 100 hits in 60s, block the client for 5 minutes
});
```

- Set it per tier (`throttlers: [{ name: 'short', ttl: 1, limit: 3, blockDuration: 10 }]`), at module level (`blockDuration` applies to every tier, per-tier values win), or per decorator (`@Throttle({ limit: 5, ttl: 60, blockDuration: 120 })`).
- `blockDuration` may be a function resolved per request from the execution context, like `limit`/`ttl`.
- `blockDuration: 0` disables blocking (over-limit requests are still rejected for the current window).
- Storage records carry `timeToBlockExpire` (ms, `0` when not blocked) in addition to `totalHits`, `expiresAt`, `isBlocked` and `timeToExpire`. `ThrottlerMemoryStorage` implements blocking; the guard also honours `isBlocked`/`timeToBlockExpire` from any custom or distributed storage that returns them, and storages that do not implement blocking keep working with `Retry-After` set to the remaining window.

## IPv6 Subnet Grouping

The default tracker normalizes IP addresses the NestJS way: IPv4 addresses are used as-is, IPv4-mapped (`::ffff:192.0.2.1`) and NAT64 addresses collapse to their IPv4 form, and other IPv6 addresses are grouped by subnet with `ipv6SubnetPrefix` bits (default `64`, clamped to `0..128`), e.g. `2001:db8:1:2::/64`. Clients inside the same IPv6 subnet share one rate-limit bucket instead of each address getting its own.

```typescript
ThrottlerModule.forRoot({
  ttl: 60,
  limit: 100,
  ipv6SubnetPrefix: 56, // group by /56 instead of the default /64
});
```

`ipv6SubnetPrefix` can be set at module level or per tier, and is ignored for custom `getTracker` functions (yours receives the raw request). The normalizer is exported as `normalizeIp(ip, prefix?)` for custom trackers.

## Array Form and Async Module Options

`ThrottlerModule.forRoot` also accepts NestJS's array shorthand — a list of tiers:

```typescript
ThrottlerModule.forRoot([
  { name: 'short', ttl: 1, limit: 3, blockDuration: 5 },
  { name: 'medium', ttl: 60, limit: 100 },
  { name: 'long', ttl: 3600, limit: 1000 },
]);
```

`forRootAsync` accepts a factory returning either the object form or the array form, and supports `useFactory`/`inject`, plus `useClass` (a `ThrottlerOptionsFactory` with `createThrottlerOptions()`) and `useExisting`:

```typescript
ThrottlerModule.forRootAsync({
  imports: [ConfigModule],
  useFactory: (config: ConfigService) => [
    { name: 'short', ttl: 1, limit: config.get('SHORT_LIMIT', 5) },
    { ttl: 60, limit: config.get('LIMIT', 100), blockDuration: 120 },
  ],
  inject: [ConfigService],
});
```

In the **array form every option is per tier** — like NestJS, there are no module-level common options in that shape, so set `blockDuration`, `ipv6SubnetPrefix`, `getTracker`, `skipIf`, `ignoreUserAgents` and `keyGenerator` on each tier entry that needs them. Use the object form (or `forRootAsync` returning the object form) when you want shared module-level common options (`storage`, `errorMessage`, `ignoreUserAgents`, `skipIf`, `getTracker`, `keyGenerator`, `ipv6SubnetPrefix`, `blockDuration`).

## Differences from NestJS

Supported NestJS features: array-form module options (`forRoot([...])`), `blockDuration`, IPv6 subnet prefixes (`ipv6SubnetPrefix`), async `forRootAsync` (`useFactory`/`useClass`/`useExisting`), named tiers, function-valued `limit`/`ttl`/`blockDuration`, `keyGenerator`, `getTracker`, `skipIf`, `ignoreUserAgents`, per-tier headers and `Retry-After`.

Genuine semantic gaps to watch when migrating (the CLI warns about them):

| Topic | NestJS | Orbit |
|---|---|---|
| Time units | `ttl` and `blockDuration` in **milliseconds** | `ttl` and `blockDuration` in **seconds** — convert values (e.g. Nest `60000` → Orbit `60`) or use the object form with the Orbit units |
| Key generation | `generateKey(context, tracker, name)` method overridden on a guard subclass | `keyGenerator(context, suffix?)` option (decorator / tier / module); `suffix` is `undefined` for the default tier and the tier name otherwise. `generateKey(context, tracker, suffix?)` still exists as a protected method on `ThrottlerGuard` if you subclass it. Orbit keys are readable (`Class-handler-tracker[-tier]`, not SHA-256-hashed), so existing buckets do not carry over after migration |
| Time helpers | `seconds()`, `minutes()`, `hours()`, `days()`, `weeks()` return milliseconds | not exported — Orbit uses seconds directly (replace `seconds(60)` with `60` and drop the import) |
| Header customization | `setHeaders` boolean option (true = write defaults, false = suppress) | not supported — Orbit always writes the per-tier `X-RateLimit-*` / `Retry-After` headers itself |
| Storage classes | `ThrottlerStorageService` / custom `ThrottlerStorage` | `ThrottlerMemoryStorage` (default) and `ThrottlerRedisStorage`; custom storages implement `increment(key, ttl, limit?, blockDuration?, throttlerName?)`, `get(key)`, `reset(key)` (the extra `increment` arguments are optional, so `(key, ttl)` storages keep working) |
| Error class | `ThrottlerException` | `ThrottlerException` from `@galaxy-stack/orbit-throttler` (subclass of core `HttpException`, 429) |

`ThrottlerGuard` also exposes `getThrottlers()` (normalized tiers), `getStorage()`, `reset(key)` (clear one bucket) and `getIpv6SubnetPrefix()` for diagnostics. `normalizeIp(ip, ipv6SubnetPrefix?)` and `DEFAULT_IPV6_SUBNET_PREFIX` (`64`) are exported for custom trackers.

## Response Headers

On every request the guard writes, through `context.getResponse()` (`OrbitResponse.header`/`setHeader`, or a plain `response.headers` bag for Nest-style mocks):

- `X-RateLimit-Limit` — the effective limit
- `X-RateLimit-Remaining` — `max(0, limit - hits)`
- `X-RateLimit-Reset` — Unix seconds when the current window (or active block) resets (`ceil(max(windowEnd, blockEnd) / 1000)`)
- `Retry-After` — seconds remaining on a 429 (`max(1, ceil(remaining / 1000))`); while a block is active this is the block's remaining time, otherwise the remaining window (storages without block info)

With named tiers every `X-RateLimit-*` header is suffixed with the tier name: `X-RateLimit-Limit-short`, `X-RateLimit-Remaining-short`, `X-RateLimit-Reset-short`, and on a 429 `Retry-After-short` is written alongside the standard unsuffixed `Retry-After`. Headers are written before the exception is thrown, including the tier that rejected the request. There is no aggregate header; each tier is addressable by its suffix.

Because the route carries `ThrottlerGuard` (an enhancer), core allocates an `OrbitResponse` for it even without `@Res()` and merges its buffered headers into the final `Response`, so these headers appear on real HTTP `200` and `429` responses even when the handler does not use `@Res()` (verified: allowed requests show `X-RateLimit-*`; the 429 shows `Retry-After`).

## Error Response

When the limit is exceeded the guard throws `ThrottlerException` (extends core `HttpException`, status 429, `statusCode = 429`, carrying `retryAfter` in seconds, `throttler` — the name of the tier that rejected the request — plus `blocked` and `timeToBlockExpire` in ms when the rejection came from an active block). The pipeline renders it as:

```json
{
  "statusCode": 429,
  "message": "Too Many Requests"
}
```

`errorMessage` can be a string or a function `(context, retryAfter, detail) => string`, where `detail` is `{ throttler, limit, ttl, key, tracker, totalHits, timeToExpire, retryAfter }`. `error.retryAfter`, `error.throttler` and `exception.toJSON()` (`{ statusCode: 429, message, error: 'Too Many Requests', retryAfter }`) carry the retry delay; the default HTTP error body from the pipeline is only `statusCode` + `message`, while `Retry-After` is already set as a header. Add an exception filter if you want `retryAfter` in the JSON body too.

`ThrottlerGuard` and `@Throttle`/`@SkipThrottle` also apply to GraphQL fields and subscriptions: register `{ provide: APP_GUARD, useExisting: ThrottlerGuard }` or `@UseGuards(ThrottlerGuard)` on a resolver; rate-limit headers are written to the GraphQL HTTP response and rejections carry `extensions: { code: 'TOO_MANY_REQUESTS', statusCode: 429, retryAfter, throttler }`. Every field has its own bucket. See [GraphQL guards and interceptors](/guide/graphql#guards-and-interceptors).

See [@galaxy-stack/orbit-throttler](/packages/throttler), [Caching](/guide/caching), and [Security headers & CORS](/guide/security-headers).
