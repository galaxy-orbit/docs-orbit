# @galaxy-stack/orbit-throttler

Fixed-window rate limiting with the `@Throttle` decorator, `ThrottlerGuard` and memory/Redis storage.

## Installation

```bash
bun add @galaxy-stack/orbit-throttler
```

## Setup

```typescript
import { Module, APP_GUARD } from '@galaxy-stack/orbit-core';
import { ThrottlerModule, ThrottlerGuard } from '@galaxy-stack/orbit-throttler';

@Module({
  imports: [
    ThrottlerModule.forRoot({
      ttl: 60,    // seconds
      limit: 100, // requests per ttl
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

`ThrottlerModule.forRoot(options)` / `ThrottlerModule.forRootAsync({ imports?, useFactory, inject? })` is global and provides/exports `THROTTLER_OPTIONS`, `THROTTLER_STORAGE`, `THROTTLER_GUARD` and a configured `ThrottlerGuard` instance (`useExisting: ThrottlerGuard`). `ThrottlerGuard` is `@Injectable()` and injects `THROTTLER_OPTIONS` (`@Optional()`, defaults `limit: 100`, `ttl: 60` when built bare), so `APP_GUARD` with `useClass: ThrottlerGuard` also works — as does `@UseGuards(ThrottlerGuard)` on a controller or handler (it resolves the module's configured instance).

`ThrottlerModuleOptions`: `{ throttlers?, limit?, ttl?, storage?, errorMessage?, ignoreUserAgents? (RegExp[]), skipIf? ((context) => boolean), getTracker? ((req, context?) => string), keyGenerator? ((context, suffix?) => string) }`. Use either the single-tier shorthand `{ limit, ttl }` (ttl in seconds) or `throttlers: [...]` for named tiers.

### Request tracker in Orbit

The default tracker reads, in order: `req.ip` (Node-style request objects), the first (leftmost) address in `x-forwarded-for`, then `x-real-ip`, otherwise `'unknown'`. It handles plain-object `headers` and Web `Headers` (`headers.get(...)`), so it works with Orbit's Web `Request` out of the box — clients with `X-Forwarded-For`/`X-Real-IP` get separate buckets, while requests with neither header share `'unknown'`. For proxies that do not sanitize `X-Forwarded-For`, supply your own tracker:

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

The throttle key is `${ClassName}-${handlerName}-${tracker}` (`generateKey(context, tracker)`, protected). `ignoreUserAgents` reads `user-agent` from both plain headers and `Headers.get`, so it works in Orbit too.

## @Throttle Decorator

```typescript
import { Controller, Get } from '@galaxy-stack/orbit-core';
import { Throttle, SkipThrottle } from '@galaxy-stack/orbit-throttler';

@Controller('api')
export class ApiController {
  @Get('limited')
  @Throttle({ limit: 10, ttl: 60 })
  limitedEndpoint() {
    return { data: 'rate limited' };
  }

  @Get('open')
  @SkipThrottle()
  openEndpoint() {
    return { data: 'no rate limit' };
  }
}
```

`@Throttle(limit, ttl)` or `@Throttle({ limit, ttl, keyGenerator?, getTracker?, skipIf?, ignoreUserAgents? })` — applies to a method or an entire controller (method overrides class; class overrides module defaults). `@SkipThrottle(skip = true)` disables throttling for the method/controller, `@SkipThrottle({ short: true })` disables individual named tiers. Use the named map form for per-tier overrides (see Named / Multiple Limits).

## Controller-Level Throttling

```typescript
@Controller('auth')
@Throttle({ limit: 5, ttl: 60 })
export class AuthController {
  @Post('login')
  login() {}

  @Post('register')
  @Throttle({ limit: 3, ttl: 3600 })
  register() {}
}
```

## Named / Multiple Limits

`ThrottlerModule.forRoot({ throttlers: [{ name?, limit, ttl }, ...] })` enforces several tiers at once. Entries require both `limit` and `ttl` (seconds); `name` defaults to `'default'`, must be unique and match `[A-Za-z0-9_-]+`. `throttlers` cannot be combined with top-level `limit`/`ttl`. Tiers are sorted by `ttl` ascending (function-valued `ttl` last) and evaluated in that order; the request is rejected on the first tier that exceeds its limit, and later tiers are not evaluated for that request.

```typescript
ThrottlerModule.forRoot({
  throttlers: [
    { name: 'short', ttl: 1, limit: 3 },
    { name: 'medium', ttl: 60, limit: 100 },
    { name: 'long', ttl: 3600, limit: 1000 },
  ],
})
```

`@Throttle` accepts a named map to override specific tiers (class + method metadata merge per tier, method wins; unconfigured names are ignored):

```typescript
@Throttle({
  short: { limit: 3, ttl: 1 },
  long: { limit: 10, ttl: 60 },
})
findAll() {}
```

- Flat `@Throttle({ limit, ttl, keyGenerator?, getTracker?, skipIf?, ignoreUserAgents? })` / `@Throttle(limit, ttl)` overrides the `default` tier. On a named-only config (no `default`), it applies to every tier (its `keyGenerator` receives the tier suffix so include it in the key).
- `@SkipThrottle()` / `@SkipThrottle(false)` skips all tiers; `@SkipThrottle({ short: true })` skips named tiers individually.
- `keyGenerator(context, suffix?)` replaces the tracker-based key; `suffix` is `undefined` for the default tier and the tier name otherwise. Default keys stay `<Class>-<handler>-<tracker>` for the default tier and become `<Class>-<handler>-<tracker>-<tier>` for named tiers. `getTracker` receives `(request, context)`. Precedence: decorator > named tier > module. A key/tracker must return a non-empty string or the guard throws.
- `limit` / `ttl` may be functions resolved per request from the context (module options, tiers, `@Throttle`): `(ctx) => number | Promise<number>`. Resolved values are validated at request time (`limit` finite `>= 0`, `ttl` finite `> 0` seconds); invalid values throw a descriptive error.
- Configuration is validated eagerly by `forRoot` and the decorators (unknown keys, non-finite/negative values, duplicate/invalid names, bad hook types, non-RegExp `ignoreUserAgents`). `normalizeThrottlerOptions` is exported for tooling.
- Not included: `blockDuration`, IPv6 subnet prefixes and the array-form module shorthand.

## Storage Options


```typescript
import { ThrottlerRedisStorage } from '@galaxy-stack/orbit-throttler';

const storage = new ThrottlerRedisStorage({
  host: 'localhost',
  port: 6379,
  password: process.env.REDIS_PASSWORD,
  db: 0,
  keyPrefix: 'throttler:',
});
await storage.connect();

ThrottlerModule.forRoot({
  ttl: 60,
  limit: 100,
  storage,
});
```

`ThrottlerRedisStorage` implements `ThrottlerStorage` (`increment(key, ttl)`, `get(key)`, `reset(key)`) over Bun's native TCP with an incremental RESP2 parser (safe under fragmented/coalesced reads), `AUTH`/`SELECT` on connect and a per-command timeout. Options: `{ host?, port?, password?, db?, keyPrefix? (default 'throttler:'), url? ('redis://[:password@]host:port[/db]'), commandTimeoutMs? (default 5000) }`; explicit fields win over `url`. It connects lazily on the first command (an explicit `await connect()` still works), clears the client if `AUTH`/`SELECT` fails, and should be closed with `disconnect()` on shutdown.

`ThrottlerMemoryStorage` is the default: constructor takes an optional cleanup interval in ms (default 60000, timer `unref`'d), with `cleanup()` and `destroy()` to clear the timer. Both storages return `{ totalHits, expiresAt, isBlocked, timeToExpire }` from `increment`.

::: info Redis live tests
`ThrottlerRedisStorage` is unit-tested against a fake RESP socket (command encoding, URL parsing, incremental parser, timeout) **and** by a live Redis block in `packages/throttler/src/storage/redis.storage.test.ts`. The live block skips cleanly when Redis is unreachable (fast TCP PING gate), uses `redis://127.0.0.1:6379/15` by default (db 15 reserved, no `FLUSHDB`, unique per-run prefix), and can be pointed elsewhere with `ORBIT_TEST_REDIS_URL=redis://[:pass@]host:port/db`; `ORBIT_TEST_REDIS=0` force-skips and `ORBIT_TEST_REDIS=1` force-enables for AUTH servers. Verified against a local Redis: the live block runs **23 tests / 98 assertions** and passes (47 tests / 240 assertions combined with the cache live block). `ThrottlerRedisStorage` connects lazily on the first command (an explicit `connect()` still works), coalesces concurrent connects, self-heals a TTL of -1 with `EXPIRE`, and exposes `ping()`.

## Response Headers & Errors

The guard writes rate-limit headers through `context.getResponse()` (`OrbitResponse.header`/`setHeader`, or a plain `response.headers` bag for Nest-style mocks):

- `X-RateLimit-Limit`
- `X-RateLimit-Remaining` (`max(0, limit - hits)`)
- `X-RateLimit-Reset` (Unix seconds)
- `Retry-After` (seconds, on 429)

Named tiers suffix each header with the tier name (`X-RateLimit-Limit-short`, `X-RateLimit-Remaining-short`, `X-RateLimit-Reset-short`, `Retry-After-short`); on a 429 the standard `Retry-After` is mirrored too.

Core creates an `OrbitResponse` per request and merges its buffered headers into the final `Response`, so these headers appear on real HTTP `200` and `429` responses even without `@Res()` (verified in a real Orbit app: allowed requests show `X-RateLimit-*`; the 429 shows `Retry-After: <seconds>`).

When the limit is exceeded the guard throws `ThrottlerException` — a subclass of core `HttpException` (status 429, `statusCode = 429`, `retryAfter` in seconds, `throttler` naming the tier that rejected the request) — optionally formatted via `errorMessage` (`string | (context, retryAfter, detail) => string`, `detail` = `{ throttler, limit, ttl, key, tracker, totalHits, timeToExpire, retryAfter }`). Without a filter, the pipeline returns:

```json
{ "statusCode": 429, "message": "Too Many Requests" }
```

`Retry-After` is already set as a header before the throw. `error.retryAfter` and `exception.toJSON()` (`{ statusCode: 429, message, error: 'Too Many Requests', retryAfter }`) carry the delay; the default HTTP error body has only `statusCode` + `message`. Add a filter if you want `retryAfter` in the JSON body:

```typescript
import { Catch, type ExceptionFilter, type ExecutionContext } from '@galaxy-stack/orbit-core';
import { ThrottlerException } from '@galaxy-stack/orbit-throttler';

@Catch(ThrottlerException)
export class ThrottlerFilter implements ExceptionFilter {
  catch(error: ThrottlerException, host: ExecutionContext) {
    return new Response(
      JSON.stringify({ statusCode: 429, message: error.message, retryAfter: error.retryAfter }),
      { status: 429, headers: { 'Content-Type': 'application/json' } },
    );
  }
}
```

## Exports

```typescript
export {
  ThrottlerModule,
  ThrottlerGuard,
  ThrottlerException,
  ThrottlerMemoryStorage,
  ThrottlerRedisStorage,
  Throttle,
  SkipThrottle,
  normalizeThrottlerOptions,
  THROTTLER_OPTIONS,
  THROTTLER_STORAGE,
  THROTTLER_GUARD,
  type ThrottlerModuleOptions,
  type ThrottlerOptions,
  type ThrottlerStorage,
  type ThrottlerStorageRecord,
  type ThrottlerContext,
  type ThrottlerRequest,
  type ThrottlerRedisOptions,
  type ThrottlerAsyncOptions,
  type ThrottleOptions,
  type ThrottleNamedOptions,
  type SkipThrottleOptions,
  type ThrottlerResolvable,
  type ThrottlerKeyGenerator,
  type ThrottlerGetTracker,
  type ThrottlerSkipIf,
  type ThrottlerLimitDetail,
  type NormalizedThrottlerConfig,
};
```

See [Rate Limiting guide](/guide/rate-limiting) for usage patterns and the sliding-window alternative in `@galaxy-stack/orbit-security`.
