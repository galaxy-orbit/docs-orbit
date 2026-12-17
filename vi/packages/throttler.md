# @galaxy-stack/orbit-throttler

Giới hạn tốc độ cửa sổ cố định với decorator `@Throttle`, `ThrottlerGuard` và storage bộ nhớ/Redis.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-throttler
```

## Thiết lập

```typescript
import { Module, APP_GUARD } from '@galaxy-stack/orbit-core';
import { ThrottlerModule, ThrottlerGuard } from '@galaxy-stack/orbit-throttler';

@Module({
  imports: [
    ThrottlerModule.forRoot({
      ttl: 60,    // giây
      limit: 100, // request mỗi ttl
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

`ThrottlerModule.forRoot(options)` / `ThrottlerModule.forRootAsync({ imports?, useFactory, inject? })` là module toàn cục, cung cấp/export `THROTTLER_OPTIONS`, `THROTTLER_STORAGE`, `THROTTLER_GUARD` và instance `ThrottlerGuard` đã cấu hình (`useExisting: ThrottlerGuard`). `ThrottlerGuard` là `@Injectable()` và inject `THROTTLER_OPTIONS` (`@Optional()`, mặc định `limit: 100`, `ttl: 60` nếu khởi tạo trần), nên `APP_GUARD` với `useClass: ThrottlerGuard` cũng hoạt động — `@UseGuards(ThrottlerGuard)` trên controller hoặc handler cũng vậy (resolve instance đã cấu hình của module).

`ThrottlerModuleOptions`: `{ ttl (giây), limit, storage?, errorMessage?, ignoreUserAgents? (RegExp[]), skipIf? ((context) => boolean), getTracker? ((req) => string) }`.

### Tracker request trong Orbit

Tracker mặc định đọc theo thứ tự: `req.ip` (request kiểu Node), địa chỉ đầu tiên (bên trái) trong `x-forwarded-for`, rồi `x-real-ip`, cuối cùng `'unknown'`. Nó xử lý cả `headers` dạng object thường lẫn Web `Headers` (`headers.get(...)`), nên hoạt động với Web `Request` của Orbit ngay mặc định — client có `X-Forwarded-For`/`X-Real-IP` được tách bucket riêng, còn request không có cả hai header dùng chung `'unknown'`. Với proxy không làm sạch `X-Forwarded-For`, hãy truyền tracker riêng:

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

Throttle key là `${ClassName}-${handlerName}-${tracker}` (`generateKey(context, tracker)`, protected). `ignoreUserAgents` đọc `user-agent` từ cả header object thường và `Headers.get`, nên hoạt động cả trong Orbit.

## Decorator @Throttle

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

`@Throttle(limit, ttl)` hoặc `@Throttle({ limit, ttl })` — dùng cho method hoặc cả controller (method ghi đè class; class ghi đè mặc định module). `@SkipThrottle(skip = true)` tắt giới hạn cho method/controller. Chỉ hỗ trợ một cặp limit/ttl — nhiều decorator sẽ ghi đè nhau.

## Giới hạn theo controller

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

## Nhiều giới hạn — chưa được cài

Throttler có tên/nhiều throttler **không được hỗ trợ**: `throttlers: [...]`, tùy chọn `keyGenerator` cho `@Throttle` và `limit`/`ttl` dạng hàm không thuộc package này (`ThrottleOptions` là `{ limit?, ttl? }`). Mô hình được hỗ trợ là một `{ limit, ttl }` toàn module kèm override theo route bằng `@Throttle`, cộng tùy chọn cấp module `getTracker`/`skipIf` hoặc lớp con `ThrottlerGuard` override `generateKey`. Muốn nhiều tier, hãy viết guard tùy chỉnh hoặc kết hợp storage.

## Tùy chọn Storage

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

`ThrottlerRedisStorage` cài `ThrottlerStorage` (`increment(key, ttl)`, `get(key)`, `reset(key)`) qua TCP gốc của Bun với parser RESP2 tăng dần (an toàn khi đọc bị phân mảnh/gộp gói), chạy `AUTH`/`SELECT` khi kết nối và có timeout mỗi lệnh. Tùy chọn: `{ host?, port?, password?, db?, keyPrefix? (mặc định 'throttler:'), url? ('redis://[:password@]host:port[/db]'), commandTimeoutMs? (mặc định 5000) }`; trường tường minh thắng `url`. Gọi `connect()` trước khi dùng và `disconnect()` khi tắt.

`ThrottlerMemoryStorage` là mặc định: constructor nhận khoảng dọn dẹp tùy chọn (ms, mặc định 60000, timer đã `unref`), có `cleanup()` và `destroy()` để xoá timer. Cả hai storage trả `{ totalHits, expiresAt, isBlocked, timeToExpire }` từ `increment`.

::: info Test Redis live
`ThrottlerRedisStorage` được unit test trên socket RESP giả (mã hoá lệnh, parse URL, parser tăng dần, timeout). **Test storage Redis với server thật chưa nằm trong bộ test mặc định** — hãy kiểm với Redis thật trước khi dùng rate limit phân tán trong production.

## Header phản hồi & Lỗi

Guard ghi header giới hạn qua `context.getResponse()` (`OrbitResponse.header`/`setHeader`, hoặc túi `response.headers` thường với mock kiểu Nest):

- `X-RateLimit-Limit`
- `X-RateLimit-Remaining` (`max(0, limit - hits)`)
- `X-RateLimit-Reset` (giây Unix)
- `Retry-After` (giây, khi 429)

Core tạo `OrbitResponse` cho mọi request và gộp header đã buffer vào `Response` cuối, nên các header này xuất hiện trên response HTTP `200` và `429` thật kể cả khi không có `@Res()` (đã kiểm chứng trong app Orbit thật: request được phép có `X-RateLimit-*`; 429 có `Retry-After: <giây>`).

Khi vượt giới hạn, guard ném `ThrottlerException` — lớp con của `HttpException` core (status 429, `statusCode = 429`, `retryAfter` tính bằng giây) — có thể định dạng qua `errorMessage` (`string | (context, retryAfter) => string`). Không có filter, pipeline trả:

```json
{ "statusCode": 429, "message": "Too Many Requests" }
```

`Retry-After` đã được đặt sẵn trước khi ném. `error.retryAfter` và `exception.toJSON()` (`{ statusCode: 429, message, error: 'Too Many Requests', retryAfter }`) mang độ trễ; body lỗi HTTP mặc định chỉ có `statusCode` + `message`. Thêm filter nếu muốn `retryAfter` trong JSON body:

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

## Xuất khẩu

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

Xem [hướng dẫn Giới hạn tốc độ](/vi/guide/rate-limiting) cho các mẫu sử dụng và giải pháp cửa sổ trượt trong `@galaxy-stack/orbit-security`.
