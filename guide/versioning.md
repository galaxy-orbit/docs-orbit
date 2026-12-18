# API Versioning

Orbit implements **NestJS-compatible API versioning** for HTTP routes: enable it on the application with `app.enableVersioning()`, then declare versions on controllers (`@Controller({ version })` / class-level `@Version()`) or individual handlers (`@Version()`). The router registers and matches versioned routes for you — URI, header, media-type and custom strategies are supported.

::: info Package releases vs API versions
This page covers **API versioning** of your HTTP routes. The version numbers of the Orbit packages themselves (e.g. `@galaxy-stack/orbit-core 0.3.2`) follow the changeset release flow described in [Release & publishing](/guide/architecture#release-publishing) — each package is versioned in the monorepo and published from its standalone `galaxy-orbit/orbit-<name>` repository.
:::

## Quick Start

Enable versioning right after creating the app and before `listen()`. The call is chainable; with no arguments it enables **URI versioning** with the default `v` prefix (the NestJS default):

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

`enableVersioning(options?)` returns the application instance, so it can be chained:

```typescript
await (await OrbitFactory.create(AppModule))
  .enableVersioning({ type: VersioningType.HEADER, header: 'X-API-Version' })
  .listen(3000);
```

Inspect the active configuration with `app.getVersioningManager()` (the `VersioningManager` or `null`) and `app.getVersioningOptions()` (resolved options with defaults applied, or `null`).

## Versioning Types

`VersioningType` is a constant object: `URI: 'uri'`, `HEADER: 'header'`, `MEDIA_TYPE: 'media'`, `CUSTOM: 'custom'`. The string literals (`'uri'`, `'header'`, `'media'`, `'custom'`) are accepted too.

```typescript
import { VersioningType } from '@galaxy-stack/orbit-core';

// URI: /v1/users, /v2/users (default)
app.enableVersioning({ type: VersioningType.URI, prefix: 'v' });

// Header: X-API-Version: 1 (case-insensitive via the Headers API)
app.enableVersioning({ type: VersioningType.HEADER, header: 'X-API-Version' });

// Media type: Accept: application/json; version=2
app.enableVersioning({ type: VersioningType.MEDIA_TYPE, key: 'version' });

// Custom extractor: return a version string/array (or null/undefined for none)
app.enableVersioning({
  type: VersioningType.CUSTOM,
  extractor: (request) => request.headers.get('X-Version') ?? undefined,
});
```

| Option | Type | Default | Notes |
|---|---|---|---|
| `type` | `'uri' \| 'header' \| 'media' \| 'custom'` | `'uri'` | Strategy used to extract and match versions. |
| `defaultVersion` | `string \| string[]` | — | Version applied to routes without explicit metadata. |
| `prefix` | `string \| false` | `'v'` | URI segment prefix; `false` (or an empty string) registers bare numeric segments (`/1/users`). |
| `header` | `string` | `'X-API-Version'` | Header inspected in `header` mode. |
| `key` | `string` | `'version'` | Media-type parameter parsed in `media` mode. Nest-style keys ending in `=` (e.g. `'v='`) are accepted. |
| `extractor` | `(request: Request) => string \| string[] \| null \| undefined` | — | Extract the request version in `custom` mode. A throwing extractor is handled by the error pipeline (HTTP 500) instead of crashing the server. |

**Media-type forms accepted**: the parameter form `application/json; version=2` / `application/json;v=1` (with `key: 'version'` or `key: 'v='`), the legacy bare-key form `;version=2`, and the compact form `;version2` / `;v1`.

## Controller Versioning

`@Controller({ path, version })` and a class-level `@Version(...)` both write `VERSION_METADATA` on the controller class and apply to every route it declares. A handler-level `@Version()` overrides the controller version.

```typescript
import { Controller, Get, Version, VERSION_NEUTRAL } from '@galaxy-stack/orbit-core';

@Controller({ path: 'users', version: '1' })
export class UsersController {
  @Get()
  findAll() { /* v1 */ }

  @Get(':id')
  @Version('2') // overrides the controller's '1'
  findOne() { /* v2 */ }
}

@Controller('health')
@Version(VERSION_NEUTRAL)
export class HealthController {
  @Get()
  check() { return { status: 'ok' }; }
}
```

Versions may be a string or a non-empty array: `@Version(['2', '3'])` (or `version: ['2', '3']`) registers every listed version.

## Method-Level Versioning

Different handlers on the same path can serve different versions. The router walks candidates in registration order and dispatches to the **first candidate whose version matches** the request:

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

Under URI versioning these register as `/v1/users` and `/v2/users`; under header/media-type versioning both live at `/users` and the request version selects the handler. A request with an unknown or non-matching version receives **404** (there is no fallback to another version).

## How Routes Are Registered and Matched

- **URI versioning** inserts the version segment before the controller path: controller `users` + `@Version('1')` → `/v1/users`; array versions register one path per version; `VERSION_NEUTRAL` and unversioned routes stay at the base path (`/users`). The version is part of the registered path, so there is no extra version filter at request time.
- **Header, media-type and custom versioning** keep one path per route; each candidate is filtered by `matchesRequestVersion(requestVersion, routeVersion)`.
- **Request matching rules** (header/media/custom): unversioned routes and `VERSION_NEUTRAL` pass for any request version (or none); an explicit version requires a supplied request version that matches (intersects for arrays). If the request supplies **no** version, it never falls back to `defaultVersion` — the default is already baked into the route's effective version. An unknown or non-matching version returns **404**.
- **URI edge cases**: with `defaultVersion: '1'`, controllers declared without any version are promoted to `/v1/...` and the plain path returns 404 (NestJS behaviour). `VERSION_NEUTRAL` stays at the base path — `/neut` answers, `/v1/neut` does not. An empty-string version (`@Version('')`) is treated as unversioned and passes for any request; an empty version array (`@Version([])`) registers no URI paths (404) and, in header/media/custom mode, never matches a request (404).
- **Middleware**: `app.use(mw, { forRoutes, exclude })` matches both the raw pathname and the version-stripped pathname when URI versioning is active, so `forRoutes(SomeController)` still applies to `/v1/...`; the stripped path is only considered when the raw pathname resolves to a registered route.
- **Order**: routing resolves path → method → ordered candidates; the first candidate whose path and version match wins. The fallback for param, wildcard and `ALL` routes uses the same version predicate.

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

`VERSION_NEUTRAL` is a `Symbol` that matches every version. Under URI versioning the route stays unversioned at its base path; under header/media-type/custom versioning a single `VERSION_NEUTRAL` passes whether or not the request supplies a version. In an array, neutral entries only accept requests **without** a version, while a supplied version must match one of the explicit entries (e.g. `['1', VERSION_NEUTRAL]` matches v1 and unversioned requests; an array containing only `VERSION_NEUTRAL` matches unversioned requests only).

## Standalone VersioningManager

The router owns a `VersioningManager` once versioning is enabled (`app.getVersioningManager()`), and the `versioningManager` singleton remains exported from `@galaxy-stack/orbit-core` for custom wiring or tests. It exposes `configure(options)`, `getOptions()`, `extractVersion(request)`, `extractRequestVersion(request)`, `stripVersionFromUri(request)`, `stripVersionFromPath(pathname)`, `stripLeadingVersionFromPath(pathname)`, `matchVersion(requestVersion, handlerVersion)`, `matchesRequestVersion(requestVersion, handlerVersion)` and `buildVersionedPath(basePath, version)`.

```typescript
import { VersioningManager, VersioningType } from '@galaxy-stack/orbit-core';

const versioning = new VersioningManager();
versioning.configure({ type: VersioningType.URI, prefix: 'v', defaultVersion: '1' });

versioning.extractRequestVersion(request);       // string | string[] | null
versioning.stripVersionFromUri(request);         // { path: '/users', version: '1' }
versioning.matchesRequestVersion('1', '1');      // true
versioning.buildVersionedPath('/users', '1');    // '/v1/users'
```

Helper functions `normalizeRequestVersion`, `resolveEffectiveVersion` and `expandVersionedRoutePaths` are exported alongside `VersioningType`, `VersioningManager`, `RequestVersion`, `VersioningOptions`, `ResolvedVersioningOptions`, `Version`, `VERSION_METADATA` and `VERSION_NEUTRAL`. `@Version()` and `@Controller({ version })` are also available from `@galaxy-stack/orbit-common`.

## NestJS Differences

- **No `setGlobalPrefix()`** — Orbit does not implement a global route prefix; put the prefix in `@Controller('api/users')` or add middleware.
- **No host-based route filtering** — `@Controller({ host })` is stored as metadata only (enforced in a guard/middleware or via `@HostParam()`), and versioning does not gate on Host.
- **Custom extractor shape** — `extractor(request)` returns a `string`, `string[]`, or `null`/`undefined` (empty values mean "no version").
- **Media-type parsing is a superset** — Nest's `key: 'v='` form and the legacy `;version=2` / `;version2` forms all parse.
- **`@Controller` has no `scope` option** — request-scoped controllers follow the scope of their dependencies (see [Dependency Injection](/guide/dependency-injection)); API versions use `version` or `@Version()`.
