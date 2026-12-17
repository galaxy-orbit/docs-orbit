# @galaxy-stack/orbit-security

Security utilities including rate limiting, sanitization, API key management, Helmet security headers, CSRF protection and crypto helpers.

## Installation

```bash
bun add @galaxy-stack/orbit-security
```

## Features

- Sliding-window and token-bucket rate limiting (fetch-style middleware + programmatic API)
- Input sanitization and attack detection (XSS, SQL injection)
- API key management with rotation and scheduling
- Helmet security headers
- CSRF protection
- Web Crypto utilities

## Rate Limiting

### Sliding Window

```typescript
import { rateLimit, SlidingWindowRateLimiter } from '@galaxy-stack/orbit-security';

const limiter = new SlidingWindowRateLimiter({
  windowMs: 60000, // 1 minute window
  maxRequests: 100,
  keyGenerator: (request) => request.headers.get('x-forwarded-for') || 'anonymous',
});

// As fetch-style middleware (works with app.use):
app.use(limiter.createMiddleware());

// Programmatic API:
const allowed = limiter.increment(clientId); // true if under limit
const { limit, current, remaining, resetTime } = limiter.getInfo(clientId);
limiter.reset(clientId);
limiter.destroy(); // stop cleanup timer

// Shorthand factory:
app.use(rateLimit({ windowMs: 60000, maxRequests: 100 }).createMiddleware());
```

`RateLimitOptions`: `windowMs`, `maxRequests`, `keyGenerator`, `skipFailedRequests`, `skipSuccessfulRequests`, `message`, `statusCode` (default 429), `headers`, `onLimitReached`. The middleware adds `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` headers.

`TokenBucketRateLimiter` (or `tokenBucket(options?)`) exposes `consume(key, tokens?)`, `getInfo(key)` and `createMiddleware()`.

### Built-in core rate limiting

Orbit core also ships `@galaxy-stack/orbit-throttler` with route-level `@Throttle()` / `@SkipThrottle()` metadata and a guard. The `@galaxy-stack/orbit-security` limiter is transport-agnostic middleware and does not depend on route metadata.

## Input Sanitization

### Pipes

```typescript
import { SanitizationPipe, XssPipe, SqlInjectionPipe } from '@galaxy-stack/orbit-security';
import { Body, Controller, Get, Post, Query, UsePipes } from '@galaxy-stack/orbit-core';

@Controller()
export class ExampleController {
  @Post()
  @UsePipes(new SanitizationPipe({ maxLength: 2000 }))
  create(@Body() body: CreateDto) {
    return this.service.create(body);
  }

  @Get('search')
  search(@Query('q', new SqlInjectionPipe()) query: string) {
    return this.searchService.search(query);
  }
}
```

`SanitizationPipe` (options: `SanitizerOptions`: `stripHtml?`, `escapeHtml?`, `trimWhitespace?`, `normalizeWhitespace?`, `maxLength?`, `allowedTags?`, `allowedAttributes?`) strips HTML by default and can escape, trim, normalize whitespace and cap `maxLength`. `XssPipe` throws `BadRequestException` (400) on detected XSS payloads, otherwise HTML-escapes the value. `SqlInjectionPipe` throws `BadRequestException` (400) when SQL injection patterns are detected. All three implement `PipeTransform` and can be used inline on a parameter (`@Query('q', new SqlInjectionPipe())`, `@Body('name', new SanitizationPipe())` — parameter decorators take `(data?, ...pipes)`) or via `@UsePipes` (which runs for every parameter, so use it on handlers that take only the value to sanitize, or pass a scope-aware wrapper). A pipe-only `@Body(new SanitizationPipe())` is not supported because the first decorator argument is the field name.

### Sanitization functions

```typescript
import {
  sanitizeHtml,
  sanitizeString,
  sanitizeObject,
  stripHtml,
  escapeHtml,
  unescapeHtml,
  detectXss,
  detectSqlInjection,
} from '@galaxy-stack/orbit-security';

const safe = sanitizeHtml(input, {
  allowedTags: ['p', 'b', 'i', 'u', 'a'],
  allowedAttributes: { a: ['href'] },
});

const clean = sanitizeString('  <b>hello</b>  '); // 'hello'
const cleanObj = sanitizeObject({ name: '<script>x</script>' }); // { name: '' }
detectXss('<script>alert(1)</script>'); // true
detectSqlInjection("' OR 1=1 --"); // true
```

`SanitizerOptions`: `stripHtml`, `escapeHtml`, `trimWhitespace`, `normalizeWhitespace`, `maxLength`, `allowedTags`, `allowedAttributes`.

## API Key Management

```typescript
import { ApiKeyManager, ApiKeyRotationScheduler, createApiKeyManager } from '@galaxy-stack/orbit-security';

const apiKeys = createApiKeyManager({
  prefix: 'bg_',        // default 'bg_'
  length: 32,          // key body length
  expiresIn: 30 * 24 * 60 * 60 * 1000, // ms (0 = never expires)
});

// Generate a new API key — returned once, store only metadata.hash
const { key, metadata } = await apiKeys.generate('My API Key', { scopes: ['read', 'write'] });
console.log('API Key (show once):', key);

// Validate a presented key
const { valid, key: meta, error } = await apiKeys.validate(key);

// Rotate (stores the new key and invalidates the old hash)
const rotated = await apiKeys.rotate(metadata.hash);
const newKey = rotated?.key;

// Other methods: list(), get(hash), revoke(hash), onRotation(callback)
// HTTP guard middleware (reads x-api-key by default):
app.use(apiKeys.createMiddleware('x-api-key'));

// Schedule automatic rotation every 24h
const scheduler = new ApiKeyRotationScheduler(apiKeys);
scheduler.schedule(metadata.hash, 24 * 60 * 60 * 1000);
scheduler.cancel(metadata.hash);
scheduler.cancelAll();
```

## Helmet Middleware

Security headers. `HelmetMiddleware` exposes a Node/adapter-style `use(req, res, next)` that writes headers onto `res.headers`, or obtain it from `SecurityModule.forRoot()` via DI:

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { SecurityModule, HelmetMiddleware } from '@galaxy-stack/orbit-security';

@Module({
  imports: [
    SecurityModule.forRoot({
      helmet: {
        contentSecurityPolicy: {
          directives: {
            'default-src': ["'self'"],
            'script-src': ["'self'", "'unsafe-inline'"],
          },
        },
        frameguard: { action: 'deny' },
        hsts: { maxAge: 31536000, includeSubDomains: true },
      },
    }),
  ],
})
export class AppModule {}

// Direct adapter/Node-style usage:
const helmet = new HelmetMiddleware({ xssFilter: true, noSniff: true });
helmet.use(request, response, next);
```

`HelmetOptions`: `contentSecurityPolicy`, `crossOriginEmbedderPolicy`, `crossOriginOpenerPolicy`, `crossOriginResourcePolicy`, `dnsPrefetchControl`, `frameguard`, `hidePoweredBy`, `hsts`, `ieNoOpen`, `noSniff`, `originAgentCluster`, `permittedCrossDomainPolicies`, `referrerPolicy`, `xssFilter`.

For CORS use core: `app.enableCors({ origin, methods, credentials })` (from `@galaxy-stack/orbit-core`) or the `cors` option on `BunFactory.create()`.

## CSRF Protection

```typescript
import { CsrfMiddleware, CsrfException } from '@galaxy-stack/orbit-security';

// Generate a token for a form (sets the CSRF cookie/secret):
const csrf = new CsrfMiddleware({
  cookie: { name: '_csrf', httpOnly: true, secure: true, sameSite: 'strict', maxAge: 86400 },
  ignoreMethods: ['GET', 'HEAD', 'OPTIONS'],
});

@Get('token')
async getToken(@Req() req: any, @Res() res: any) {
  return { csrfToken: await csrf.generateToken(req, res) };
}

// Validate state-changing requests (checks body._csrf, x-csrf-token, x-xsrf-token or query._csrf):
await csrf.use(req, res, next); // throws CsrfException (extends HttpException, 403) on failure
```

`CsrfException` extends core `HttpException` (status 403), so the pipeline serializes it as a 403 JSON response. `CsrfOptions`: `cookie` (`name`, `path`, `httpOnly`, `secure`, `sameSite`, `maxAge`), `ignoreMethods`, `getToken(req)`, `sessionKey`.

## Crypto Utilities

`CryptoUtils` wraps Web Crypto (all async methods except the synchronous helpers):

```typescript
import { CryptoUtils } from '@galaxy-stack/orbit-security';

const crypto = new CryptoUtils();

const token = await crypto.randomBytes(32);            // hex string
const uuid = await crypto.randomUUID();
const hash = await crypto.hash('data', 'SHA-256');     // 'SHA-1' | 'SHA-256' | 'SHA-384' | 'SHA-512'
const secret = crypto.generateSecret(32);

const signature = await crypto.hmac(key, 'data', 'SHA-256');
const ok = await crypto.verifyHmac(key, 'data', signature, 'SHA-256');
const same = crypto.timingSafeEqual(signature, signature);

const encrypted = await crypto.encrypt('plaintext', key); // { ciphertext, iv }
const decrypted = await crypto.decrypt(encrypted.ciphertext, key, encrypted.iv);

crypto.base64Encode('data');
crypto.base64Decode('ZGF0YQ==');
crypto.base64UrlEncode('data');
crypto.base64UrlDecode('ZGF0YQ');
```

## Module Setup

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { SecurityModule } from '@galaxy-stack/orbit-security';

@Module({
  imports: [
    SecurityModule.forRoot({
      helmet: { noSniff: true }, // or false to skip
      csrf: { cookie: { secure: true } }, // or false to skip
      isGlobal: true,
    }),
  ],
})
export class AppModule {}
```

`SecurityModule.forRoot(options)` / `forRootAsync({ useFactory, inject?, imports?, isGlobal? })` provides `CRYPTO_UTILS` / `CryptoUtils`, `HELMET_MIDDLEWARE` / `HelmetMiddleware` and `CSRF_MIDDLEWARE` / `CsrfMiddleware`.

## Exports

```typescript
export {
  SecurityModule,
  // Rate limiting
  SlidingWindowRateLimiter,
  TokenBucketRateLimiter,
  rateLimit,
  tokenBucket,
  // Sanitization
  SanitizationPipe,
  XssPipe,
  SqlInjectionPipe,
  sanitizeHtml,
  sanitizeString,
  sanitizeObject,
  stripHtml,
  escapeHtml,
  unescapeHtml,
  detectXss,
  detectSqlInjection,
  // API keys
  ApiKeyManager,
  ApiKeyRotationScheduler,
  createApiKeyManager,
  // Middleware & crypto
  HelmetMiddleware,
  CsrfMiddleware,
  CsrfException,
  CryptoUtils,
};
```
