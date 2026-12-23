# Bộ lọc ngoại lệ

Bộ lọc ngoại lệ xử lý các lỗi được ném ra trong quá trình xử lý yêu cầu và chuyển đổi chúng thành phản hồi HTTP phù hợp.

## Ngoại lệ tích hợp

Mọi ngoại lệ HTTP được định nghĩa trong `@galaxy-stack/orbit-common` và re-export từ `@galaxy-stack/orbit-core`. Mọi ngoại lệ kế thừa `HttpException` với `getStatus()`, `getResponse()` và `toJSON()`; pipeline chuyển ngoại lệ không được xử lý thành JSON `{ statusCode, message }`.

```typescript
import {
  BadRequestException,
  UnauthorizedException,
  ForbiddenException,
  NotFoundException,
  ConflictException,
  InternalServerErrorException,
} from '@galaxy-stack/orbit-core';

@Get(':id')
findOne(@Param('id') id: string) {
  const user = this.userService.findOne(id);

  if (!user) {
    throw new NotFoundException(`Người dùng ${id} không tìm thấy`);
  }

  return user;
}
```

Có sẵn (đều import được từ cả `orbit-common` và `orbit-core`): `BadRequestException` (400), `UnauthorizedException` (401), `ForbiddenException` (403), `NotFoundException` (404), `MethodNotAllowedException` (405), `NotAcceptableException` (406), `RequestTimeoutException` (408), `ConflictException` (409), `GoneException` (410), `PreconditionFailedException` (412), `PayloadTooLargeException` (413), `UnsupportedMediaTypeException` (415), `ImATeapotException` (418), `MisdirectedException` (421), `UnprocessableEntityException` (422), `LockedException` (423), `FailedDependencyException` (424), `InternalServerErrorException` (500), `NotImplementedException` (501), `BadGatewayException` (502), `ServiceUnavailableException` (503), `GatewayTimeoutException` (504), `HttpVersionNotSupportedException` (505). Constructor của `HttpException` là `(response: string | object, status: number)`.

`HttpStatus` (enum tương thích NestJS, vd. `HttpStatus.OK`, `HttpStatus.CREATED`, `HttpStatus.I_AM_A_TEAPOT`) được export từ cả hai package, nên `@HttpCode(HttpStatus.ACCEPTED)` và exception tùy chỉnh tránh được số ma thuật. `IntrinsicException` (cũng được export) đánh dấu lỗi tầng ứng dụng mà filter mặc định không log; `applyDecorators(...)` gộp nhiều decorator (vd. `@Catch(...)` + `@Injectable()`, hoặc metadata + guard) thành một decorator tái sử dụng.

## Khớp @Catch

`@Catch(...types)` khai báo loại lỗi mà bộ lọc xử lý:

- `@Catch(HttpException)` — khớp lỗi `instanceof HttpException` (gồm mọi lớp con)
- `@Catch(BadRequestException, ValidationException)` — khớp bất kỳ kiểu nào được liệt kê
- `@Catch()` hoặc không có `@Catch` — bắt mọi lỗi
- Bộ lọc không khớp bị bỏ qua và bộ lọc kế tiếp được thử; nếu không bộ lọc nào khớp, ánh xạ mặc định chạy (`HttpException` → status của nó, ngược lại `500 Internal Server Error`)

Điều này áp dụng cho bộ lọc toàn cục, controller và phương thức. Bộ lọc chạy theo thứ tự toàn cục → controller → phương thức; bộ lọc đầu tiên trả về `Response` (hoặc giá trị khác `undefined`, sẽ được serialize) thắng.

::: tip Ghi chú phiên bản
Khớp kiểu `@Catch` có từ `@galaxy-stack/orbit-core` **0.3.0**: bộ lọc có kiểu khai báo không khớp sẽ bị bỏ qua, còn `@Catch()` rỗng/không có `@Catch` là bắt mọi. **`orbit-core@0.2.4` và các bản trước đó đã phát hành** bỏ qua metadata `@Catch`: mọi bộ lọc gắn vào đều chạy cho mọi ngoại lệ theo thứ tự đăng ký. Nếu nhắm tới ≤ 0.2.4 — hoặc muốn một bộ lọc chạy giống nhau trên cả hai — hãy viết `@Catch()` (bắt mọi) kèm kiểm tra `instanceof` và `return undefined` để đi tiếp; mẫu này chạy đúng trên cả bản cũ và mới. Kiểm tra phiên bản đang cài bằng `orbit_environment` (MCP) hoặc trong `package.json`.
:::

## Bộ lọc ngoại lệ tùy chỉnh

`ExceptionFilter.catch(exception, host)` nhận `ExecutionContext` của pipeline (cài `ArgumentsHost`):

```typescript
import { Catch, HttpException, type ExceptionFilter, type ArgumentsHost } from '@galaxy-stack/orbit-core';

@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const request = host.switchToHttp().getRequest<Request>();
    const status = exception.getStatus();

    return new Response(
      JSON.stringify({
        statusCode: status,
        timestamp: new Date().toISOString(),
        path: new URL(request.url).pathname,
        message: exception.message,
      }),
      {
        status,
        headers: { 'Content-Type': 'application/json' },
      },
    );
  }
}
```

`host` là `ExecutionContext` của core: có `switchToHttp()`, `getRequest()`, `getResponse()`, `getHandler()`, `getClass()`, `getArgs()`, `getArgByIndex()` và `getType()`. `ArgumentsHost` là interface chia sẻ trong `@galaxy-stack/orbit-common` (cũng được re-export qua type export của `@galaxy-stack/orbit-core`).

## Sử dụng Bộ lọc ngoại lệ

### Cấp độ Phương thức

```typescript
@Get()
@UseFilters(HttpExceptionFilter)
findAll() {
  return [];
}
```

### Cấp độ Controller

```typescript
@Controller('users')
@UseFilters(HttpExceptionFilter)
export class UserController {}
```

### Bộ lọc toàn cục

```typescript
// 1. Provider APP_FILTER (thu thập từ mọi module; useClass/useValue/useFactory/useExisting)
import { Module, APP_FILTER } from '@galaxy-stack/orbit-core';

@Module({
  providers: [{ provide: APP_FILTER, useClass: AllExceptionsFilter }],
})
export class AppModule {}

// 2. Gọi trực tiếp
const app = await BunFactory.create(AppModule);
app.useGlobalFilters(new AllExceptionsFilter());
await app.listen(3000);
```

## Bắt tất cả các ngoại lệ

```typescript
@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const request = host.switchToHttp().getRequest<Request>();

    const status = exception instanceof HttpException ? exception.getStatus() : 500;
    const message = exception instanceof Error ? exception.message : 'Lỗi máy chủ nội bộ';

    console.error('Ngoại lệ chưa xử lý:', exception);

    return new Response(
      JSON.stringify({
        statusCode: status,
        message,
        timestamp: new Date().toISOString(),
        path: new URL(request.url).pathname,
      }),
      {
        status,
        headers: { 'Content-Type': 'application/json' },
      },
    );
  }
}
```

## Bắt ngoại lệ cụ thể

```typescript
@Catch(BadRequestException)
export class ValidationExceptionFilter implements ExceptionFilter {
  catch(exception: BadRequestException, host: ArgumentsHost) {
    return new Response(
      JSON.stringify({
        statusCode: 400,
        message: 'Xác thực thất bại',
        errors: exception.getResponse(),
      }),
      { status: 400, headers: { 'Content-Type': 'application/json' } },
    );
  }
}
```

## Ngoại lệ tùy chỉnh

`HttpException` nhận `(response, status)`; `response` có thể là chuỗi hoặc object có `message` (các trường phụ như `code` được giữ trong `getResponse()`):

```typescript
export class BusinessException extends HttpException {
  constructor(public code: string, message: string, status: number = 400) {
    super({ message, code }, status);
  }
}

@Catch(BusinessException)
export class BusinessExceptionFilter implements ExceptionFilter {
  catch(exception: BusinessException, host: ArgumentsHost) {
    const body = exception.getResponse() as { message: string; code: string };
    return new Response(
      JSON.stringify({
        statusCode: exception.getStatus(),
        code: body.code,
        message: body.message,
      }),
      { status: exception.getStatus(), headers: { 'Content-Type': 'application/json' } },
    );
  }
}
```

## Bộ lọc ngoại lệ với DI

Bộ lọc là lớp được container resolve khi đăng ký provider (hoặc có `@Injectable()`), nên constructor injection hoạt động:

```typescript
@Catch(HttpException)
@Injectable()
export class HttpExceptionFilter implements ExceptionFilter {
  constructor(private logger: LoggerService) {}

  catch(exception: HttpException, host: ArgumentsHost) {
    this.logger.error('Ngoại lệ HTTP', exception, {
      status: exception.getStatus(),
      message: exception.message,
    });

    return new Response(
      JSON.stringify({ statusCode: exception.getStatus(), message: exception.message }),
      { status: exception.getStatus(), headers: { 'Content-Type': 'application/json' } },
    );
  }
}
```

Bộ lọc trả `undefined` để bộ lọc khớp kế tiếp (hoặc ánh xạ mặc định) xử lý lỗi.

Xem [api/pipeline-interfaces](/vi/api/pipeline-interfaces) cho hợp đồng `ExceptionFilter` / `ArgumentsHost`.
