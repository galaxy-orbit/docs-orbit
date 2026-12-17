# Guard

Guard xác định xem một yêu cầu có được xử lý bởi trình xử lý route hay không. Chúng thường được sử dụng cho xác thực và ủy quyền.

## Guard cơ bản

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

    // Xác thực token
    return this.validateToken(token);
  }

  private async validateToken(token: string): Promise<boolean> {
    return true;
  }
}
```

Guard trả `false` tạo ra `403 Forbidden`. Guard cũng có thể ném `HttpException` (ví dụ `UnauthorizedException`) — status của ngoại lệ đó được dùng. Guard được resolve qua container nếu đã đăng ký provider (nên constructor injection hoạt động); ngược lại Orbit tự khởi tạo trực tiếp.

## Sử dụng Guard

### Cấp độ Controller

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

### Cấp độ Phương thức

```typescript
@Controller('users')
export class UserController {
  @Get()
  findAll() {
    return []; // Công khai
  }

  @Get('profile')
  @UseGuards(AuthGuard)
  getProfile() {
    return {}; // Được bảo vệ
  }
}
```

### Guard toàn cục

Có hai cách tương thích NestJS để đăng ký guard toàn cục:

1. **Provider `APP_GUARD`** — được thu thập từ mọi module trong cây (module gốc trước, rồi các import theo chiều sâu). Hỗ trợ `useClass`, `useValue`, `useFactory`, `useExisting` và dạng class viết tắt; `useValue`/`useFactory` có thể trả một instance hoặc mảng instance. Được resolve qua DI ở mỗi yêu cầu.

```typescript
import { Module, APP_GUARD } from '@galaxy-stack/orbit-core';
import { ThrottlerGuard } from '@galaxy-stack/orbit-throttler';

@Module({
  providers: [
    { provide: APP_GUARD, useClass: AuthGuard },
    // nhiều provider APP_GUARD trong cùng module hoặc module khác đều được thu thập
    // ThrottlerModule cung cấp ThrottlerGuard đã cấu hình: dùng useExisting thay vì useClass
    { provide: APP_GUARD, useExisting: ThrottlerGuard },
  ],
})
export class AppModule {}
```

2. **`app.useGlobalGuards(...guards)`** — gọi trực tiếp trên `OrbitApplication` trước khi có yêu cầu. Nhận class hoặc instance (cả mảng), trả về app để chain, và chạy sau toàn bộ guard `APP_GUARD`.

```typescript
const app = await BunFactory.create(AppModule);
app.useGlobalGuards(new AuthGuard(), LoggingGuard);
await app.listen(3000);
```

`app.getGlobalEnhancers()` trả ảnh chụp các enhancer toàn cục đã đăng ký (token + instance) — hữu ích khi kiểm thử.

## Kiểm soát truy cập dựa trên vai trò

`@galaxy-stack/orbit-auth` có sẵn `Roles(...roles)` và `@Public()`; để tự định nghĩa metadata hãy dùng `SetMetadata`:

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

Sử dụng:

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

## Guard xác thực JWT

`@galaxy-stack/orbit-auth` cung cấp sẵn `JwtAuthGuard` (được `AuthModule.forRoot` đăng ký), đọc header `Authorization: Bearer <token>`, xác minh bằng `JwtService`, gắn `request.user` và thực thi `@Public()` / `@Roles(...)`:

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

`JwtAuthGuard` ném `UnauthorizedException` (401) khi thiếu/sai token và `ForbiddenException` (403) khi sai vai trò. Xem [@galaxy-stack/orbit-auth](/vi/packages/auth) cho cách khởi tạo độc lập và các tùy chọn.

## Kết hợp nhiều Guard

Guard thực thi theo thứ tự và tất cả phải trả `true` (hoặc ném `HttpException`):

```typescript
@UseGuards(AuthGuard, RolesGuard, ThrottlerGuard)
@Controller('protected')
export class ProtectedController {}
```

## Thứ tự thực thi Guard

1. Guard toàn cục: provider `APP_GUARD` (theo thứ tự thu thập), rồi instance `app.useGlobalGuards()`
2. Guard cấp controller (`@UseGuards` trên lớp)
3. Guard cấp phương thức (`@UseGuards` trên handler)

```typescript
const app = await BunFactory.create(AppModule);
app.useGlobalGuards(new LoggingGuard()); // chạy đầu tiên

@UseGuards(AuthGuard) // rồi guard controller
@Controller('users')
export class UserController {
  @Get(':id')
  @UseGuards(OwnerGuard) // cuối cùng là guard phương thức
  findOne() {}
}
```

Guard cũng có thể đặt header phản hồi qua `context.getResponse()` (`setHeader(name, value)` / `header(name, value)` trên `OrbitResponse` của từng request); các header đó được gộp vào response cuối, kể cả từ chối 401/403 và ngoại lệ ném ra (vd. header rate-limit và `Retry-After`).

Guard cũng chạy cho resolver và subscription GraphQL — `APP_GUARD`, `app.useGlobalGuards()`, `guards` cấp module và `@UseGuards()` trên resolver được `GraphQLHandler` thực thi với `ExecutionContext` kiểu GraphQL (`getType() === 'graphql'`); xem [Guard và interceptor GraphQL](/vi/guide/graphql#guard-va-interceptor).

Xem [api/pipeline-interfaces](/vi/api/pipeline-interfaces) cho hợp đồng `CanActivate` / `ExecutionContext`.
