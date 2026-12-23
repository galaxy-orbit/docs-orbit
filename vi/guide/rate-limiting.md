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

`ThrottlerModule.forRoot(options)` (hoặc `forRootAsync(...)`) là module toàn cục, cung cấp/export `ThrottlerGuard`, `THROTTLER_GUARD`, `THROTTLER_OPTIONS` và `THROTTLER_STORAGE`. `ThrottlerModuleOptions` nhận dạng một tier `{ limit, ttl }`, dạng object `{ throttlers?, limit?, ttl?, blockDuration?, ipv6SubnetPrefix?, storage?, errorMessage?, ignoreUserAgents?, skipIf?, getTracker?, keyGenerator? }`, hoặc dạng mảng `[{ name?, limit, ttl, ... }]` cho nhiều tier có tên (xem [Nhiều mức giới hạn](#nhieu-muc-gioi-han) và [Dạng mảng và tùy chọn async](#dang-mang-va-tuy-chon-async)). `ttl` và `blockDuration` tính bằng **giây**. `keyGenerator(context, suffix?)` có thể thay cách sinh key (`suffix` là `undefined` cho tier mặc định và tên tier cho tier có tên); protected `generateKey(context, tracker, suffix?)` tạo `ClassName-handlerName-tracker` cho tier mặc định và `…-tracker-<tier>` cho tier có tên.

## Theo dõi request trong Orbit

Tracker mặc định đọc theo thứ tự: `req.ip` (request kiểu Node), địa chỉ **đầu tiên** trong `x-forwarded-for`, rồi `x-real-ip`, cuối cùng `'unknown'`. Mỗi địa chỉ resolve được chuẩn hoá bằng `normalizeIp(ip, ipv6SubnetPrefix)` — IPv4 giữ nguyên, IPv4-mapped/NAT64 thu về IPv4, IPv6 được nhóm theo subnet (mặc định `/64`; xem [Nhóm theo subnet IPv6](#nhom-theo-subnet-ipv6)). Nó xử lý cả `headers` dạng object thường lẫn Web `Headers` (`headers.get(...)`), nên hoạt động với Web `Request` của Orbit ngay mặc định — client gửi `X-Forwarded-For`/`X-Real-IP` có bucket riêng (đã kiểm chứng: `1.1.1.1` và `2.2.2.2` được đếm độc lập). Request không có các header đó vẫn dùng chung bucket `'unknown'`.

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

`getTracker` là tùy chọn, không phải phương thức protected để override; tracker tùy chỉnh nhận request thô (không tự chuẩn hoá IP — gọi `normalizeIp` nếu muốn nhóm subnet). `keyGenerator(context, suffix?)` thay cách sinh key; protected `generateKey(context, tracker, suffix?)` vẫn dùng được trong subclass và tạo `ClassName-handlerName-tracker` (thêm `-<tier>` cho tier có tên).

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

`@Throttle(limit, ttl)` (giây) hoặc `@Throttle({ limit, ttl, blockDuration?, keyGenerator?, getTracker?, skipIf?, ignoreUserAgents? })`; dùng được ở cấp class hoặc method. `@SkipThrottle(skip = true)`. `@Throttle` cấp method ghi đè cấp class; cấp class ghi đè mặc định module. `ttl` và `blockDuration` tính bằng **giây** (NestJS dùng mili-giây).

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

`ThrottlerRedisStorage` (không phải `RedisThrottlerStorage`) nhận `{ host?, port?, password?, db?, keyPrefix?, url?, commandTimeoutMs? }`; nó tự kết nối lazy ở lệnh đầu tiên (gọi `await storage.connect()` tường minh vẫn được), gộp các kết nối đồng thời và có `ping()`. `ThrottlerMemoryStorage` là mặc định. Cả hai implement `ThrottlerStorage` (`increment(key, ttl, limit?, blockDuration?, throttlerName?)`, `get(key)`, `reset(key)`) — các tham số thêm của `increment` là tùy chọn nên storage tùy chỉnh dùng chữ ký gốc `(key, ttl)` vẫn hoạt động, còn storage tích hợp sẵn dùng chúng cho `blockDuration`. Gọi `storage.disconnect()` (Redis) hoặc `storage.destroy()` (memory) khi tắt để xoá timer/socket.

::: info Test Redis live
`ThrottlerRedisStorage` được unit test trên socket RESP giả **và** có khối test Redis thật trong `packages/throttler/src/storage/redis.storage.test.ts`. Khối live tự bỏ qua khi Redis không truy cập được (gate TCP PING nhanh); mặc định dùng `redis://127.0.0.1:6379/15` (db 15 dành riêng, không `FLUSHDB`), đổi bằng `ORBIT_TEST_REDIS_URL=redis://[:pass@]host:port/db`. Ép bỏ qua bằng `ORBIT_TEST_REDIS=0`, ép bật cho server cần AUTH bằng `ORBIT_TEST_REDIS=1`. Đã verify với Redis local: khối live chạy **14 test / 101 assertion** và pass (tổng 26 test live / 196 assertion khi gộp với khối live của cache).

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

`ThrottlerModule.forRoot({ throttlers: [...] })` thực thi nhiều tier cùng lúc. Mỗi entry cần đủ `limit` và `ttl` (giây); `name` mặc định là `'default'`, phải duy nhất và chỉ gồm chữ, số, `_`, `-` (dùng trong key và header). Không kết hợp `throttlers` với `limit`/`ttl` cấp module. Các tier được sắp xếp theo `ttl` tăng dần (ttl dạng hàm xếp cuối) và đánh giá theo thứ tự đó, nên cửa sổ chặt nhất bị vượt trước; request bị từ chối ngay ở tier đầu tiên vượt giới hạn.

```typescript
ThrottlerModule.forRoot({
  throttlers: [
    { name: 'short', ttl: 1, limit: 3 },       // 3 request / 1s
    { name: 'medium', ttl: 60, limit: 100 },  // 100 request / 60s
    { name: 'long', ttl: 3600, limit: 1000 }, // 1000 request / giờ
  ],
})
```

Override theo từng tier dùng dạng map có tên của `@Throttle` (metadata class và method gộp theo từng tier, method thắng; tên không có trong cấu hình module bị bỏ qua):

```typescript
@Throttle({
  short: { limit: 3, ttl: 1 },
  long: { limit: 10, ttl: 60 },
})
findAll() {}
```

- `@Throttle({ limit, ttl })` / `@Throttle(limit, ttl)` dạng phẳng ghi đè tier `default`. Khi module chỉ cấu hình tier có tên (không có `default`), decorator phẳng áp dụng cho mọi tier — nhớ đưa suffix của tier vào key tùy biến để các tier không dùng chung một bộ đếm.
- `@SkipThrottle({ short: true })` bỏ qua từng tier; `@SkipThrottle()` / `@SkipThrottle(false)` áp dụng cho mọi tier.
- `keyGenerator(context, suffix?)` tạo storage key thay cho tracker mặc định; `suffix` là `undefined` với tier mặc định, còn lại là tên tier. `getTracker`, `skipIf`, `ignoreUserAgents` đặt được theo tier hoặc theo decorator (decorator > tier > module) và `getTracker` nhận `(request, context)`. Mọi hook đều được kiểm tra: key/tracker phải là chuỗi không rỗng.
- `limit` và `ttl` có thể là hàm resolve theo request từ execution context (module options, tier có tên hoặc `@Throttle`):

```typescript
@Throttle({
  limit: (ctx) => (ctx.getRequest().headers['x-plan'] === 'pro' ? 1000 : 50),
  ttl: async () => 60,
})
search() {}
```

Giá trị resolve được kiểm tra lúc request (`limit` hữu hạn và `>= 0`, `ttl` hữu hạn và `> 0` giây); giá trị sai ném lỗi mô tả rõ thay vì tạo expiry NaN. `forRoot` và decorator cũng kiểm tra cấu hình ngay lúc khởi tạo (option lạ, giá trị không hữu hạn/âm, tên trùng, sai kiểu hook).

## Chặn (`blockDuration`)

Mặc định client vượt giới hạn bị từ chối cho đến hết cửa sổ hiện tại rồi bắt đầu lại ở cửa sổ kế tiếp. `blockDuration` (giây) thay đổi điều đó: khi client vượt `limit`, nó bị chặn thêm đúng `blockDuration` giây, và `Retry-After` phản ánh thời gian chặn còn lại. Mặc định bằng `ttl` của từng tier.

```typescript
ThrottlerModule.forRoot({
  ttl: 60,
  limit: 100,
  blockDuration: 300, // vượt 100 request trong 60s thì chặn client 5 phút
});
```

- Đặt theo tier (`throttlers: [{ name: 'short', ttl: 1, limit: 3, blockDuration: 10 }]`), cấp module (`blockDuration` áp cho mọi tier, giá trị theo tier thắng), hoặc theo decorator (`@Throttle({ limit: 5, ttl: 60, blockDuration: 120 })`).
- `blockDuration` có thể là hàm resolve theo request từ execution context, như `limit`/`ttl`.
- `blockDuration: 0` tắt chặn (request vượt limit vẫn bị từ chối trong cửa sổ hiện tại).
- Record storage mang thêm `timeToBlockExpire` (ms, `0` khi không bị chặn) bên cạnh `totalHits`, `expiresAt`, `isBlocked` và `timeToExpire`. `ThrottlerMemoryStorage` thực thi việc chặn; guard cũng tôn trọng `isBlocked`/`timeToBlockExpire` từ storage tùy chỉnh hoặc phân tán trả về, và storage không cài chặn vẫn hoạt động với `Retry-After` bằng thời gian cửa sổ còn lại.

## Nhóm theo subnet IPv6

Tracker mặc định chuẩn hóa địa chỉ IP theo kiểu NestJS: IPv4 giữ nguyên, IPv4-mapped (`::ffff:192.0.2.1`) và NAT64 thu về dạng IPv4, còn IPv6 khác được nhóm theo subnet với `ipv6SubnetPrefix` bit (mặc định `64`, clamp `0..128`), vd. `2001:db8:1:2::/64`. Client trong cùng subnet IPv6 dùng chung một bucket thay vì mỗi địa chỉ một bucket.

```typescript
ThrottlerModule.forRoot({
  ttl: 60,
  limit: 100,
  ipv6SubnetPrefix: 56, // nhóm theo /56 thay vì /64 mặc định
});
```

`ipv6SubnetPrefix` đặt được ở cấp module hoặc từng tier, và bị bỏ qua với hàm `getTracker` tùy chỉnh (hàm nhận request thô). Bộ chuẩn hóa được export là `normalizeIp(ip, prefix?)` cho tracker tùy chỉnh.

## Dạng mảng và tùy chọn async

`ThrottlerModule.forRoot` cũng nhận dạng mảng của NestJS — danh sách tier:

```typescript
ThrottlerModule.forRoot([
  { name: 'short', ttl: 1, limit: 3, blockDuration: 5 },
  { name: 'medium', ttl: 60, limit: 100 },
  { name: 'long', ttl: 3600, limit: 1000 },
]);
```

`forRootAsync` nhận factory trả về dạng object hoặc dạng mảng, hỗ trợ `useFactory`/`inject`, cùng `useClass` (`ThrottlerOptionsFactory` với `createThrottlerOptions()`) và `useExisting`:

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

Ở **dạng mảng, mọi tùy chọn đều theo từng tier** — giống NestJS, dạng này không có tùy chọn chung cấp module, nên hãy đặt `blockDuration`, `ipv6SubnetPrefix`, `getTracker`, `skipIf`, `ignoreUserAgents` và `keyGenerator` trên từng entry cần dùng. Dùng dạng object (hoặc `forRootAsync` trả dạng object) khi muốn tùy chọn chung cấp module (`storage`, `errorMessage`, `ignoreUserAgents`, `skipIf`, `getTracker`, `keyGenerator`, `ipv6SubnetPrefix`, `blockDuration`).

## Khác biệt so với NestJS

Các tính năng NestJS được hỗ trợ: dạng mảng module options (`forRoot([...])`), `blockDuration`, IPv6 subnet prefix (`ipv6SubnetPrefix`), `forRootAsync` async (`useFactory`/`useClass`/`useExisting`), tier có tên, `limit`/`ttl`/`blockDuration` dạng hàm, `keyGenerator`, `getTracker`, `skipIf`, `ignoreUserAgents`, header theo tier và `Retry-After`.

Các khác biệt ngữ nghĩa thật sự cần chú ý khi migrate (CLI cảnh báo các điểm này):

| Chủ đề | NestJS | Orbit |
|---|---|---|
| Đơn vị thời gian | `ttl` và `blockDuration` tính bằng **mili-giây** | `ttl` và `blockDuration` tính bằng **giây** — hãy đổi giá trị (vd. Nest `60000` → Orbit `60`) hoặc dùng dạng object với đơn vị Orbit |
| Sinh key | override method `generateKey(context, tracker, name)` trên subclass guard | tùy chọn `keyGenerator(context, suffix?)` (decorator / tier / module); `suffix` là `undefined` cho tier mặc định và tên tier cho tier có tên. `generateKey(context, tracker, suffix?)` vẫn tồn tại như protected method trên `ThrottlerGuard` nếu bạn subclass. Key của Orbit đọc được (`Class-handler-tracker[-tier]`, không băm SHA-256), nên bucket cũ không mang sang sau khi migrate |
| Helper thời gian | `seconds()`, `minutes()`, `hours()`, `days()`, `weeks()` trả mili-giây | không được export — Orbit dùng giây trực tiếp (thay `seconds(60)` bằng `60` và bỏ import) |
| Tùy biến header | tùy chọn boolean `setHeaders` (true = ghi mặc định, false = tắt) | không hỗ trợ — Orbit luôn tự ghi header `X-RateLimit-*` / `Retry-After` theo tier |
| Lớp storage | `ThrottlerStorageService` / `ThrottlerStorage` tùy chỉnh | `ThrottlerMemoryStorage` (mặc định) và `ThrottlerRedisStorage`; storage tùy chỉnh cài `increment(key, ttl, limit?, blockDuration?, throttlerName?)`, `get(key)`, `reset(key)` (các tham số thêm của `increment` là tùy chọn, nên storage `(key, ttl)` vẫn chạy) |
| Lớp lỗi | `ThrottlerException` | `ThrottlerException` từ `@galaxy-stack/orbit-throttler` (lớp con của `HttpException` core, 429) |

`ThrottlerGuard` cũng expose `getThrottlers()` (tier đã chuẩn hóa), `getStorage()`, `reset(key)` (xoá một bucket) và `getIpv6SubnetPrefix()` cho chẩn đoán. `normalizeIp(ip, ipv6SubnetPrefix?)` và `DEFAULT_IPV6_SUBNET_PREFIX` (`64`) được export cho tracker tùy chỉnh.

## Header phản hồi

Ở mọi request, guard ghi qua `context.getResponse()` (`OrbitResponse.header`/`setHeader`, hoặc túi `response.headers` thường với mock kiểu Nest):

- `X-RateLimit-Limit` — limit hiệu lực
- `X-RateLimit-Remaining` — `max(0, limit - hits)`
- `X-RateLimit-Reset` — giây Unix khi cửa sổ hiện tại (hoặc block đang hoạt động) reset (`ceil(max(windowEnd, blockEnd) / 1000)`)
- `Retry-After` — số giây còn lại khi 429 (`max(1, ceil(remaining / 1000))`); khi đang bị chặn là thời gian chặn còn lại, nếu không là phần cửa sổ còn lại (storage không có thông tin block)

Với tier có tên, mọi header `X-RateLimit-*` có hậu tố tên tier: `X-RateLimit-Limit-short`, `X-RateLimit-Remaining-short`, `X-RateLimit-Reset-short`, và khi 429 có thêm `Retry-After-short` bên cạnh `Retry-After` chuẩn không hậu tố. Header được ghi trước khi ném exception, kể cả tier đã chặn request. Không có header tổng hợp; mỗi tier định danh bằng hậu tố.

Vì route mang `ThrottlerGuard` (một enhancer), core cấp `OrbitResponse` cho route đó kể cả khi không có `@Res()` và gộp header đã buffer vào `Response` cuối, nên các header này xuất hiện trên response HTTP `200` và `429` thật kể cả khi handler không dùng `@Res()` (đã kiểm chứng: request được phép có `X-RateLimit-*`; 429 có `Retry-After`).

## Phản hồi lỗi

Khi vượt giới hạn, guard ném `ThrottlerException` (kế thừa `HttpException` của core, status 429, `statusCode = 429`, mang `retryAfter` tính bằng giây, `throttler` — tên tier đã chặn request — cùng `blocked` và `timeToBlockExpire` tính bằng ms khi bị chặn bởi block đang hoạt động). Pipeline render thành:

```json
{
  "statusCode": 429,
  "message": "Too Many Requests"
}
```

`errorMessage` có thể là chuỗi hoặc hàm `(context, retryAfter, detail) => string`, với `detail` là `{ throttler, limit, ttl, key, tracker, totalHits, timeToExpire, retryAfter }`. `error.retryAfter`, `error.throttler` và `exception.toJSON()` (`{ statusCode: 429, message, error: 'Too Many Requests', retryAfter }`) mang độ trễ thử lại; body lỗi HTTP mặc định từ pipeline chỉ có `statusCode` + `message`, còn header `Retry-After` đã được đặt sẵn. Thêm exception filter nếu muốn `retryAfter` trong JSON body.

`ThrottlerGuard` và `@Throttle`/`@SkipThrottle` cũng áp dụng cho field và subscription GraphQL: đăng ký `{ provide: APP_GUARD, useExisting: ThrottlerGuard }` hoặc `@UseGuards(ThrottlerGuard)` trên resolver; header rate-limit được ghi lên response HTTP của GraphQL và request bị chặn mang `extensions: { code: 'TOO_MANY_REQUESTS', statusCode: 429, retryAfter, throttler }`. Mỗi field có bucket riêng. Xem [Guard và interceptor GraphQL](/vi/guide/graphql#guard-va-interceptor).

Xem [@galaxy-stack/orbit-throttler](/vi/packages/throttler), [Bộ nhớ đệm](/vi/guide/caching) và [Security header & CORS](/vi/guide/security-headers).
