# CORS & Tiêu đề bảo mật

Cấu hình CORS và tiêu đề bảo mật với core Orbit và `@galaxy-stack/orbit-security`.

## Cấu hình CORS

`CorsMiddleware` nằm trong `@galaxy-stack/orbit-core` (không phải `orbit-security`):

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

// Hoặc: app.enableCors({ origin: ['https://example.com'] });
```

`CorsMiddleware` là fetch-style middleware `use(request, next)`; `app.enableCors(options)` là shortcut. `CorsOptions`: `origin` (string | string[] | boolean | hàm kiểm tra), `methods`, `allowedHeaders`, `exposedHeaders`, `credentials`, `maxAge`, `preflightContinue`, `optionsSuccessStatus`.

## Tiêu đề bảo mật Helmet

Từ core 0.1.11, mọi response của Orbit **mặc định** đã có secure headers (xem phần cuối). `HelmetMiddleware` của `orbit-security` hữu ích khi bạn cần tuỳ biến sâu hoặc dùng ở adapter Node-style. Nó dùng `use(req, res, next)` ghi vào `res.headers` (object thường), không phải middleware fetch-style của `app.use`:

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

`HelmetMiddleware` cũng lấy được qua DI khi import `SecurityModule.forRoot()`; `getHeaders(req?)` trả về object header đã build. Để áp dụng lên mọi response của app Orbit, dùng tùy chọn `security` của `OrbitFactory.create` hoặc `SecurityModule` + middleware tùy chỉnh.

## Tiêu đề riêng lẻ

Không có các middleware riêng `XFrameOptionsMiddleware`/`XContentTypeOptionsMiddleware`/`ReferrerPolicyMiddleware`; hãy cấu hình qua `HelmetOptions` hoặc secure headers của core:

```typescript
const helmet = new HelmetMiddleware({
  frameguard: { action: 'deny' },
  noSniff: true,
  referrerPolicy: { policy: 'strict-origin-when-cross-origin' },
});
```

## Bảo vệ CSRF

`CsrfMiddleware` (không có `CsrfGuard`) dùng `use(req, res, next)` và `generateToken(req, res)`; nó đọc secret từ `req.session` hoặc cookie `_csrf` và token từ `req.body._csrf`/`req.headers['x-csrf-token']`/`req.headers['x-xsrf-token']`/`req.query._csrf`:

```typescript
import { CsrfMiddleware, CsrfException } from '@galaxy-stack/orbit-security';

const csrf = new CsrfMiddleware({
  cookie: {
    name: '_csrf',
    httpOnly: true,
    sameSite: 'strict',
  },
});

// Gắn vào app Orbit dưới dạng middleware fetch-style tùy chỉnh:
app.use(async (request, next) => {
  const req: any = {
    method: request.method,
    headers: Object.fromEntries(request.headers.entries()),
    query: Object.fromEntries(new URL(request.url).searchParams.entries()),
  };
  let token: string | null = null;
  const res: any = { headers: {} };
  await csrf.use(req, res, () => {});
  // Với method bị bảo vệ, CsrfMiddleware ném CsrfException (extends HttpException, statusCode 403) nếu thiếu/sai token.
  return next();
});
```

`CsrfMiddleware.generateToken(req, res)` tạo token để trả về client. Các tùy chọn: `{ cookie?, ignoreMethods?, getToken?, sessionKey? }`; mặc định bỏ qua `GET/HEAD/OPTIONS`. `SecurityModule.forRoot({ csrf }) ` đăng ký sẵn instance `CsrfMiddleware`.

## Tiêu đề giới hạn tốc độ

Không có `RateLimitMiddleware`; dùng `rateLimit(options)` của `orbit-security` (trả về `SlidingWindowRateLimiter` với `createMiddleware()` là middleware fetch-style dùng được với `app.use`):

```typescript
import { rateLimit } from '@galaxy-stack/orbit-security';

app.use(rateLimit({
  windowMs: 15 * 60 * 1000,
  maxRequests: 100,
}).createMiddleware());
```

`RateLimitOptions`: `{ windowMs?, maxRequests?, keyGenerator?, skipFailedRequests?, skipSuccessfulRequests?, message?, statusCode?, headers?, onLimitReached? }`. Middleware trả `Response` 429 JSON và đặt `X-RateLimit-Limit`/`-Remaining`/`-Reset`/`Retry-After`. Với `ThrottlerModule` (`@Throttle`/`@SkipThrottle`), xem [Giới hạn tốc độ](/vi/guide/rate-limiting).

## Secure Headers tích hợp sẵn (mặc định bật)

Từ core 0.1.11, mọi response của Orbit đều có secure headers dạng helmet **mặc định** — không cần import thêm package:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`
- `Strict-Transport-Security: max-age=15552000; includeSubDomains`
- `Referrer-Policy: no-referrer`
- `Cross-Origin-Opener-Policy: same-origin`
- `Cross-Origin-Resource-Policy: same-origin`
- `Origin-Agent-Cluster: ?1`
- `X-Permitted-Cross-Domain-Policies: none`
- `X-DNS-Prefetch-Control: off`
- Xoá `X-Powered-By`

Tắt hoặc tuỳ biến từng header:

```typescript
const app = await OrbitFactory.create(AppModule, {
  security: false,                    // tắt toàn bộ headers mặc định
  // hoặc tuỳ biến:
  // security: { frameguard: 'DENY', hsts: { maxAge: 31536000, preload: true } },
});
```

GraphQL response cũng có headers này mặc định; tắt bằng
`GraphQLModule.forRoot({ secureHeaders: false })`.

> CSRF, rate limiting, làm sạch HTML và API key vẫn là **opt-in** qua
> `SecurityModule.forRoot(...)` và `ThrottlerModule` vì chúng thay đổi hành vi
> request. Hãy bật chúng cho các hệ thống tiếp xúc internet.
