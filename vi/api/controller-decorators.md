# Decorator Controller

Decorator để định nghĩa controller và metadata của chúng. Tất cả đều được export từ cả `@galaxy-stack/orbit-core` và `@galaxy-stack/orbit-common`.

## @Controller

Đánh dấu một class là controller với tiền tố route, mẫu Host và phiên bản API tùy chọn.

```typescript
import { Controller } from '@galaxy-stack/orbit-core';

@Controller()
export class AppController {}

@Controller('users')
export class UsersController {}

@Controller({ path: 'api/v1/users', host: 'api.example.com' })
export class ApiUsersController {}
```

### Tùy chọn

| Tùy chọn | Kiểu | Mô tả |
|----------|------|------|
| `path` | string | Tiền tố route (tùy chọn) |
| `host` | string \| string[] | Mẫu host cho mọi route của controller. Router khớp header `Host` (không phân biệt hoa thường, bỏ port): chính xác (`admin.example.com`), tham số (`:sub.example.com` — đúng một nhãn) hoặc wildcard (`*.example.com` — nhiều nhãn). Request không khớp rơi xuống route kế tiếp hoặc `404`. Tham số khớp được expose qua `@HostParam()`. |
| `version` | string \| string[] \| `VERSION_NEUTRAL` | Phiên bản API cho mọi route của controller (`@Version()` cấp handler ghi đè). Cần `app.enableVersioning()` — xem [Phiên bản API](/vi/guide/versioning). |

`@Controller` không có tùy chọn `scope`. Controller phạm vi request theo phạm vi phụ thuộc của nó (xem [Tiêm phụ thuộc](/vi/guide/dependency-injection)); phiên bản API khai báo bằng `@Controller({ version })` hoặc `@Version()`.

## @UseGuards

Áp dụng guard cho controller hoặc phương thức. Mọi guard phải cho phép yêu cầu; thứ tự toàn cục → controller → phương thức.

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

Áp dụng interceptor cho controller hoặc phương thức. Interceptor dùng Promise (`next.handle(): Promise<T>`).

```typescript
import { Controller, UseInterceptors } from '@galaxy-stack/orbit-core';

@Controller('users')
@UseInterceptors(LoggingInterceptor, TransformInterceptor)
export class UsersController {}
```

## @UsePipes

Áp dụng pipe cho controller hoặc phương thức. Pipe chạy cho mọi tham số của mọi route trong phạm vi, nên hãy dùng tùy chọn `scope` của `ValidationPipe`/`ZodValidationPipe` khi handler trộn `@Param`, `@Query` và `@Body`.

```typescript
import { Controller, UsePipes } from '@galaxy-stack/orbit-core';
import { ValidationPipe } from '@galaxy-stack/orbit-validation';

@Controller('users')
@UsePipes(new ValidationPipe({ transform: true, scope: 'body' }))
export class UsersController {}
```

## @UseFilters

Áp dụng bộ lọc ngoại lệ. Bộ lọc có `@Catch(...types)` chỉ xử lý lỗi khớp kiểu.

```typescript
import { Controller, UseFilters } from '@galaxy-stack/orbit-core';

@Controller('users')
@UseFilters(HttpExceptionFilter)
export class UsersController {}
```

## @Version

Khai báo phiên bản API mà controller/phương thức phục vụ. `@Version` lưu `VERSION_METADATA` lên class hoặc handler; router đọc metadata này khi `app.enableVersioning()` được bật (`@Version` cấp method ghi đè `@Controller({ version })` / `@Version()` cấp class). Xem [Phiên bản API](/vi/guide/versioning).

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

Đánh dấu module là toàn cục, tương đương `@Module({ global: true })`. Provider của module toàn cục được đăng ký cho toàn ứng dụng.

```typescript
import { Global, Module } from '@galaxy-stack/orbit-core';

@Global()
@Module({ providers: [ConfigService], exports: [ConfigService] })
export class ConfigModule {}
```
