# Phiên bản API

Orbit cung cấp `VersioningManager`, `@Version()` và `VERSION_NEUTRAL` để đánh dấu phiên bản API.

::: info Phiên bản package và phiên bản API
Trang này nói về **phiên bản API** cho các route HTTP của bạn. Số phiên bản của chính các package Orbit (vd. `@galaxy-stack/orbit-core 0.3.1`) theo luồng phát hành changeset mô tả ở [Phát hành & xuất bản](/vi/guide/architecture#phat-hanh-xuat-ban) — mỗi package được version trong monorepo và xuất bản từ repository riêng `galaxy-orbit/orbit-<name>`.
:::

## Cách hoạt động hiện tại

`VersioningManager` và singleton `versioningManager` được export từ `@galaxy-stack/orbit-core`. `OrbitApplication` hiện **không** có `app.enableVersioning()` và router chưa tự tách phiên bản từ URL/header — bạn cấu hình manager và áp dụng trong middleware hoặc guard của mình:

```typescript
import { VersioningManager, VersioningType } from '@galaxy-stack/orbit-core';

const versioning = new VersioningManager();

versioning.configure({
  type: VersioningType.URI,
  prefix: 'v',        // /v1/users, /v2/users
  defaultVersion: '1',
});
```

## Các loại phiên bản

`VersioningType` là object hằng: `URI: 'uri'`, `HEADER: 'header'`, `MEDIA_TYPE: 'media'`, `CUSTOM: 'custom'`. Chuỗi literal (`'uri'`, `'header'`, `'media'`) cũng được chấp nhận.

```typescript
// URI: /v1/users, /v2/users
versioning.configure({ type: VersioningType.URI, prefix: 'v' });

// Header: X-API-Version: 1
versioning.configure({ type: VersioningType.HEADER, header: 'X-API-Version' });

// Media type: Accept: application/json; version=2
versioning.configure({ type: VersioningType.MEDIA_TYPE, key: 'version' });
```

`VersioningManager` có `configure(options)`, `extractVersion(request)`, `stripVersionFromUri(request)`, `stripVersionFromPath(pathname)`, `matchVersion(requestVersion, handlerVersion)`, `buildVersionedPath(basePath, version)` và `getOptions()`.

```typescript
import type { MiddlewareFunction } from '@galaxy-stack/orbit-core';

const versionMiddleware: MiddlewareFunction = async (request, next) => {
  const version = versioning.extractVersion(request);
  const { path } = versioning.stripVersionFromUri(request);
  // Kiểm tra VERSION_METADATA trên handler / thực thi phiên bản tại đây.
  void version; void path;
  return next();
};
```

Gắn middleware vào ứng dụng:

```typescript
const app = await BunFactory.create(AppModule);
app.use(versionMiddleware);
await app.listen(3000);
```

## Phiên bản Controller

`@Version(...versions)` lưu metadata `VERSION_METADATA` trên lớp/phương thức:

```typescript
import { Controller, Get, Version } from '@galaxy-stack/orbit-core';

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
```

## Phiên bản cấp phương thức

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

Vì hai handler cùng method/path, router sẽ khớp route đầu tiên; hãy tách controller hoặc xử lý `VERSION_METADATA`/`accept-version` trong middleware.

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

`VERSION_NEUTRAL` là một `Symbol` mà `matchVersion` coi là khớp mọi phiên bản. Phiên bản tự động ở cấp router là khoảng trống/roadmap đã biết.
