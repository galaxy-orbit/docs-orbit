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

`ThrottlerModule.forRoot(options)` / `ThrottlerModule.forRootAsync(options)` là module toàn cục, cung cấp/export `THROTTLER_OPTIONS`, `THROTTLER_STORAGE`, `THROTTLER_GUARD` và instance `ThrottlerGuard` đã cấu hình (`useExisting: ThrottlerGuard`). `ThrottlerGuard` là `@Injectable()` và inject `THROTTLER_OPTIONS` (`@Optional()`, mặc định `limit: 100`, `ttl: 60` nếu khởi tạo trần), nên `APP_GUARD` với `useClass: ThrottlerGuard` cũng hoạt động — `@UseGuards(ThrottlerGuard)` trên controller hoặc handler cũng vậy (resolve instance đã cấu hình của module).

`ThrottlerModuleOptions` nhận một trong các dạng (tương thích NestJS):

- **Dạng object:** `{ throttlers?, limit?, ttl?, blockDuration?, ipv6SubnetPrefix?, storage?, errorMessage?, ignoreUserAgents? (RegExp[]), skipIf? ((context) => boolean), getTracker? ((req, context?) => string), keyGenerator? ((context, suffix?) => string) }` — dùng dạng một tier `{ limit, ttl }` hoặc `throttlers: [...]` cho nhiều tier có tên.
- **Dạng mảng:** `ThrottlerModule.forRoot([{ name?, limit, ttl, blockDuration?, ipv6SubnetPrefix?, ... }])`.
- **Async:** `forRootAsync({ imports?, useFactory, inject? })` (factory trả object hoặc mảng) hoặc `forRootAsync({ useClass: MyOptionsFactory })` / `useExisting` với `ThrottlerOptionsFactory` có `createThrottlerOptions()`.

> **Đơn vị — khác NestJS:** `ttl` và `blockDuration` tính bằng **giây** (NestJS dùng mili-giây cho `ttl` và `blockDuration`).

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

## Nhiều giới hạn

`ThrottlerModule.forRoot({ throttlers: [{ name?, limit, ttl }, ...] })` thực thi nhiều tier cùng lúc. Mỗi entry cần đủ `limit` và `ttl` (giây); `name` mặc định `'default'`, phải duy nhất và khớp `[A-Za-z0-9_-]+`. Không kết hợp `throttlers` với `limit`/`ttl` cấp module. Tier được sắp theo `ttl` tăng dần (ttl dạng hàm xếp cuối) và đánh giá theo thứ tự đó; request bị từ chối ở tier đầu tiên vượt giới hạn, các tier sau không được đánh giá cho request đó.

```typescript
ThrottlerModule.forRoot({
  throttlers: [
    { name: 'short', ttl: 1, limit: 3 },
    { name: 'medium', ttl: 60, limit: 100 },
    { name: 'long', ttl: 3600, limit: 1000 },
  ],
})
```

`@Throttle` nhận map có tên để override từng tier (metadata class + method gộp theo tier, method thắng; tên không có trong cấu hình bị bỏ qua):

```typescript
@Throttle({
  short: { limit: 3, ttl: 1 },
  long: { limit: 10, ttl: 60 },
})
findAll() {}
```

- `@Throttle({ limit, ttl, keyGenerator?, getTracker?, skipIf?, ignoreUserAgents? })` / `@Throttle(limit, ttl)` dạng phẳng ghi đè tier `default`. Với cấu hình chỉ có tier tên (không có `default`), nó áp dụng cho mọi tier (`keyGenerator` nhận suffix của tier nên hãy đưa suffix vào key).
- `@SkipThrottle()` / `@SkipThrottle(false)` bỏ qua mọi tier; `@SkipThrottle({ short: true })` bỏ qua riêng từng tier.
- `keyGenerator(context, suffix?)` thay key dựa trên tracker; `suffix` là `undefined` với tier mặc định, ngược lại là tên tier. Key mặc định vẫn là `<Class>-<handler>-<tracker>` cho tier mặc định và thành `<Class>-<handler>-<tracker>-<tier>` cho tier có tên. `getTracker` nhận `(request, context)`. Thứ tự ưu tiên: decorator > tier > module. Key/tracker phải trả chuỗi không rỗng, nếu không guard sẽ ném lỗi.
- `limit` / `ttl` / `blockDuration` có thể là hàm resolve theo request từ context (module options, tier, `@Throttle`): `(ctx) => number | Promise<number>`. Giá trị resolve được kiểm tra lúc request (`limit` hữu hạn `>= 0`, `ttl` hữu hạn `> 0` giây, `blockDuration` hữu hạn `>= 0` giây); giá trị sai ném lỗi mô tả rõ.
- `blockDuration` (giây, mặc định = `ttl` của từng tier, đặt theo tier / module / `@Throttle`) giữ client bị chặn thêm đúng số giây đó sau khi vượt `limit`; `blockDuration: 0` tắt chặn (request vượt limit vẫn bị từ chối trong cửa sổ hiện tại). `Retry-After` báo thời gian chặn còn lại.
- `ipv6SubnetPrefix` (mặc định `64`, clamp `0..128`) nhóm client IPv6 theo subnet trong tracker mặc định: địa chỉ IPv4-mapped (`::ffff:a.b.c.d`) và NAT64 thu về IPv4, các IPv6 khác được mask theo prefix và theo dõi dạng `<network>/<prefix>`. Helper `normalizeIp(ip, prefix?)` được export cho tracker tùy chỉnh. Hàm `getTracker` tùy chỉnh nhận request thô và tự chọn cách nhóm.
- Cấu hình được kiểm tra ngay bởi `forRoot` và decorator (option lạ, giá trị không hữu hạn/âm, tên trùng/không hợp lệ, sai kiểu hook, `ignoreUserAgents` không phải RegExp). `normalizeThrottlerOptions` được export cho tooling.
- **Đơn vị:** `ttl` và `blockDuration` tính bằng **giây** (của NestJS tính bằng mili-giây).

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

`ThrottlerRedisStorage` cài `ThrottlerStorage` (`increment(key, ttl, limit?, blockDuration?, throttlerName?)`, `get(key)`, `reset(key)`) qua TCP gốc của Bun với parser RESP2 tăng dần (an toàn khi đọc bị phân mảnh/gộp gói), chạy `AUTH`/`SELECT` khi kết nối và có timeout mỗi lệnh. Tùy chọn: `{ host?, port?, password?, db?, keyPrefix? (mặc định 'throttler:'), url? ('redis://[:password@]host:port[/db]'), commandTimeoutMs? (mặc định 5000) }`; trường tường minh thắng `url`. Nó tự kết nối lazy ở lệnh đầu tiên (gọi `await connect()` tường minh vẫn được), xoá client nếu `AUTH`/`SELECT` lỗi, và nên đóng bằng `disconnect()` khi tắt. Việc chặn được lưu dưới dạng bộ đếm âm trên cùng key với hạn `PX blockDuration*1000`, nên block có thể kéo dài hơn cửa sổ; `get()` báo `isBlocked`/`timeToBlockExpire` khi block còn hiệu lực và `reset()` xoá key. Đường hai tham số cũ (`INCR`/`EXPIRE`/`TTL`) không đổi cho lệnh không chặn.

`ThrottlerMemoryStorage` là mặc định: constructor nhận khoảng dọn dẹp tùy chọn (ms, mặc định 60000, timer đã `unref`), có `cleanup()` và `destroy()` để xoá timer; nó thực thi chặn theo `blockDuration` (trả `isBlocked: true` và `timeToBlockExpire` khi đang bị chặn). Cả hai storage trả `{ totalHits, expiresAt, isBlocked, timeToExpire, timeToBlockExpire }` từ `increment` (trường cuối tùy chọn để tương thích ngược với storage tùy chỉnh) và nhận thêm tham số tùy chọn `increment(key, ttl, limit?, blockDuration?, throttlerName?)` — storage tùy chỉnh cài `(key, ttl)` vẫn hoạt động, và bất kỳ storage nào trả `isBlocked`/`timeToBlockExpire` đều được guard tôn trọng.

::: info Test Redis live
`ThrottlerRedisStorage` được unit test trên socket RESP giả (mã hoá lệnh, parse URL, parser tăng dần, timeout) **và** có khối test Redis thật trong `packages/throttler/src/storage/redis.storage.test.ts`. Khối live tự bỏ qua khi Redis không truy cập được (gate TCP PING nhanh), mặc định dùng `redis://127.0.0.1:6379/15` (db 15 dành riêng, không `FLUSHDB`, prefix riêng mỗi lần chạy), đổi bằng `ORBIT_TEST_REDIS_URL=redis://[:pass@]host:port/db`; `ORBIT_TEST_REDIS=0` ép bỏ qua và `ORBIT_TEST_REDIS=1` ép bật cho server cần AUTH. Đã verify với Redis local: khối live chạy **14 test / 101 assertion** và pass (cả file Redis storage của throttler là 30 test / 160 assertion; tổng 26 test live / 196 assertion khi gộp với khối live của cache). `ThrottlerRedisStorage` tự kết nối lazy ở lệnh đầu tiên (gọi `connect()` tường minh vẫn được), gộp kết nối đồng thời, tự chữa TTL -1 bằng `EXPIRE`, và có `ping()`.

## Header phản hồi & Lỗi

Guard ghi header giới hạn qua `context.getResponse()` (`OrbitResponse.header`/`setHeader`, hoặc túi `response.headers` thường với mock kiểu Nest):

- `X-RateLimit-Limit` — limit hiệu lực
- `X-RateLimit-Remaining` (`max(0, limit - hits)`)
- `X-RateLimit-Reset` — giây Unix khi cửa sổ hiện tại (hoặc block đang hoạt động) reset
- `Retry-After` (giây khi 429; là thời gian block còn lại khi đang bị chặn, nếu không là phần cửa sổ còn lại)

Tier có tên thêm hậu tố tên tier vào mỗi header `X-RateLimit-*` (`X-RateLimit-Limit-short`, `X-RateLimit-Remaining-short`, `X-RateLimit-Reset-short`), và khi 429 ghi cả `Retry-After-<tier>` lẫn `Retry-After` chuẩn. Header — kể cả của tier đã chặn — được đặt trước khi ném exception; `setHeaders` không được hỗ trợ (Orbit luôn tự ghi các header này).

Route được bảo vệ có enhancer (`ThrottlerGuard`), nên core cấp `OrbitResponse` cho route đó kể cả khi không có `@Res()` và gộp header đã buffer vào `Response` cuối — các header này xuất hiện trên response HTTP `200` và `429` thật (đã kiểm chứng trong app Orbit thật: request được phép có `X-RateLimit-*`; 429 có `Retry-After: <giây>`).

Khi vượt giới hạn, guard ném `ThrottlerException` — lớp con của `HttpException` core (status 429, `statusCode = 429`, `retryAfter` tính bằng giây, `throttler` là tên tier đã chặn, cùng `blocked` và `timeToBlockExpire` tính bằng ms khi bị chặn bởi block đang hoạt động) — có thể định dạng qua `errorMessage` (`string | (context, retryAfter, detail) => string`, `detail` = `{ throttler, limit, ttl, key, tracker, totalHits, timeToExpire, retryAfter }`). Không có filter, pipeline trả:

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
  normalizeThrottlerOptions,
  normalizeIp,
  DEFAULT_IPV6_SUBNET_PREFIX,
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
  type ThrottlerOptionsFactory,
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

Xem [hướng dẫn Giới hạn tốc độ](/vi/guide/rate-limiting) cho các mẫu sử dụng và giải pháp cửa sổ trượt trong `@galaxy-stack/orbit-security`.
