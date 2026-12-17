# Giới hạn tốc độ

Bảo vệ API của bạn khỏi bị lạm dụng bằng giới hạn tốc độ.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-throttler
```

## Giới hạn tốc độ toàn cục

`ThrottlerGuard` đọc context qua `getRequest()`, `getResponse()`, `getHandler()` và `getClass()` — tương thích `ExecutionContext` của core. `ThrottlerModule.forRoot` đăng ký một `ThrottlerGuard` đã cấu hình trong DI; hãy expose nó làm guard toàn cục qua `APP_GUARD`. `useClass`, `useExisting` và `@UseGuards(ThrottlerGuard)` đều hoạt động:

```typescript
import { Module, APP_GUARD } from '@galaxy-stack/orbit-core';
import { ThrottlerModule, ThrottlerGuard } from '@galaxy-stack/orbit-throttler';

@Module({
  imports: [
    ThrottlerModule.forRoot({
      ttl: 60,    // giây
      limit: 100, // 100 request mỗi cửa sổ
    }),
  ],
  providers: [
    {
      provide: APP_GUARD,
      useClass: ThrottlerGuard, // hoặc useExisting: ThrottlerGuard
    },
  ],
})
export class AppModule {}
```

`ThrottlerGuard` là `@Injectable()` và inject `THROTTLER_OPTIONS` (tùy chọn, có mặc định an toàn `limit: 100`, `ttl: 60` nếu khởi tạo trần), nên `{ provide: APP_GUARD, useClass: ThrottlerGuard }` và `{ provide: APP_GUARD, useExisting: ThrottlerGuard }` đều resolve ra guard hoạt động. `@UseGuards(ThrottlerGuard)` trên controller hoặc handler dùng instance đã cấu hình của module.

`ThrottlerModule.forRoot(options)` (hoặc `forRootAsync({ imports?, useFactory, inject? })`) là module toàn cục, cung cấp/export `ThrottlerGuard`, `THROTTLER_GUARD`, `THROTTLER_OPTIONS` và `THROTTLER_STORAGE`. `ThrottlerModuleOptions`: `{ ttl, limit, storage?, errorMessage?, ignoreUserAgents?, skipIf?, getTracker? }`. `ttl` tính bằng giây. `generateKey(context, tracker)` (protected) tạo `ClassName-handlerName-tracker`.

## Theo dõi request trong Orbit

Tracker mặc định đọc theo thứ tự: `req.ip` (request kiểu Node), địa chỉ **đầu tiên** trong `x-forwarded-for`, rồi `x-real-ip`, cuối cùng `'unknown'`. Nó xử lý cả `headers` dạng object thường lẫn Web `Headers` (`headers.get(...)`), nên hoạt động với Web `Request` của Orbit ngay mặc định — client gửi `X-Forwarded-For`/`X-Real-IP` có bucket riêng (đã kiểm chứng: `1.1.1.1` và `2.2.2.2` được đếm độc lập). Request không có các header đó vẫn dùng chung bucket `'unknown'`.

Nếu proxy của bạn không làm sạch `X-Forwarded-For`, hãy truyền tracker riêng:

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

`getTracker` là tùy chọn, không phải phương thức protected để override. `generateKey(context, tracker)` là protected và tạo `ClassName-handlerName-tracker`.

## Giới hạn theo route

```typescript
import { Controller, Get } from '@galaxy-stack/orbit-core';
import { Throttle, SkipThrottle } from '@galaxy-stack/orbit-throttler';

@Controller('users')
export class UserController {
  @Get()
  @Throttle({ limit: 10, ttl: 60 }) // 10 request/phút
  findAll() {
    return [];
  }

  @Get('public')
  @SkipThrottle() // Không giới hạn
  publicEndpoint() {
    return { public: true };
  }
}
```

`@Throttle(limit, ttl)` (giây) hoặc `@Throttle({ limit, ttl })`; dùng được ở cấp class hoặc method. `@SkipThrottle(skip = true)`. `@Throttle` cấp method ghi đè cấp class; cấp class ghi đè mặc định module.

## Giới hạn theo controller

```typescript
@Controller('api')
@Throttle({ limit: 50, ttl: 60 })
export class ApiController {
  @Get('fast')
  @Throttle({ limit: 100, ttl: 60 }) // Ghi đè
  fastEndpoint() {
    return {};
  }
}
```

## Storage tùy chỉnh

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

`ThrottlerRedisStorage` (không phải `RedisThrottlerStorage`) nhận `{ host?, port?, password?, db?, keyPrefix?, url?, commandTimeoutMs? }` và phải gọi `connect()` trước khi dùng; `ThrottlerMemoryStorage` là mặc định. Cả hai implement `ThrottlerStorage` (`increment(key, ttl)`, `get(key)`, `reset(key)`). Gọi `storage.disconnect()` (Redis) hoặc `storage.destroy()` (memory) khi tắt để xoá timer/socket.

::: info Test Redis live
`ThrottlerRedisStorage` được unit test trên socket RESP giả; test storage Redis thật chưa nằm trong bộ mặc định. Hãy kiểm với Redis thật trước khi dùng rate limit phân tán trong production.

## Thuật toán cửa sổ trượt

`@galaxy-stack/orbit-throttler` dùng cửa sổ cố định theo `ttl`. Muốn cửa sổ trượt chính xác hơn, dùng `SlidingWindowRateLimiter` từ `@galaxy-stack/orbit-security`:

```typescript
import { SlidingWindowRateLimiter } from '@galaxy-stack/orbit-security';

const limiter = new SlidingWindowRateLimiter({
  windowMs: 60000,  // cửa sổ 1 phút
  maxRequests: 100, // 100 request mỗi cửa sổ
});

// Kiểm tra đồng bộ
const allowed = limiter.increment(clientId);
const info = limiter.getInfo(clientId); // { limit, current, remaining, resetTime }
```

`SlidingWindowRateLimiter` có `increment(key)`, `getInfo(key)`, `reset(key)`, `destroy()`, `createMiddleware()` (fetch middleware trả `Response` 429). `TokenBucketRateLimiter` tương tự với `consume(key, tokens?)`. Các lớp này không có tùy chọn constructor `bucketCount`; gọi `limiter.destroy()` khi tắt để xoá timer.

## Nhiều mức giới hạn

Throttler có tên/nhiều throttler **chưa được cài**: `throttlers: [...]`, tùy chọn `keyGenerator` cho `@Throttle` và `limit`/`ttl` dạng hàm đều không được hỗ trợ. `@Throttle` nhận một cặp `limit`/`ttl` (`ThrottleOptions` là `{ limit?, ttl? }`); gắn nhiều decorator `@Throttle` sẽ ghi đè metadata theo thứ tự áp dụng — cái áp dụng cuối thắng. Mô hình được hỗ trợ là một `{ limit, ttl }` toàn module kèm override theo route bằng `@Throttle`, cùng tùy chọn cấp module `getTracker` và `skipIf` (hoặc lớp con `ThrottlerGuard` override `generateKey`). Muốn nhiều tier, hãy viết guard tùy chỉnh hoặc kết hợp storage.

## Header phản hồi

Ở mọi request, guard ghi qua `context.getResponse()` (`OrbitResponse.header`/`setHeader`, hoặc túi `response.headers` thường với mock kiểu Nest):

- `X-RateLimit-Limit` — limit hiệu lực
- `X-RateLimit-Remaining` — `max(0, limit - hits)`
- `X-RateLimit-Reset` — thời điểm kết thúc cửa sổ (giây Unix)
- `Retry-After` — giây, khi request bị chặn (429)

Core tạo `OrbitResponse` cho mọi request và gộp header đã buffer vào `Response` cuối, nên các header này xuất hiện trên response HTTP `200` và `429` thật kể cả khi handler không dùng `@Res()` (đã kiểm chứng: request được phép có `X-RateLimit-*`; 429 có `Retry-After`).

## Phản hồi lỗi

Khi vượt giới hạn, guard ném `ThrottlerException` (kế thừa `HttpException` của core, status 429, mang `retryAfter`). Pipeline render thành:

```json
{
  "statusCode": 429,
  "message": "Too Many Requests"
}
```

`errorMessage` có thể là chuỗi hoặc hàm `(context, retryAfter) => string`. `error.retryAfter` và `exception.toJSON()` (`{ statusCode: 429, message, error: 'Too Many Requests', retryAfter }`) mang độ trễ thử lại; body lỗi HTTP mặc định từ pipeline chỉ có `statusCode` + `message`, còn header `Retry-After` đã được đặt sẵn. Thêm exception filter nếu muốn `retryAfter` trong JSON body.

Xem [@galaxy-stack/orbit-throttler](/vi/packages/throttler), [Bộ nhớ đệm](/vi/guide/caching) và [Security header & CORS](/vi/guide/security-headers).
