# @galaxy-stack/orbit-common

Decorator dùng chung, pipe, ngoại lệ, hợp đồng thực thi và tiện ích bảo mật cho ứng dụng Orbit. `@galaxy-stack/orbit-core` re-export phần lớn các mục này nên app có thể import từ một trong hai package.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-common
```

## Ngoại lệ HTTP

```typescript
import {
  BadRequestException,
  UnauthorizedException,
  ForbiddenException,
  NotFoundException,
  MethodNotAllowedException,
  NotAcceptableException,
  ConflictException,
  GoneException,
  PayloadTooLargeException,
  UnsupportedMediaTypeException,
  UnprocessableEntityException,
  InternalServerErrorException,
  NotImplementedException,
  BadGatewayException,
  ServiceUnavailableException,
  GatewayTimeoutException,
  RequestTimeoutException,
  PreconditionFailedException,
  ImATeapotException,
  MisdirectedException,
  LockedException,
  FailedDependencyException,
  HttpVersionNotSupportedException,
  HttpException,
} from '@galaxy-stack/orbit-common';
import { HttpStatus } from '@galaxy-stack/orbit-common';

throw new NotFoundException('Không tìm thấy người dùng');
throw new BadRequestException('Dữ liệu không hợp lệ');
throw new UnauthorizedException();
```

Tất cả mở rộng `HttpException` (status code + body JSON) và cũng được re-export từ `@galaxy-stack/orbit-core`. `HttpStatus` là enum mã trạng thái tương thích NestJS (vd. `HttpStatus.OK`, `HttpStatus.CREATED`, `HttpStatus.I_AM_A_TEAPOT`), import được từ cả hai package. `IntrinsicException` đánh dấu lỗi tầng ứng dụng mà filter mặc định không log.

## Pipe tích hợp

`ParseIntPipe`, `ParseFloatPipe`, `ParseBoolPipe`, `ParseArrayPipe`, `ParseEnumPipe`, `ParseUUIDPipe`, `DefaultValuePipe`, `TrimPipe`, `ValidationPipe`, `ZodValidationPipe`.

```typescript
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {
  return { id }; // number
}

@Get()
findAll(
  @Query('page', new DefaultValuePipe(1), ParseIntPipe) page: number,
  @Query('active', ParseBoolPipe) active: boolean,
  @Query('ids', ParseArrayPipe) ids: string[],
) {
  return { page, active, ids };
}

@Post()
create(@Body('name', TrimPipe) name: string) {
  return { name };
}
```

Decorator tham số hỗ trợ dạng viết tắt NestJS v12: tên trường (`@Body('name', TrimPipe)`), pipe đầu tiên (`@Body(new ZodValidationPipe(schema))`), nhiều pipe, hoặc túi options (`@Body({ pipes, schema })`). Dạng tường minh `(data?, ...pipes)` vẫn hoạt động. Muốn xác thực cả body dùng `@UsePipes(new ZodValidationPipe(schema, 'body'))` (xem [Xác thực](/vi/guide/validation)).

## Tải lên tệp

```typescript
import { UploadedFile, FileInterceptor } from '@galaxy-stack/orbit-common';

@Post('upload')
@UseInterceptors(FileInterceptor('file'))
upload(@UploadedFile() file: File) {
  return { filename: file.name, size: file.size };
}
```

## Decorator được core re-export

- `Controller`, `Get`, `Post`, `Put`, `Patch`, `Delete`, `Options`, `Head`, `All`, `HttpCode`, `Header`, `Redirect`, `Render`
- `Module`, `Global`, `Injectable`, `Inject`, `Optional`, `SetMetadata`, `UseGuards`, `UsePipes`, `UseInterceptors`, `UseFilters`, `Catch`, `applyDecorators`, `mixin`
- `Param`, `Query`, `Body`, `Headers`, `Req`, `Request`, `Res`, `Response`, `Ip`, `Session`, `HostParam`, `UploadedFile`, `UploadedFiles`, `createParamDecorator`, `getParamMetadata`, `getRouteParamMetadata`
- `Transform`, `Trim`, `ToInt`, `ToFloat`, `ToNumber`, `ToBoolean`, `ToDate`, `ToLowerCase`, `ToUpperCase`, `ToArray`, `DefaultValue`, `applyTransforms`
- `Version`, `VERSION_METADATA`, `VERSION_NEUTRAL`
- Token: `APP_GUARD`, `APP_PIPE`, `APP_INTERCEPTOR`, `APP_FILTER`, `APP_ENHANCER_TOKENS`, `CACHE_MANAGER`, `REQUEST`
- `HttpStatus`, các lớp exception ở trên, `forwardRef`/`isForwardReference` (cùng shape với core; import `forwardRef` từ core là chuẩn)
- `applyDecorators(...decorators)` gộp decorator class/method/property/parameter thành một (tôn trọng replacement); `mixin(Class)` gắn `@Injectable()` và đặt tên duy nhất cho class dùng trong factory module động

Ví dụ `SetMetadata` + `Reflector`:

```typescript
import { SetMetadata, Reflector, type CanActivate, type ExecutionContext, Injectable } from '@galaxy-stack/orbit-common';

export const Roles = (...roles: string[]) => SetMetadata('roles', roles);

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext) {
    const roles = this.reflector.get<string[]>('roles', context.getHandler());
    // so khớp role với người dùng hiện tại...
  }
}

@Get()
@Roles('admin', 'moderator')
adminOnly() {}
```

## Hợp đồng thực thi

```typescript
interface ExecutionContext {
  switchToHttp(): HttpArgumentsHost;
  switchToRpc(): RpcArgumentsHost;
  switchToWs(): WsArgumentsHost;
  getArgs<T extends any[] = any[]>(): T;
  getType<T extends string = string>(): T;
  getHandler(): Function;
  getClass(): Function;
  getNext?(): Function;
}

interface HttpArgumentsHost {
  getRequest<T = Request>(): T;
  getResponse<T = Response>(): T;
  getNext(): Function;
}

interface ArgumentMetadata {
  type: 'body' | 'query' | 'param' | 'custom';
  metatype?: Type<unknown>;
  data?: string;
}
```

`OrbitInterceptor<T, R>` (alias `NestInterceptor`, `GalaxyInterceptor`) dựa trên Promise:

```typescript
interface OrbitInterceptor<T = any, R = any> {
  intercept(context: ExecutionContext, next: CallHandler<T>): Promise<R> | R;
}
```

## Tiện ích bảo mật

- `buildSecureHeaders(options?)`, `applySecureHeaderRecord(response, record)`, `withSecureHeaders(handler, options?)` — header kiểu helmet (bật mặc định trong `OrbitFactory.create` trừ khi `security: false`)
- `SecureHeaderOptions` — tùy chỉnh từng header

## Xuất khẩu

```typescript
// Ngoại lệ & mã trạng thái
export {
  HttpException, HttpStatus, IntrinsicException,
  BadRequestException, UnauthorizedException, ForbiddenException, NotFoundException,
  MethodNotAllowedException, NotAcceptableException, ConflictException, GoneException,
  PayloadTooLargeException, UnsupportedMediaTypeException, UnprocessableEntityException,
  InternalServerErrorException, NotImplementedException, BadGatewayException,
  ServiceUnavailableException, GatewayTimeoutException,
  RequestTimeoutException, PreconditionFailedException, ImATeapotException, MisdirectedException,
  LockedException, FailedDependencyException, HttpVersionNotSupportedException,
};

// Pipe
export {
  ParseIntPipe, ParseFloatPipe, ParseBoolPipe, ParseArrayPipe, ParseEnumPipe, ParseUUIDPipe,
  DefaultValuePipe, TrimPipe, ValidationPipe, ZodValidationPipe, createZodDto,
};

// Hợp đồng thực thi
export {
  ExecutionContext, ArgumentsHost, HttpArgumentsHost, RpcArgumentsHost, WsArgumentsHost,
  ArgumentMetadata, CanActivate, OrbitInterceptor, NestInterceptor, PipeTransform, ExceptionFilter, CallHandler,
};

// Hợp đồng module / middleware
export {
  ModuleMetadata, DynamicModule, ModuleImport, ForwardReference, forwardRef,
  NestModule, MiddlewareConsumer, MiddlewareConfigProxy, RouteInfo, RouteInfoOrController, RequestMethod,
  NestMiddleware, Reflector,
};

// Token & helper
export {
  APP_GUARD, APP_PIPE, APP_INTERCEPTOR, APP_FILTER, APP_ENHANCER_TOKENS, CACHE_MANAGER, REQUEST,
  isAppEnhancerToken, getMetadata, SetMetadata, applyDecorators, mixin,
  buildSecureHeaders, applySecureHeaderRecord, withSecureHeaders,
  Scope, Type, InjectionToken,
};
```

Xem [Metadata tham số](/vi/api/param-decorators), [Interface pipeline](/vi/api/pipeline-interfaces) và [Interface module](/vi/api/module-interfaces).
