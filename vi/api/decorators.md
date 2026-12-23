# Tham chiếu Decorator

Tham chiếu đầy đủ cho tất cả decorator Orbit. Mọi decorator dưới đây được export từ cả `@galaxy-stack/orbit-core` và `@galaxy-stack/orbit-common` trừ khi có ghi chú; import từ gói nào cũng tương đương.

## Decorator Module & Class

### @Module

Định nghĩa một module với các phụ thuộc của nó.

```typescript
import { Module } from '@galaxy-stack/orbit-core';

@Module({
  imports: [OtherModule],      // Module cần import (class, DynamicModule, forwardRef, factory lười)
  controllers: [MyController], // Controller HTTP
  providers: [MyService],      // Provider có thể tiêm (class, useClass, useValue, useFactory, useExisting)
  exports: [MyService],        // Provider chia sẻ (metadata; được thực thi khi bật strictModuleBoundaries)
  global: true,                // Tùy chọn: tương đương @Global()
})
class MyModule {}
```

### @Global

Đánh dấu module là toàn cục (provider của nó được đăng ký cho toàn ứng dụng). `@Module({ global: true })` tương đương.

```typescript
import { Global, Module } from '@galaxy-stack/orbit-core';

@Global()
@Module({
  providers: [ConfigService],
  exports: [ConfigService],
})
class ConfigModule {}
```

### @Controller

Khai báo một class là controller HTTP.

```typescript
@Controller()              // Không có tiền tố
@Controller('users')       // Với tiền tố
@Controller({ path: 'users', host: 'admin.example.com' }) // chỉ route cho Host đó
```

## Decorator Route

### Phương thức HTTP

```typescript
@Get()                    // GET /
@Get('path')              // GET /path
@Get(':id')               // GET /:id
@Get('files/*')           // chỉ wildcard ở cuối
@Get({ path: 'stats', host: ':sub.example.com' }) // mẫu host cấp route

@Post()
@Put()
@Patch()
@Delete()
@Options()
@Head()
@All()                    // Mọi phương thức
```

### @HttpCode

Đặt mã trạng thái thành công (không bao giờ ghi đè status lỗi `>= 400`).

```typescript
@Post()
@HttpCode(201)
create() {}
```

### @Header

Đặt header phản hồi; dùng nhiều lần sẽ cộng dồn.

```typescript
@Get()
@Header('Cache-Control', 'max-age=3600')
@Header('X-Custom', 'value')
getData() {}
```

### @Redirect

Chuyển hướng phản hồi. Được request handler thực thi: URL tĩnh trả `Location` với status đã cho (bỏ qua body handler, giữ `@Header()`); `@Redirect()` với URL rỗng dùng giá trị handler trả về (chuỗi URL hoặc `{ url | location, statusCode }`).

```typescript
@Get('old')
@Redirect('/new', 301)
redirect() { return {}; }

@Get('dynamic')
@Redirect()
dynamicRedirect() { return { url: '/target', statusCode: 302 }; }
```

### @Render

Render template qua hook `render` truyền vào `OrbitFactory.create(AppModule, { render })`. Không có hook, route trả `501` JSON với thông báo rõ ràng.

```typescript
@Get()
@Render('index')
index() {
  return { title: 'Home' };
}
```

## Decorator Tham số

### Dữ liệu Yêu cầu

```typescript
@Get(':id')
handler(
  @Param() params: Record<string, string>,   // Toàn bộ tham số đường dẫn
  @Param('id') id: string,                   // Một tham số đường dẫn
  @Query() query: Record<string, string>,    // Toàn bộ tham số truy vấn
  @Query('page') page: string,               // Một tham số truy vấn
  @Query('page', new DefaultValuePipe('1'), ParseIntPipe) page: number, // Pipe inline
  @Body() body: object,                      // Nội dung yêu cầu
  @Body('name') name: string,                // Thuộc tính body
  @Headers() headers: Record<string, string>,// Toàn bộ header
  @Headers('auth') auth: string,             // Một header (không phân biệt hoa thường)
  @Ip() ip: string,                          // Đầu tiên của x-forwarded-for hoặc 'unknown'
  @HostParam('host') host: string,           // Host / hostname / nhãn sub-domain
  @Session() session: Record<string, any>,   // Object session theo yêu cầu
  @UploadedFile('file') file: File,          // File multipart (parse FormData lười)
  @UploadedFiles('docs') docs: File[],       // Nhiều file multipart
) {}
```

### Đối tượng Yêu cầu/Phản hồi

```typescript
@Get()
handler(
  @Req() request: Request,        // Web Request gốc (@Request là alias)
  @Res() response: OrbitResponse, // Controller phản hồi: status/header/json/send/redirect
) {}
```

Trả `Response` trực tiếp sẽ thắng; trả giá trị sẽ serialize bình thường; trả `undefined` với `@Res()` sẽ gửi `OrbitResponse` đã buffer (hoặc `204` nếu chưa gửi gì).

### Decorator Tùy chỉnh

```typescript
const CurrentUser = createParamDecorator((data: string | undefined, ctx: ExecutionContext) => {
  const request = ctx.switchToHttp().getRequest<{ user?: Record<string, any> }>();
  return data ? request.user?.[data] : request.user;
});

@Get()
handler(@CurrentUser() user: User) {}
```

## Decorator Có thể tiêm

### @Injectable

Đánh dấu class có thể tiêm và đặt vòng đời.

```typescript
@Injectable()
class MyService {}

@Injectable({ scope: Scope.REQUEST })
class RequestScopedService {}

@Injectable({ scope: Scope.TRANSIENT })
class TransientService {}
```

### @Inject

Tiêm theo token (class, chuỗi hoặc symbol).

```typescript
constructor(
  @Inject('CONFIG') config: Config,
  @Inject(DATABASE_TOKEN) db: Database,
) {}
```

### @Optional

Đánh dấu phụ thuộc tùy chọn (inject `undefined` khi thiếu).

```typescript
constructor(
  @Optional() logger?: LoggerService,
) {}
```

## Decorator Pipeline

### @UseGuards

Áp dụng guard class hoặc instance; guard chạy toàn cục → controller → phương thức. Kết quả `false` trả `403`.

```typescript
@UseGuards(AuthGuard)
@UseGuards(AuthGuard, RolesGuard)
```

### @UsePipes

Áp dụng pipe; chúng chạy cho mọi tham số trong phạm vi (dùng `scope` của validation khi trộn loại tham số).

```typescript
@UsePipes(ValidationPipe)
@UsePipes(new ValidationPipe({ transform: true, scope: 'body' }))
```

### @UseInterceptors

Áp dụng interceptor dùng Promise; interceptor đăng ký đầu tiên là lớp ngoài cùng.

```typescript
@UseInterceptors(LoggingInterceptor)
@UseInterceptors(CacheInterceptor, TransformInterceptor)
```

### @UseFilters

Áp dụng bộ lọc ngoại lệ. `@Catch(...types)` giới hạn loại lỗi mà bộ lọc xử lý.

```typescript
@UseFilters(HttpExceptionFilter)
```

### @Catch

Khai báo loại ngoại lệ mà bộ lọc xử lý. `@Catch(HttpException)` khớp `instanceof HttpException`; `@Catch()` hoặc không có `@Catch` bắt mọi lỗi.

```typescript
@Catch(HttpException, BadRequestException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) { /* ... */ }
}
```

## Decorator Metadata

### @SetMetadata / Reflector

Gắn metadata tùy chỉnh lên class hoặc phương thức và đọc bằng `Reflector` (có thể inject).

```typescript
import { SetMetadata, Injectable, type CanActivate, type ExecutionContext } from '@galaxy-stack/orbit-core';
import { Reflector } from '@galaxy-stack/orbit-core';

export const Roles = (...roles: string[]) => SetMetadata('roles', roles);

@Get()
@Roles('admin')
adminOnly() {}

@Injectable()
class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}
  canActivate(context: ExecutionContext) {
    const roles = this.reflector.getAllAndOverride<string[]>('roles', [
      context.getHandler(),
      context.getClass(),
    ]);
    return !roles || roles.length > 0;
  }
}
```

### applyDecorators / mixin

`applyDecorators(...decorators)` gộp decorator class, method, property hoặc parameter thành một decorator tái sử dụng (kiểu NestJS; tôn trọng replacement, nên method decorator trả descriptor mới sẽ truyền cho decorator kế tiếp):

```typescript
import { applyDecorators, SetMetadata, UseGuards } from '@galaxy-stack/orbit-core';

export const AdminOnly = () =>
  applyDecorators(SetMetadata('role', 'admin'), UseGuards(RolesGuard));

@Get()
@AdminOnly()
adminOnly() {}
```

`mixin(Class)` gắn `@Injectable()` và đặt tên duy nhất cho class — hữu ích cho class trả về từ factory module động (`forRoot()`), nơi NestJS dùng cùng helper. Cả hai được export từ `@galaxy-stack/orbit-common` và được `@galaxy-stack/orbit-core` re-export. `HttpStatus` (enum trạng thái tương thích NestJS) cũng được export từ cả hai package.

## Vòng đời

```typescript
class MyService implements OnModuleInit, OnApplicationBootstrap, OnApplicationShutdown, OnModuleDestroy {
  onModuleInit() {}
  onApplicationBootstrap() {}
  onApplicationShutdown(signal?: string) {}
  onModuleDestroy() {}
}
```

## Decorator Phiên bản

### @Version

Khai báo phiên bản API mà controller hoặc handler phục vụ. Ghi `VERSION_METADATA` lên handler (`@Version` cấp method ghi đè controller) hoặc class; router áp dụng khi gọi `app.enableVersioning()`. Xem [Phiên bản API](/vi/guide/versioning).

```typescript
@Controller('users')
class UserController {
  @Get()
  @Version('1')
  findAllV1() {}

  @Get()
  @Version('2')
  findAllV2() {}

  @Get()
  @Version(VERSION_NEUTRAL)
  findAllNeutral() {}
}
```
