# Authorization

Role-based and permission-based access control in Orbit.

## Role-Based Access Control (RBAC)

`@galaxy-stack/orbit-auth` already exports `Roles(...roles)`, `ROLES_METADATA` and `Public()`. To define your own metadata key, use `SetMetadata` from `orbit-core` / `orbit-common`:

```typescript
import { SetMetadata } from '@galaxy-stack/orbit-common';

export const ROLES_KEY = 'roles';
export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);
```

## Roles Guard

`Reflector` is exported from both `orbit-core` and `orbit-common`; the container resolves it automatically when injected:

```typescript
import { Injectable, CanActivate, ExecutionContext } from '@galaxy-stack/orbit-core';
import { Reflector } from '@galaxy-stack/orbit-core';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>('roles', [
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

Note: core's `CanActivate` receives an `ExecutionContext`; `getHandler()`/`getClass()`/`switchToHttp()` are all available on the context the pipeline passes in.

```typescript
import { Get, Delete, Param, UseGuards } from '@galaxy-stack/orbit-core';
import { Roles } from '@galaxy-stack/orbit-auth';

@Controller('admin')
@UseGuards(AuthGuard, RolesGuard)
export class AdminController {
  @Get('users')
  @Roles('admin')
  getUsers() {
    return this.usersService.findAll();
  }

  @Delete('users/:id')
  @Roles('admin', 'moderator')
  deleteUser(@Param('id') id: string) {
    return this.usersService.delete(id);
  }
}
```

## Permission-Based Access

```typescript
import { SetMetadata } from '@galaxy-stack/orbit-common';
import { Injectable, CanActivate, ExecutionContext } from '@galaxy-stack/orbit-core';

export const PERMISSIONS_KEY = 'permissions';
export const RequirePermissions = (...permissions: string[]) =>
  SetMetadata(PERMISSIONS_KEY, permissions);

@Injectable()
export class PermissionsGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const required = this.reflector.getAllAndOverride<string[]>(PERMISSIONS_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (!required) return true;
    const user = context.switchToHttp().getRequest<{ user?: { permissions?: string[] } }>().user;

    return required.every((p) => user?.permissions?.includes(p));
  }
}
```

## Policy-Based Authorization

There is no `@User()` decorator; use `@CurrentUser()` from `orbit-auth` or read `request.user`:

```typescript
import { Controller, Put, Param, Body, ForbiddenException } from '@galaxy-stack/orbit-core';
import { CurrentUser } from '@galaxy-stack/orbit-auth';

@Injectable()
export class PostPolicy {
  canUpdate(user: User, post: Post): boolean {
    return post.authorId === user.id || user.roles?.includes('admin');
  }

  canDelete(user: User, post: Post): boolean {
    return user.roles?.includes('admin');
  }
}

@Put(':id')
async updatePost(
  @Param('id') id: string,
  @Body() data: UpdatePostDto,
  @CurrentUser() user: User,
) {
  const post = await this.postsService.findById(id);

  if (!this.postPolicy.canUpdate(user, post)) {
    throw new ForbiddenException();
  }

  return this.postsService.update(id, data);
}
```

See also [Guards](/guide/guards) and [@galaxy-stack/orbit-auth](/packages/auth).
