# CORS & Security Headers

Configure CORS and security headers with core Orbit and `@galaxy-stack/orbit-security`.

## CORS Configuration

`CorsMiddleware` lives in `@galaxy-stack/orbit-core` (not `orbit-security`):

```typescript
import { BunFactory, CorsMiddleware } from '@galaxy-stack/orbit-core';

const app = await BunFactory.create(AppModule);

app.use(new CorsMiddleware({
  origin: ['https://example.com', 'https://app.example.com'],
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,
  maxAge: 86400,
}));

// Or: app.enableCors({ origin: ['https://example.com'] });
```

`CorsMiddleware` is fetch-style middleware `use(request, next)`; `app.enableCors(options)` is a shortcut. `CorsOptions`: `origin` (string | string[] | boolean | predicate), `methods`, `allowedHeaders`, `exposedHeaders`, `credentials`, `maxAge`, `preflightContinue`, `optionsSuccessStatus`.

## Helmet Security Headers

Since core 0.1.11, every Orbit response carries secure headers **by default** (see the last section). `HelmetMiddleware` from `orbit-security` is useful for deeper customization or a Node-style adapter. It uses `use(req, res, next)` writing into `res.headers` (a plain object) and is not fetch-style middleware for `app.use`:

```typescript
import { HelmetMiddleware } from '@galaxy-stack/orbit-security';

const helmet = new HelmetMiddleware({
  contentSecurityPolicy: {
    directives: {
      'default-src': ["'self'"],
      'script-src': ["'self'", "'unsafe-inline'"],
      'style-src': ["'self'", "'unsafe-inline'"],
      'img-src': ["'self'", 'data:', 'https:'],
    },
  },
  xssFilter: true,
  noSniff: true,
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
  },
});

const headers = helmet.getHeaders(); // { 'Content-Security-Policy': "...", ... }
```

`HelmetMiddleware` is also available via DI when importing `SecurityModule.forRoot()`; `getHeaders(req?)` returns the built header object. To apply it to every response of an Orbit app, use the `security` option of `OrbitFactory.create` or `SecurityModule` plus custom middleware.

## Individual Headers

There are no separate `XFrameOptionsMiddleware`/`XContentTypeOptionsMiddleware`/`ReferrerPolicyMiddleware` classes; configure them through `HelmetOptions` or the core secure headers:

```typescript
const helmet = new HelmetMiddleware({
  frameguard: { action: 'deny' },
  noSniff: true,
  referrerPolicy: { policy: 'strict-origin-when-cross-origin' },
});
```

## CSRF Protection

`CsrfMiddleware` (there is no `CsrfGuard`) uses `use(req, res, next)` and `generateToken(req, res)`; it reads the secret from `req.session` or the `_csrf` cookie and the token from `req.body._csrf`/`req.headers['x-csrf-token']`/`req.headers['x-xsrf-token']`/`req.query._csrf`:

```typescript
import { CsrfMiddleware, CsrfException } from '@galaxy-stack/orbit-security';

const csrf = new CsrfMiddleware({
  cookie: {
    name: '_csrf',
    httpOnly: true,
    sameSite: 'strict',
  },
});

// Wrap into fetch-style middleware for an Orbit app:
app.use(async (request, next) => {
  const req: any = {
    method: request.method,
    headers: Object.fromEntries(request.headers.entries()),
    query: Object.fromEntries(new URL(request.url).searchParams.entries()),
  };
  let token: string | null = null;
  const res: any = { headers: {} };
  await csrf.use(req, res, () => {});
  // Protected methods throw CsrfException (extends HttpException, 403) when token is missing/invalid.
  return next();
});
```

`CsrfMiddleware.generateToken(req, res)` creates a token to hand to the client. Options: `{ cookie?, ignoreMethods?, getToken?, sessionKey? }`; `GET/HEAD/OPTIONS` are ignored by default. `SecurityModule.forRoot({ csrf })` registers a `CsrfMiddleware` instance.

## Rate Limiting Headers

There is no `RateLimitMiddleware`; use `rateLimit(options)` from `orbit-security` (returns a `SlidingWindowRateLimiter` whose `createMiddleware()` is fetch-style middleware usable with `app.use`):

```typescript
import { rateLimit } from '@galaxy-stack/orbit-security';

app.use(rateLimit({
  windowMs: 15 * 60 * 1000,
  maxRequests: 100,
}).createMiddleware());
```

`RateLimitOptions`: `{ windowMs?, maxRequests?, keyGenerator?, skipFailedRequests?, skipSuccessfulRequests?, message?, statusCode?, headers?, onLimitReached? }`. The middleware returns a 429 JSON `Response` and sets `X-RateLimit-Limit`/`-Remaining`/`-Reset`/`Retry-After`. For route-level limits (`@Throttle`/`@SkipThrottle`), see [Rate Limiting](/guide/rate-limiting).

## Built-in Secure Headers (enabled by default)

Since core 0.1.11, every Orbit response carries helmet-style secure headers **by default** — no extra package import needed:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`
- `Strict-Transport-Security: max-age=15552000; includeSubDomains`
- `Referrer-Policy: no-referrer`
- `Cross-Origin-Opener-Policy: same-origin`
- `Cross-Origin-Resource-Policy: same-origin`
- `Origin-Agent-Cluster: ?1`
- `X-Permitted-Cross-Domain-Policies: none`
- `X-DNS-Prefetch-Control: off`
- `X-Powered-By` removed

Opt out or customize per header:

```typescript
const app = await OrbitFactory.create(AppModule, {
  security: false,                    // disable all built-in headers
  // or customize:
  // security: { frameguard: 'DENY', hsts: { maxAge: 31536000, preload: true } },
});
```

GraphQL responses carry the same headers by default; disable with
`GraphQLModule.forRoot({ secureHeaders: false })`.

> CSRF, rate limiting, input sanitization, and API keys remain **opt-in** via
> `SecurityModule.forRoot(...)` and `ThrottlerModule` because they change
> request semantics and throughput. Enable them explicitly for internet-facing
> deployments.
