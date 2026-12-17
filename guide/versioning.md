# API Versioning

Orbit provides `VersioningManager`, `@Version()` and `VERSION_NEUTRAL` to declare API versions.

::: info Package releases vs API versions
This page covers **API versioning** of your HTTP routes. The version numbers of the Orbit packages themselves (e.g. `@galaxy-stack/orbit-core 0.3.0`) follow the changeset release flow described in [Release & publishing](/guide/architecture#release-publishing) — each package is versioned in the monorepo and published from its standalone `galaxy-orbit/orbit-<name>` repository.
:::

## How Versioning Works Today

`VersioningManager` and the `versioningManager` singleton are exported from `@galaxy-stack/orbit-core`. `OrbitApplication` does **not** have `app.enableVersioning()` and the router does not automatically strip versions from URLs/headers yet — you configure the manager and apply it in your own middleware or guard:

```typescript
import { VersioningManager, VersioningType } from '@galaxy-stack/orbit-core';

const versioning = new VersioningManager();

versioning.configure({
  type: VersioningType.URI,
  prefix: 'v',        // /v1/users, /v2/users
  defaultVersion: '1',
});
```

## Versioning Types

`VersioningType` is a constant object: `URI: 'uri'`, `HEADER: 'header'`, `MEDIA_TYPE: 'media'`, `CUSTOM: 'custom'`. The string literals (`'uri'`, `'header'`, `'media'`) are accepted too.

```typescript
// URI: /v1/users, /v2/users
versioning.configure({ type: VersioningType.URI, prefix: 'v' });

// Header: X-API-Version: 1
versioning.configure({ type: VersioningType.HEADER, header: 'X-API-Version' });

// Media type: Accept: application/json; version=2
versioning.configure({ type: VersioningType.MEDIA_TYPE, key: 'version' });
```

`VersioningManager` exposes `configure(options)`, `extractVersion(request)`, `stripVersionFromUri(request)`, `stripVersionFromPath(pathname)`, `matchVersion(requestVersion, handlerVersion)`, `buildVersionedPath(basePath, version)` and `getOptions()`.

```typescript
import type { MiddlewareFunction } from '@galaxy-stack/orbit-core';

const versionMiddleware: MiddlewareFunction = async (request, next) => {
  const version = versioning.extractVersion(request);
  const { path } = versioning.stripVersionFromUri(request);
  // Inspect VERSION_METADATA on handlers / enforce version here.
  void version; void path;
  return next();
};
```

Applying the middleware to the application:

```typescript
const app = await BunFactory.create(AppModule);
app.use(versionMiddleware);
await app.listen(3000);
```

## Controller Versioning

`@Version(...versions)` stores `VERSION_METADATA` on the class or method:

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

## Method-Level Versioning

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

Because both handlers share the same method/path, the router matches the first one; separate controllers or handle `VERSION_METADATA`/`accept-version` in middleware instead.

## Version Neutral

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

`VERSION_NEUTRAL` is a `Symbol` that `matchVersion` treats as matching every version. Automatic router-level versioning is a known gap/roadmap item.
