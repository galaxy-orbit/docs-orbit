# Ủy quyền

Kiểm soát truy cập dựa trên vai trò và quyền trong Orbit.

## Kiểm soát truy cập dựa trên vai trò (RBAC)

`@galaxy-stack/orbit-auth` đã export sẵn `Roles(...roles)`, `ROLES_METADATA` và `Public()`; nếu muốn tự định nghĩa metadata key thì dùng `SetMetadata` từ `orbit-core` / `orbit-common`:

```typescript
import { SetMetadata } from '@galaxy-stack/orbit-common';

export const ROLES_KEY = 'roles';
export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);
```

## Guard vai trò

`Reflector` được export từ cả `orbit-core` và `orbit-common`; container tự resolve khi inject:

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

Lưu ý: `CanActivate` của core nhận `ExecutionContext`; `getHandler()`/`getClass()`/`switchToHttp()` đều có trên context mà pipeline truyền vào.

```typescript
import { Controller, Get, Delete, Param, UseGuards } from '@galaxy-stack/orbit-core';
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

## Truy cập dựa trên quyền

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

## Ủy quyền dựa trên chính sách

Không có decorator `@User()`; dùng `@CurrentUser()` của `orbit-auth` hoặc đọc `request.user`:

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

Xem thêm [Guard](/vi/guide/guards) và [@galaxy-stack/orbit-auth](/vi/packages/auth).
