# @galaxy-stack/orbit-common

Shared decorators, pipes, exceptions, execution contracts and security helpers for Orbit applications. `@galaxy-stack/orbit-core` re-exports most of these so apps can import from either package.

## Installation

```bash
bun add @galaxy-stack/orbit-common
```

## HTTP Exceptions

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
  HttpException,
} from '@galaxy-stack/orbit-common';

throw new NotFoundException('User not found');
throw new BadRequestException('Invalid input');
throw new UnauthorizedException();
```

All extend `HttpException` (status code + JSON body); `HttpException` itself is re-exported from core too.

## Built-in Pipes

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

Parameter decorators take `(data?, ...pipes)`; pass a field name (or `undefined`) before inline pipes. To validate a whole body use `@UsePipes(new ZodValidationPipe(schema, 'body'))` (see [Validation](/guide/validation)).

## File Upload

```typescript
import { UploadedFile, FileInterceptor } from '@galaxy-stack/orbit-common';

@Post('upload')
@UseInterceptors(FileInterceptor('file'))
upload(@UploadedFile() file: File) {
  return { filename: file.name, size: file.size };
}
```

## Decorators Re-exported by Core

- `Controller`, `Get`, `Post`, `Put`, `Patch`, `Delete`, `Options`, `Head`, `All`, `HttpCode`, `Header`, `Redirect`, `Render`
- `Module`, `Global`, `Injectable`, `Inject`, `Optional`, `SetMetadata`, `UseGuards`, `UsePipes`, `UseInterceptors`, `UseFilters`, `Catch`
- `Param`, `Query`, `Body`, `Headers`, `Req`, `Request`, `Res`, `Response`, `Ip`, `Session`, `HostParam`, `UploadedFile`, `UploadedFiles`, `createParamDecorator`, `getParamMetadata`, `getRouteParamMetadata`
- `Transform`, `Trim`, `ToInt`, `ToFloat`, `ToNumber`, `ToBoolean`, `ToDate`, `ToLowerCase`, `ToUpperCase`, `ToArray`, `DefaultValue`, `applyTransforms`
- `Version`, `VERSION_METADATA`, `VERSION_NEUTRAL`
- Tokens: `APP_GUARD`, `APP_PIPE`, `APP_INTERCEPTOR`, `APP_FILTER`, `APP_ENHANCER_TOKENS`, `CACHE_MANAGER`, `REQUEST`

`SetMetadata` + `Reflector` example:

```typescript
import { SetMetadata, Reflector, type CanActivate, type ExecutionContext, Injectable } from '@galaxy-stack/orbit-common';

export const Roles = (...roles: string[]) => SetMetadata('roles', roles);

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext) {
    const roles = this.reflector.get<string[]>('roles', context.getHandler());
    // check roles against the current user...
  }
}

@Get()
@Roles('admin', 'moderator')
adminOnly() {}
```

## Execution Contracts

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

`OrbitInterceptor<T, R>` (aliases `NestInterceptor`, `GalaxyInterceptor`) is Promise-based:

```typescript
interface OrbitInterceptor<T = any, R = any> {
  intercept(context: ExecutionContext, next: CallHandler<T>): Promise<R> | R;
}
```

## Security Helpers

- `buildSecureHeaders(options?)`, `applySecureHeaderRecord(response, record)`, `withSecureHeaders(handler, options?)` — helmet-style headers (enabled by default in `OrbitFactory.create` unless `security: false`)
- `SecureHeaderOptions` — customize individual headers

## Exports

```typescript
// Exceptions
export {
  HttpException, BadRequestException, UnauthorizedException, ForbiddenException, NotFoundException,
  MethodNotAllowedException, NotAcceptableException, ConflictException, GoneException,
  PayloadTooLargeException, UnsupportedMediaTypeException, UnprocessableEntityException,
  InternalServerErrorException, NotImplementedException, BadGatewayException,
  ServiceUnavailableException, GatewayTimeoutException,
};

// Pipes
export {
  ParseIntPipe, ParseFloatPipe, ParseBoolPipe, ParseArrayPipe, ParseEnumPipe, ParseUUIDPipe,
  DefaultValuePipe, TrimPipe, ValidationPipe, ZodValidationPipe, createZodDto,
};

// Execution contracts
export {
  ExecutionContext, ArgumentsHost, HttpArgumentsHost, RpcArgumentsHost, WsArgumentsHost,
  ArgumentMetadata, CanActivate, OrbitInterceptor, NestInterceptor, PipeTransform, ExceptionFilter, CallHandler,
};

// Module / middleware contracts
export {
  ModuleMetadata, DynamicModule, ModuleImport, ForwardReference, forwardRef,
  NestModule, MiddlewareConsumer, MiddlewareConfigProxy, RouteInfo, RouteInfoOrController, RequestMethod,
  NestMiddleware, Reflector,
};

// Tokens & helpers
export {
  APP_GUARD, APP_PIPE, APP_INTERCEPTOR, APP_FILTER, APP_ENHANCER_TOKENS, CACHE_MANAGER, REQUEST,
  isAppEnhancerToken, getMetadata, SetMetadata,
  buildSecureHeaders, applySecureHeaderRecord, withSecureHeaders,
  Scope, Type, InjectionToken,
};
```

See [Argument metadata](/api/param-decorators), [Pipeline interfaces](/api/pipeline-interfaces) and [Module interfaces](/api/module-interfaces).
