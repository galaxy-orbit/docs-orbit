# Phiên bản API

Orbit triển khai **API versioning tương thích NestJS** cho route HTTP: bật trên ứng dụng bằng `app.enableVersioning()`, rồi khai báo phiên bản trên controller (`@Controller({ version })` / `@Version()` cấp class) hoặc từng handler (`@Version()`). Router tự đăng ký và khớp route theo phiên bản — hỗ trợ chiến lược URI, header, media type và custom.

::: info Phiên bản package và phiên bản API
Trang này nói về **phiên bản API** cho các route HTTP của bạn. Số phiên bản của chính các package Orbit (vd. `@galaxy-stack/orbit-core 0.4.1`) theo luồng phát hành changeset mô tả ở [Phát hành & xuất bản](/vi/guide/architecture#phat-hanh-xuat-ban) — mỗi package được version trong monorepo và xuất bản từ repository riêng `galaxy-orbit/orbit-<name>`.
:::

## Bắt đầu nhanh

Bật versioning ngay sau khi tạo app và trước `listen()`. Lời gọi trả về chính app (chainable); không truyền tham số sẽ bật **URI versioning** với prefix mặc định `v` (mặc định của NestJS):

```typescript
import { OrbitFactory, Controller, Get, Version } from '@galaxy-stack/orbit-core';

@Controller('users')
@Version('1')
export class UsersV1Controller {
  @Get()
  findAll() {
    return { version: 1, users: [] };
  }
}

@Controller('users')
@Version('2')
export class UsersV2Controller {
  @Get()
  findAll() {
    return { version: 2, data: { users: [], meta: {} } };
  }
}

const app = await OrbitFactory.create(AppModule);
app.enableVersioning(); // URI versioning, prefix "v": /v1/users, /v2/users
await app.listen(3000);
```

`enableVersioning(options?)` trả về instance ứng dụng nên có thể chain:

```typescript
await (await OrbitFactory.create(AppModule))
  .enableVersioning({ type: VersioningType.HEADER, header: 'X-API-Version' })
  .listen(3000);
```

Xem cấu hình đang chạy bằng `app.getVersioningManager()` (`VersioningManager` hoặc `null`) và `app.getVersioningOptions()` (options đã áp mặc định, hoặc `null`).

## Các loại phiên bản

`VersioningType` là object hằng: `URI: 'uri'`, `HEADER: 'header'`, `MEDIA_TYPE: 'media'`, `CUSTOM: 'custom'`. Chuỗi literal (`'uri'`, `'header'`, `'media'`, `'custom'`) cũng được chấp nhận.

```typescript
import { VersioningType } from '@galaxy-stack/orbit-core';

// URI: /v1/users, /v2/users (mặc định)
app.enableVersioning({ type: VersioningType.URI, prefix: 'v' });

// Header: X-API-Version: 1 (không phân biệt hoa thường nhờ Headers API)
app.enableVersioning({ type: VersioningType.HEADER, header: 'X-API-Version' });

// Media type: Accept: application/json; version=2
app.enableVersioning({ type: VersioningType.MEDIA_TYPE, key: 'version' });

// Extractor tùy chỉnh: trả chuỗi/mảng phiên bản (hoặc null/undefined nếu không có)
app.enableVersioning({
  type: VersioningType.CUSTOM,
  extractor: (request) => request.headers.get('X-Version') ?? undefined,
});
```

| Tùy chọn | Kiểu | Mặc định | Ghi chú |
|---|---|---|---|
| `type` | `'uri' \| 'header' \| 'media' \| 'custom'` | `'uri'` | Chiến lược tách và khớp phiên bản. |
| `defaultVersion` | `string \| string[]` | — | Phiên bản áp cho route không khai báo metadata. |
| `prefix` | `string \| false` | `'v'` | Prefix đoạn URI; `false` (hoặc chuỗi rỗng) đăng ký đoạn số trần (`/1/users`). |
| `header` | `string` | `'X-API-Version'` | Header được đọc ở chế độ `header`. |
| `key` | `string` | `'version'` | Tham số media-type được parse ở chế độ `media`. Chấp nhận key kiểu Nest kết thúc bằng `=` (vd. `'v='`). |
| `extractor` | `(request: Request) => string \| string[] \| null \| undefined` | — | Tách phiên bản request ở chế độ `custom`. Extractor ném lỗi được pipeline lỗi xử lý (HTTP 500) thay vì làm sập server. |

**Dạng media-type được chấp nhận**: dạng tham số `application/json; version=2` / `application/json;v=1` (với `key: 'version'` hoặc `key: 'v='`), dạng key trần cũ `;version=2`, và dạng compact `;version2` / `;v1`.

## Phiên bản Controller

`@Controller({ path, version })` và `@Version(...)` cấp class đều ghi `VERSION_METADATA` lên class controller và áp cho mọi route của nó. `@Version()` cấp handler sẽ ghi đè phiên bản controller.

```typescript
import { Controller, Get, Version, VERSION_NEUTRAL } from '@galaxy-stack/orbit-core';

@Controller({ path: 'users', version: '1' })
export class UsersController {
  @Get()
  findAll() { /* v1 */ }

  @Get(':id')
  @Version('2') // ghi đè '1' của controller
  findOne() { /* v2 */ }
}

@Controller('health')
@Version(VERSION_NEUTRAL)
export class HealthController {
  @Get()
  check() { return { status: 'ok' }; }
}
```

Phiên bản có thể là chuỗi hoặc mảng không rỗng: `@Version(['2', '3'])` (hoặc `version: ['2', '3']`) đăng ký mọi phiên bản được liệt kê.

## Phiên bản cấp phương thức

Các handler khác nhau trên cùng path có thể phục vụ phiên bản khác nhau. Router duyệt candidate theo thứ tự đăng ký và dispatch tới **candidate đầu tiên khớp phiên bản** của request:

```typescript
@Controller('users')
export class UsersController {
  @Get()
  @Version('1')
  findAllV1() {
    return this.usersService.findAllLegacy();
  }

  @Get()
  @Version('2')
  findAllV2() {
    return this.usersService.findAll();
  }
}
```

Với URI versioning chúng đăng ký thành `/v1/users` và `/v2/users`; với header/media-type versioning cả hai cùng ở `/users` và phiên bản của request chọn handler. Request có phiên bản không tồn tại hoặc không khớp nhận **404** (không fallback sang phiên bản khác).

## Cách route được đăng ký và khớp

- **URI versioning** chèn đoạn phiên bản trước path controller: controller `users` + `@Version('1')` → `/v1/users`; mảng phiên bản đăng ký một path cho mỗi phiên bản; `VERSION_NEUTRAL` và route không khai báo giữ ở path gốc (`/users`). Phiên bản nằm ngay trong path đã đăng ký nên không có filter phiên bản thêm lúc request.
- **Header, media-type và custom versioning** giữ một path cho mỗi route; từng candidate được lọc bằng `matchesRequestVersion(requestVersion, routeVersion)`.
- **Luật khớp request** (header/media/custom): route không khai báo và `VERSION_NEUTRAL` đi qua với mọi phiên bản request (hoặc không có); phiên bản tường minh yêu cầu request có phiên bản khớp (giao nhau với mảng). Nếu request **không** gửi phiên bản, nó không bao giờ fallback về `defaultVersion` — mặc định đã được gắn vào phiên bản hiệu lực của route. Phiên bản không tồn tại/không khớp trả **404**.
- **Biên URI**: với `defaultVersion: '1'`, controller không khai báo phiên bản được nâng lên `/v1/...` và path trần trả 404 (hành vi NestJS). `VERSION_NEUTRAL` ở lại path gốc — `/neut` trả lời, `/v1/neut` thì không. Phiên bản chuỗi rỗng (`@Version('')`) được coi là không version và đi qua với mọi request; mảng phiên bản rỗng (`@Version([])`) không đăng ký path URI nào (404) và ở chế độ header/media/custom không bao giờ khớp request (404).
- **Middleware**: `app.use(mw, { forRoutes, exclude })` khớp cả pathname gốc và pathname đã bỏ phiên bản khi URI versioning đang bật, nên `forRoutes(SomeController)` vẫn áp cho `/v1/...`; path đã bỏ chỉ được xét khi pathname gốc khớp một route đã đăng ký. Dưới global prefix, mẫu khai báo theo path controller (`/users`) cũng khớp `/api/users`, còn mẫu ghi kèm prefix khớp path gốc.
- **Thứ tự**: định tuyến resolve path → method → candidate theo thứ tự; candidate đầu tiên khớp path, phiên bản và (khi route có ràng buộc host) `Host` sẽ thắng. Fallback cho route tham số, wildcard và `ALL` dùng cùng vị từ phiên bản và host. Xem [Định tuyến theo Host](/vi/guide/controllers#host-based-routing).

## Global Prefix

Gắn mọi route dưới một tiền tố đường dẫn toàn cục bằng `app.setGlobalPrefix(prefix, options?)`. Lời gọi có thể chain (trả về application) và kết hợp với API versioning:

```typescript
const app = await OrbitFactory.create(AppModule);
app
  .setGlobalPrefix('api')
  .enableVersioning(); // /api/v1/users, /api/v2/users
await app.listen(3000);
```

Thứ tự ghép route theo NestJS: **global prefix → tiền tố phiên bản URI → path controller → path method**. `@Controller('users')` + `@Get(':id')` với `setGlobalPrefix('api')` và URI version `'1'` được phục vụ tại `/api/v1/users/:id`. Prefix được chuẩn hóa: thêm `/` đầu khi thiếu và bỏ `/` cuối, nên `'api'`, `'/api'` và `'api/'` tương đương.

### Loại trừ Route

`options.exclude` giữ các route được chọn ở path không có prefix. Phần tử là chuỗi path hoặc object `{ path, method }`:

```typescript
import { RequestMethod } from '@galaxy-stack/orbit-core';

app.setGlobalPrefix('api', {
  exclude: [
    'health',                                              // GET /health và mọi method trên path đó
    { path: 'metrics', method: RequestMethod.GET },        // chỉ GET /metrics
    { path: 'webhooks', method: 'POST' },                  // method dạng chuỗi cũng được
  ],
});
```

- Chuỗi thuần loại trừ mọi method trên path đó; `{ path, method }` chỉ loại trừ method đó (tên method dạng chuỗi hoặc giá trị `RequestMethod`; mảng hoặc `RequestMethod.ALL` loại trừ mọi method).
- Path loại trừ được khớp **không** gồm global prefix và **không** gồm tiền tố phiên bản URI, giống NestJS: ghi path controller đúng như bạn khai báo. Khi URI versioning bật, loại trừ `'health'` trên route `@Controller('health')` có version giữ route ở `/v1/health` (tiền tố phiên bản vẫn áp, bỏ global prefix); route health không version ở lại `/health`.
- `getRoutes()` và middleware `forRoutes`/`exclude` phản ánh prefix: path route do `getRoutes()` trả về bao gồm global prefix, nên devtools, khớp middleware và liệt kê route khớp với thứ thực sự được phục vụ. Hãy gọi `setGlobalPrefix()` trước `listen()` — nó áp lại prefix cho mọi route đã đăng ký và dựng lại route index (route thêm sau qua `setRoutes()` cũng được gắn prefix, dùng path gốc đã khai báo của route).
- Truy vấn cho tooling: `getGlobalPrefix()` trả prefix (`''` khi chưa đặt) và `getGlobalPrefixOptions()` trả `{ exclude?: [...] }` (object rỗng khi chưa đặt). `createDocument` và `setup(..., { useGlobalPrefix: true })` của Swagger đọc tự động; truyền `ignoreGlobalPrefix: true` hoặc `globalPrefix` tường minh để ghi đè.

## Phiên bản trung lập

```typescript
import { Controller, Get, VERSION_NEUTRAL } from '@galaxy-stack/orbit-core';

@Controller('health')
@Version(VERSION_NEUTRAL)
export class HealthController {
  @Get()
  check() {
    return { status: 'ok' };
  }
}
```

`VERSION_NEUTRAL` là một `Symbol` khớp mọi phiên bản. Với URI versioning route giữ nguyên path gốc không version; với header/media-type/custom, một `VERSION_NEUTRAL` đơn lẻ đi qua dù request có hay không có phiên bản. Trong mảng, phần tử neutral chỉ nhận request **không** có phiên bản, còn khi request có phiên bản thì phải khớp một trong các phần tử tường minh (vd. `['1', VERSION_NEUTRAL]` khớp v1 và request không version; mảng chỉ chứa `VERSION_NEUTRAL` chỉ khớp request không version).

## VersioningManager độc lập

Router sở hữu một `VersioningManager` khi versioning được bật (`app.getVersioningManager()`), và singleton `versioningManager` vẫn được export từ `@galaxy-stack/orbit-core` cho wiring tùy chỉnh hoặc test. Nó có `configure(options)`, `getOptions()`, `extractVersion(request)`, `extractRequestVersion(request)`, `stripVersionFromUri(request)`, `stripVersionFromPath(pathname)`, `stripLeadingVersionFromPath(pathname)`, `matchVersion(requestVersion, handlerVersion)`, `matchesRequestVersion(requestVersion, handlerVersion)` và `buildVersionedPath(basePath, version)`.

```typescript
import { VersioningManager, VersioningType } from '@galaxy-stack/orbit-core';

const versioning = new VersioningManager();
versioning.configure({ type: VersioningType.URI, prefix: 'v', defaultVersion: '1' });

versioning.extractRequestVersion(request);       // string | string[] | null
versioning.stripVersionFromUri(request);         // { path: '/users', version: '1' }
versioning.matchesRequestVersion('1', '1');      // true
versioning.buildVersionedPath('/users', '1');    // '/v1/users'
```

Các helper `normalizeRequestVersion`, `resolveEffectiveVersion` và `expandVersionedRoutePaths` được export cùng `VersioningType`, `VersioningManager`, `RequestVersion`, `VersioningOptions`, `ResolvedVersioningOptions`, `Version`, `VERSION_METADATA` và `VERSION_NEUTRAL`. `@Version()` và `@Controller({ version })` cũng có sẵn từ `@galaxy-stack/orbit-common`.

## Khác biệt so với NestJS

- **Định tuyến theo Host được hỗ trợ** — `@Controller({ host })` và `@Get({ path, host })` giới hạn route theo header `Host` (mẫu chính xác, `:param` và wildcard `*`, không phân biệt hoa thường, bỏ port) và tham số host khớp được expose qua `@HostParam()`. Versioning và lọc host kết hợp: request phải khớp host, path, method và version. Xem [Định tuyến theo Host](/vi/guide/controllers#host-based-routing).
- **`setGlobalPrefix()` được hỗ trợ kèm `exclude`** — cùng thứ tự ghép route NestJS (prefix → URI version → controller → method path) và `exclude` nhận chuỗi hoặc `{ path, method }`; xem [Global Prefix](#global-prefix).
- **Không có lọc host trong tùy chọn versioning** — bản thân versioning không bao giờ chặn theo `Host` (host là chiều định tuyến riêng), và không có shortcut đăng ký route `app.get()`.
- **Dạng extractor tùy chỉnh** — `extractor(request)` trả `string`, `string[]`, hoặc `null`/`undefined` (giá trị rỗng nghĩa là "không có phiên bản").
- **Parse media-type là tập mở rộng** — dạng `key: 'v='` của Nest cùng dạng cũ `;version=2` / `;version2` đều parse được.
- **`@Controller` không có tùy chọn `scope`** — controller phạm vi request theo phạm vi phụ thuộc của nó (xem [Tiêm phụ thuộc](/vi/guide/dependency-injection)); phiên bản API dùng `version` hoặc `@Version()`.
