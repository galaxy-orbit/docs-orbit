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

`ThrottlerModuleOptions`: `{ ttl (seconds), limit, storage?, errorMessage?, ignoreUserAgents? (RegExp[]), skipIf? ((context) => boolean), getTracker? ((req) => string) }`.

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

`@Throttle(limit, ttl)` or `@Throttle({ limit, ttl })` — applies to a method or an entire controller (method overrides class; class overrides module defaults). `@SkipThrottle(skip = true)` disables throttling for the method/controller. Only one limit/ttl pair is supported — multiple decorators overwrite each other.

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

## Multiple Limits — not implemented

Named/multiple throttlers are **not supported**: `throttlers: [...]`, a `@Throttle({ keyGenerator })` option, and function-valued `limit`/`ttl` are not part of this package (`ThrottleOptions` is `{ limit?, ttl? }`). The supported model is one module-wide `{ limit, ttl }` with per-route `@Throttle` overrides, plus module-level `getTracker`/`skipIf` or a `ThrottlerGuard` subclass overriding `generateKey`. For multiple tiers, write a custom guard or combine storages.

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

`ThrottlerRedisStorage` implements `ThrottlerStorage` (`increment(key, ttl)`, `get(key)`, `reset(key)`) over Bun's native TCP with an incremental RESP2 parser (safe under fragmented/coalesced reads), `AUTH`/`SELECT` on connect and a per-command timeout. Options: `{ host?, port?, password?, db?, keyPrefix? (default 'throttler:'), url? ('redis://[:password@]host:port[/db]'), commandTimeoutMs? (default 5000) }`; explicit fields win over `url`. Call `connect()` before use and `disconnect()` on shutdown.

`ThrottlerMemoryStorage` is the default: constructor takes an optional cleanup interval in ms (default 60000, timer `unref`'d), with `cleanup()` and `destroy()` to clear the timer. Both storages return `{ totalHits, expiresAt, isBlocked, timeToExpire }` from `increment`.

::: info Redis live tests
`ThrottlerRedisStorage` is unit-tested against a fake RESP socket (command encoding, URL parsing, incremental parser, timeout). **Live Redis storage tests are not part of the default suite yet** — verify against a real Redis instance before relying on distributed throttling in production.

## Response Headers & Errors

The guard writes rate-limit headers through `context.getResponse()` (`OrbitResponse.header`/`setHeader`, or a plain `response.headers` bag for Nest-style mocks):

- `X-RateLimit-Limit`
- `X-RateLimit-Remaining` (`max(0, limit - hits)`)
- `X-RateLimit-Reset` (Unix seconds)
- `Retry-After` (seconds, on 429)

Core creates an `OrbitResponse` per request and merges its buffered headers into the final `Response`, so these headers appear on real HTTP `200` and `429` responses even without `@Res()` (verified in a real Orbit app: allowed requests show `X-RateLimit-*`; the 429 shows `Retry-After: <seconds>`).

When the limit is exceeded the guard throws `ThrottlerException` — a subclass of core `HttpException` (status 429, `statusCode = 429`, `retryAfter` in seconds) — optionally formatted via `errorMessage` (`string | (context, retryAfter) => string`). Without a filter, the pipeline returns:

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
};
```

See [Rate Limiting guide](/guide/rate-limiting) for usage patterns and the sliding-window alternative in `@galaxy-stack/orbit-security`.
