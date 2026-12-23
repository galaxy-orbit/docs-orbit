# Controller Decorators

Decorators for defining controllers and their metadata. All of them are exported from both `@galaxy-stack/orbit-core` and `@galaxy-stack/orbit-common`.

## @Controller

Mark a class as a controller with an optional route prefix, Host pattern and API version.

```typescript
import { Controller } from '@galaxy-stack/orbit-core';

@Controller()
export class AppController {}

@Controller('users')
export class UsersController {}

@Controller({ path: 'api/v1/users', host: 'api.example.com' })
export class ApiUsersController {}
```

### Options

| Option | Type | Description |
|--------|------|-------------|
| `path` | string | Route prefix (optional) |
| `host` | string \| string[] | Host pattern(s) for every route of the controller. The router matches the `Host` header (case-insensitive, port ignored): exact (`admin.example.com`), parameterized (`:sub.example.com` — exactly one label) or wildcard (`*.example.com` — multi-label). Non-matching requests fall through to the next route or `404`. Matched parameters are exposed through `@HostParam()`. |
| `version` | string \| string[] \| `VERSION_NEUTRAL` | API version(s) for every route in the controller (a handler-level `@Version()` overrides it). Requires `app.enableVersioning()` — see [API Versioning](/guide/versioning). |

`@Controller` has no `scope` option. Request-scoped controllers follow the scope of their dependencies (see [Dependency Injection](/guide/dependency-injection)); API versions are declared with `@Controller({ version })` or `@Version()`.

## @UseGuards

Apply guards to a controller or method. All guards must allow the request; they run in order global → controller → method.

```typescript
import { Controller, Get, UseGuards } from '@galaxy-stack/orbit-core';
import { AuthGuard } from './auth.guard';

@Controller('users')
@UseGuards(AuthGuard)
export class UsersController {}

@Controller('posts')
export class PostsController {
  @Get()
  @UseGuards(AuthGuard)
  findAll() {}
}
```

## @UseInterceptors

Apply interceptors to a controller or method. Interceptors are promise-based (`next.handle(): Promise<T>`).

```typescript
import { Controller, UseInterceptors } from '@galaxy-stack/orbit-core';

@Controller('users')
@UseInterceptors(LoggingInterceptor, TransformInterceptor)
export class UsersController {}
```

## @UsePipes

Apply pipes to a controller or method. Pipes run for every parameter of every route in scope, so use the `scope` option of `ValidationPipe`/`ZodValidationPipe` when a handler mixes `@Param`, `@Query` and `@Body`.

```typescript
import { Controller, UsePipes } from '@galaxy-stack/orbit-core';
import { ValidationPipe } from '@galaxy-stack/orbit-validation';

@Controller('users')
@UsePipes(new ValidationPipe({ transform: true, scope: 'body' }))
export class UsersController {}
```

## @UseFilters

Apply exception filters. Filters decorated with `@Catch(...types)` only handle matching errors.

```typescript
import { Controller, UseFilters } from '@galaxy-stack/orbit-core';

@Controller('users')
@UseFilters(HttpExceptionFilter)
export class UsersController {}
```

## @Version

Declare the API version(s) a controller or route handles. `@Version` stores `VERSION_METADATA` on the class or handler; the router reads it when `app.enableVersioning()` is active (a method-level `@Version` overrides `@Controller({ version })` / class-level `@Version`). See [API Versioning](/guide/versioning).

```typescript
import { Controller, Version, VERSION_NEUTRAL } from '@galaxy-stack/orbit-core';

@Controller('users')
@Version('1')
export class UsersV1Controller {}

@Controller('health')
@Version(VERSION_NEUTRAL)
export class HealthController {}
```

## @Global

Marks a module class as global, equivalent to `@Module({ global: true })`. Providers of a global module are registered for the whole application.

```typescript
import { Global, Module } from '@galaxy-stack/orbit-core';

@Global()
@Module({ providers: [ConfigService], exports: [ConfigService] })
export class ConfigModule {}
```
