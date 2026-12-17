# Guards

Guards decide whether a request reaches the route handler. They are commonly used for authentication and authorization.

## Basic Guard

```typescript
import { Injectable, type CanActivate, type ExecutionContext } from '@galaxy-stack/orbit-core';

@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean | Promise<boolean> {
    const request = context.switchToHttp().getRequest<Request>();
    const token = request.headers.get('authorization');

    if (!token) {
      return false;
    }

    // Validate token
    return this.validateToken(token);
  }

  private async validateToken(token: string): Promise<boolean> {
    return true;
  }
}
```

A guard returning `false` produces `403 Forbidden`. A guard may also throw an `HttpException` (for example `UnauthorizedException`) — its status is used. Guards are resolved through the container when registered (so constructor injection works); otherwise Orbit instantiates them directly.

## Using Guards

### Controller Level

```typescript
import { Controller, Get, UseGuards } from '@galaxy-stack/orbit-core';

@Controller('users')
@UseGuards(AuthGuard)
export class UserController {
  @Get()
  findAll() {
    return [];
  }
}
```

### Method Level

```typescript
@Controller('users')
export class UserController {
  @Get()
  findAll() {
    return []; // Public
  }

  @Get('profile')
  @UseGuards(AuthGuard)
  getProfile() {
    return {}; // Protected
  }
}
```

### Global Guards

There are two NestJS-compatible ways to register global guards:

1. **`APP_GUARD` provider** — collected from every module in the tree (root first, then imports depth-first). Supports `useClass`, `useValue`, `useFactory`, `useExisting` and class shorthand; `useValue`/`useFactory` may return an instance or an array of instances. Resolved through DI on each request.

```typescript
import { Module, APP_GUARD } from '@galaxy-stack/orbit-core';
import { ThrottlerGuard } from '@galaxy-stack/orbit-throttler';

@Module({
  providers: [
    { provide: APP_GUARD, useClass: AuthGuard },
    // multiple APP_GUARD providers in the same or different modules are all collected
    // ThrottlerModule provides a configured ThrottlerGuard: alias it instead of useClass
    { provide: APP_GUARD, useExisting: ThrottlerGuard },
  ],
})
export class AppModule {}
```

2. **`app.useGlobalGuards(...guards)`** — imperative, called on the `OrbitApplication` before requests arrive. Accepts classes or instances (also arrays), is chainable, and runs after all `APP_GUARD` guards.

```typescript
const app = await BunFactory.create(AppModule);
app.useGlobalGuards(new AuthGuard(), LoggingGuard);
await app.listen(3000);
```

`app.getGlobalEnhancers()` returns a snapshot of registered global enhancers (tokens + instances) — useful in tests.

## Role-Based Access Control

`@galaxy-stack/orbit-auth` ships `Roles(...roles)` and `@Public()`; to define your own metadata use `SetMetadata`:

```typescript
// roles.guard.ts
import { Injectable, type CanActivate, type ExecutionContext } from '@galaxy-stack/orbit-core';
import { Reflector, SetMetadata } from '@galaxy-stack/orbit-core';

export const ROLES_KEY = 'roles';
export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>(ROLES_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (!requiredRoles) {
      return true;
    }

    const request = context.switchToHttp().getRequest<{ user?: { roles?: string[] } }>();
    return requiredRoles.some((role) => request.user?.roles?.includes(role));
  }
}
```

Usage:

```typescript
import { Controller, Get, UseGuards } from '@galaxy-stack/orbit-core';
import { Roles } from '@galaxy-stack/orbit-auth';

@Controller('admin')
@UseGuards(AuthGuard, RolesGuard)
export class AdminController {
  @Get()
  @Roles('admin')
  adminOnly() {
    return { admin: true };
  }

  @Get('managers')
  @Roles('admin', 'manager')
  managersAndAdmins() {
    return { data: [] };
  }
}
```

## JWT Authentication Guard

`@galaxy-stack/orbit-auth` provides a built-in `JwtAuthGuard` (registered by `AuthModule.forRoot`) that reads the `Authorization: Bearer <token>` header, verifies the token with `JwtService`, sets `request.user`, and enforces `@Public()` / `@Roles(...)`:

```typescript
import { Controller, Get, UseGuards } from '@galaxy-stack/orbit-core';
import { JwtAuthGuard, CurrentUser, type JwtPayload } from '@galaxy-stack/orbit-auth';

@Controller('profile')
@UseGuards(JwtAuthGuard)
export class ProfileController {
  @Get()
  me(@CurrentUser() user: JwtPayload) {
    return user;
  }

  @Get('email')
  email(@CurrentUser('email') email: string) {
    return { email };
  }
}
```

`JwtAuthGuard` throws `UnauthorizedException` (401) for a missing/invalid token and `ForbiddenException` (403) for a role mismatch. See [@galaxy-stack/orbit-auth](/packages/auth) for standalone construction and options.

## Combining Multiple Guards

Guards execute in order and all must return `true` (or throw an `HttpException`):

```typescript
@UseGuards(AuthGuard, RolesGuard, ThrottlerGuard)
@Controller('protected')
export class ProtectedController {}
```

## Guard Execution Order

1. Global guards: `APP_GUARD` providers (collection order), then `app.useGlobalGuards()` instances
2. Controller guards (`@UseGuards` on the class)
3. Method guards (`@UseGuards` on the handler)

```typescript
const app = await BunFactory.create(AppModule);
app.useGlobalGuards(new LoggingGuard()); // runs first

@UseGuards(AuthGuard) // then controller guard
@Controller('users')
export class UserController {
  @Get(':id')
  @UseGuards(OwnerGuard) // finally method guard
  findOne() {}
}
```

A guard can also set response headers through `context.getResponse()` (`setHeader(name, value)` / `header(name, value)` on the per-request `OrbitResponse`); those headers are merged into the final response, including 401/403 rejections and thrown exceptions (e.g. rate-limit headers and `Retry-After`).

Guards also run for GraphQL resolvers and subscriptions — `APP_GUARD`, `app.useGlobalGuards()`, module `guards` and resolver `@UseGuards()` are executed by `GraphQLHandler` with a GraphQL `ExecutionContext` (`getType() === 'graphql'`); see [GraphQL guards and interceptors](/guide/graphql#guards-and-interceptors).

See [api/pipeline-interfaces](/api/pipeline-interfaces) for the `CanActivate` / `ExecutionContext` contracts.
