# @galaxy-stack/orbit-security

Tiện ích bảo mật bao gồm giới hạn tốc độ, làm sạch dữ liệu, quản lý khóa API, header bảo mật Helmet, bảo vệ CSRF và helper mã hóa.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-security
```

## Tính năng

- Giới hạn tốc độ sliding-window và token-bucket (middleware kiểu fetch + API lập trình)
- Làm sạch và phát hiện tấn công đầu vào (XSS, SQL injection)
- Quản lý khóa API với xoay vòng và lên lịch
- Header bảo mật Helmet
- Bảo vệ CSRF
- Tiện ích Web Crypto

## Giới hạn tốc độ

### Sliding Window

```typescript
import { rateLimit, SlidingWindowRateLimiter } from '@galaxy-stack/orbit-security';

const limiter = new SlidingWindowRateLimiter({
  windowMs: 60000, // cửa sổ 1 phút
  maxRequests: 100,
  keyGenerator: (request) => request.headers.get('x-forwarded-for') || 'anonymous',
});

// Dạng middleware kiểu fetch (dùng được với app.use):
app.use(limiter.createMiddleware());

// API lập trình:
const allowed = limiter.increment(clientId); // true nếu chưa vượt giới hạn
const { limit, current, remaining, resetTime } = limiter.getInfo(clientId);
limiter.reset(clientId);
limiter.destroy(); // dừng timer dọn dẹp

// Factory rút gọn:
app.use(rateLimit({ windowMs: 60000, maxRequests: 100 }).createMiddleware());
```

`RateLimitOptions`: `windowMs`, `maxRequests`, `keyGenerator`, `skipFailedRequests`, `skipSuccessfulRequests`, `message`, `statusCode` (mặc định 429), `headers`, `onLimitReached`. Middleware thêm header `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.

`TokenBucketRateLimiter` (hoặc `tokenBucket(options?)`) có `consume(key, tokens?)`, `getInfo(key)` và `createMiddleware()`.

### Giới hạn tốc độ tích hợp trong core

Orbit core còn có `@galaxy-stack/orbit-throttler` với metadata theo route `@Throttle()` / `@SkipThrottle()` và guard. Limiter của `@galaxy-stack/orbit-security` là middleware độc lập với transport và không phụ thuộc metadata route.

## Làm sạch dữ liệu đầu vào

### Pipe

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

`SanitizationPipe` (tùy chọn: `SanitizerOptions`: `stripHtml?`, `escapeHtml?`, `trimWhitespace?`, `normalizeWhitespace?`, `maxLength?`, `allowedTags?`, `allowedAttributes?`) mặc định loại bỏ HTML và có thể escape, trim, chuẩn hóa khoảng trắng và giới hạn `maxLength`. `XssPipe` ném `BadRequestException` (400) khi phát hiện payload XSS, ngược lại HTML-escape giá trị. `SqlInjectionPipe` ném `BadRequestException` (400) khi phát hiện mẫu SQL injection. Cả ba đều implement `PipeTransform` và dùng inline trên tham số (`@Query('q', new SqlInjectionPipe())`, `@Body('name', new SanitizationPipe())` — decorator tham số nhận `(data?, ...pipes)`) hoặc qua `@UsePipes` (chạy cho mọi tham số, nên dùng với handler chỉ nhận giá trị cần làm sạch, hoặc bọc thêm kiểm tra scope). Dạng chỉ truyền pipe `@Body(new SanitizationPipe())` không được hỗ trợ vì đối số đầu của decorator là tên trường.

### Hàm làm sạch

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

## Quản lý khóa API

```typescript
import { ApiKeyManager, ApiKeyRotationScheduler, createApiKeyManager } from '@galaxy-stack/orbit-security';

const apiKeys = createApiKeyManager({
  prefix: 'bg_',        // mặc định 'bg_'
  length: 32,          // độ dài phần thân khóa
  expiresIn: 30 * 24 * 60 * 60 * 1000, // ms (0 = không hết hạn)
});

// Tạo khóa API mới — trả về một lần, chỉ lưu metadata.hash
const { key, metadata } = await apiKeys.generate('Khóa API của tôi', { scopes: ['read', 'write'] });
console.log('API Key (hiện một lần):', key);

// Xác thực khóa được gửi lên
const { valid, key: meta, error } = await apiKeys.validate(key);

// Xoay vòng (lưu khóa mới và vô hiệu hóa hash cũ)
const rotated = await apiKeys.rotate(metadata.hash);
const newKey = rotated?.key;

// Phương thức khác: list(), get(hash), revoke(hash), onRotation(callback)
// Middleware guard HTTP (mặc định đọc x-api-key):
app.use(apiKeys.createMiddleware('x-api-key'));

// Lên lịch xoay vòng tự động mỗi 24h
const scheduler = new ApiKeyRotationScheduler(apiKeys);
scheduler.schedule(metadata.hash, 24 * 60 * 60 * 1000);
scheduler.cancel(metadata.hash);
scheduler.cancelAll();
```

## Helmet Middleware

Header bảo mật. `HelmetMiddleware` cung cấp `use(req, res, next)` kiểu Node/adapter ghi header vào `res.headers`, hoặc lấy qua DI từ `SecurityModule.forRoot()`:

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

// Dùng trực tiếp kiểu adapter/Node:
const helmet = new HelmetMiddleware({ xssFilter: true, noSniff: true });
helmet.use(request, response, next);
```

`HelmetOptions`: `contentSecurityPolicy`, `crossOriginEmbedderPolicy`, `crossOriginOpenerPolicy`, `crossOriginResourcePolicy`, `dnsPrefetchControl`, `frameguard`, `hidePoweredBy`, `hsts`, `ieNoOpen`, `noSniff`, `originAgentCluster`, `permittedCrossDomainPolicies`, `referrerPolicy`, `xssFilter`.

Với CORS, dùng core: `app.enableCors({ origin, methods, credentials })` (từ `@galaxy-stack/orbit-core`) hoặc tùy chọn `cors` khi gọi `BunFactory.create()`.

## Bảo vệ CSRF

```typescript
import { CsrfMiddleware, CsrfException } from '@galaxy-stack/orbit-security';

// Tạo token cho form (đặt cookie/secret CSRF):
const csrf = new CsrfMiddleware({
  cookie: { name: '_csrf', httpOnly: true, secure: true, sameSite: 'strict', maxAge: 86400 },
  ignoreMethods: ['GET', 'HEAD', 'OPTIONS'],
});

@Get('token')
async getToken(@Req() req: any, @Res() res: any) {
  return { csrfToken: await csrf.generateToken(req, res) };
}

// Xác thực request thay đổi trạng thái (kiểm tra body._csrf, x-csrf-token, x-xsrf-token hoặc query._csrf):
await csrf.use(req, res, next); // ném CsrfException (extends HttpException, 403) khi thất bại
```

`CsrfException` kế thừa `HttpException` của core (status 403), nên pipeline serialize thành response JSON 403. `CsrfOptions`: `cookie` (`name`, `path`, `httpOnly`, `secure`, `sameSite`, `maxAge`), `ignoreMethods`, `getToken(req)`, `sessionKey`.

## Tiện ích mã hóa

`CryptoUtils` bọc Web Crypto (mọi phương thức async trừ các helper đồng bộ):

```typescript
import { CryptoUtils } from '@galaxy-stack/orbit-security';

const crypto = new CryptoUtils();

const token = await crypto.randomBytes(32);            // chuỗi hex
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
crypto.base64UrlDecode('ZGF0YQ==');
```

## Thiết lập Module

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { SecurityModule } from '@galaxy-stack/orbit-security';

@Module({
  imports: [
    SecurityModule.forRoot({
      helmet: { noSniff: true }, // hoặc false để bỏ qua
      csrf: { cookie: { secure: true } }, // hoặc false để bỏ qua
      isGlobal: true,
    }),
  ],
})
export class AppModule {}
```

`SecurityModule.forRoot(options)` / `forRootAsync({ useFactory, inject?, imports?, isGlobal? })` cung cấp `CRYPTO_UTILS` / `CryptoUtils`, `HELMET_MIDDLEWARE` / `HelmetMiddleware` và `CSRF_MIDDLEWARE` / `CsrfMiddleware`.

## Xuất khẩu

```typescript
export {
  SecurityModule,
  // Giới hạn tốc độ
  SlidingWindowRateLimiter,
  TokenBucketRateLimiter,
  rateLimit,
  tokenBucket,
  // Làm sạch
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
  // Khóa API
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
