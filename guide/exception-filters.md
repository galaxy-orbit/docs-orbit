# Exception Filters

Exception filters handle errors thrown during request processing and transform them into appropriate HTTP responses.

## Built-in Exceptions

All HTTP exceptions are defined in `@galaxy-stack/orbit-common` and re-exported from `@galaxy-stack/orbit-core`. Every exception extends `HttpException` with `getStatus()`, `getResponse()` and `toJSON()`; the pipeline turns unmatched exceptions into `{ statusCode, message }` JSON.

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
    throw new NotFoundException(`User ${id} not found`);
  }

  return user;
}
```

Available (all importable from both `orbit-common` and `orbit-core`): `BadRequestException` (400), `UnauthorizedException` (401), `ForbiddenException` (403), `NotFoundException` (404), `MethodNotAllowedException` (405), `NotAcceptableException` (406), `RequestTimeoutException` (408), `ConflictException` (409), `GoneException` (410), `PreconditionFailedException` (412), `PayloadTooLargeException` (413), `UnsupportedMediaTypeException` (415), `ImATeapotException` (418), `MisdirectedException` (421), `UnprocessableEntityException` (422), `LockedException` (423), `FailedDependencyException` (424), `InternalServerErrorException` (500), `NotImplementedException` (501), `BadGatewayException` (502), `ServiceUnavailableException` (503), `GatewayTimeoutException` (504), `HttpVersionNotSupportedException` (505). The `HttpException` constructor is `(response: string | object, status: number)`.

`HttpStatus` (NestJS-compatible enum, e.g. `HttpStatus.OK`, `HttpStatus.CREATED`, `HttpStatus.I_AM_A_TEAPOT`) is exported from both packages, so `@HttpCode(HttpStatus.ACCEPTED)` and custom exceptions can avoid magic numbers. `IntrinsicException` (also exported) marks application-level errors that the default filter does not log; `applyDecorators(...)` composes decorators (for example `@Catch(...)` + `@Injectable()` or metadata + guards) into a single reusable decorator.

## @Catch Matching

`@Catch(...types)` declares which thrown errors a filter handles:

- `@Catch(HttpException)` — matches an error `instanceof HttpException` (including all subclasses)
- `@Catch(BadRequestException, ValidationException)` — matches any listed type
- `@Catch()` or no `@Catch` — catches everything
- A non-matching filter is skipped and the next filter is tried; if none matches, the default mapping runs (`HttpException` → its status, otherwise `500 Internal Server Error`)

This applies to global, controller and method filters. Filters run in order global → controller → method; the first filter that returns a `Response` (or any non-`undefined` value, which is serialized) wins.

::: tip Version note
`@Catch` type matching ships in `@galaxy-stack/orbit-core` **0.3.0**: a filter whose declared types do not match is skipped, and an empty/no `@Catch()` is a catch-all. **Published `orbit-core@0.2.4` and earlier** ignored `@Catch` metadata: every attached filter ran for every exception in registration order. If you target ≤ 0.2.4 — or want one filter that behaves the same on both — write `@Catch()` (catch-all) with an explicit `instanceof` check and `return undefined` to fall through; that shape works on old and new versions. Check the installed version with `orbit_environment` (MCP) or from `package.json`.
:::

## Custom Exception Filter

`ExceptionFilter.catch(exception, host)` receives the pipeline `ExecutionContext` (which implements `ArgumentsHost`):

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

`host` is the core `ExecutionContext`: it has `switchToHttp()`, `getRequest()`, `getResponse()`, `getHandler()`, `getClass()`, `getArgs()`, `getArgByIndex()` and `getType()`. `ArgumentsHost` is the shared interface in `@galaxy-stack/orbit-common` (also re-exported through `@galaxy-stack/orbit-core` type exports).

## Using Exception Filters

### Method Level

```typescript
@Get()
@UseFilters(HttpExceptionFilter)
findAll() {
  return [];
}
```

### Controller Level

```typescript
@Controller('users')
@UseFilters(HttpExceptionFilter)
export class UserController {}
```

### Global Filters

```typescript
// 1. APP_FILTER provider (all modules collected; useClass/useValue/useFactory/useExisting)
import { Module, APP_FILTER } from '@galaxy-stack/orbit-core';

@Module({
  providers: [{ provide: APP_FILTER, useClass: AllExceptionsFilter }],
})
export class AppModule {}

// 2. Imperative
const app = await BunFactory.create(AppModule);
app.useGlobalFilters(new AllExceptionsFilter());
await app.listen(3000);
```

## Catch All Exceptions

```typescript
@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const request = host.switchToHttp().getRequest<Request>();

    const status = exception instanceof HttpException ? exception.getStatus() : 500;
    const message = exception instanceof Error ? exception.message : 'Internal server error';

    console.error('Unhandled exception:', exception);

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

## Catch Specific Exceptions

```typescript
@Catch(BadRequestException)
export class ValidationExceptionFilter implements ExceptionFilter {
  catch(exception: BadRequestException, host: ArgumentsHost) {
    return new Response(
      JSON.stringify({
        statusCode: 400,
        message: 'Validation failed',
        errors: exception.getResponse(),
      }),
      { status: 400, headers: { 'Content-Type': 'application/json' } },
    );
  }
}
```

## Custom Exceptions

`HttpException` takes `(response, status)`; `response` may be a string or an object with `message` (extra fields such as `code` are preserved in `getResponse()`):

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

## Exception Filter with DI

Filters are classes resolved through the container when registered as providers (or when decorated with `@Injectable()`), so constructor injection works:

```typescript
@Catch(HttpException)
@Injectable()
export class HttpExceptionFilter implements ExceptionFilter {
  constructor(private logger: LoggerService) {}

  catch(exception: HttpException, host: ArgumentsHost) {
    this.logger.error('HTTP Exception', exception, {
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

A filter that returns `undefined` lets the next matching filter (or the default mapping) handle the error.

See [api/pipeline-interfaces](/api/pipeline-interfaces) for the `ExceptionFilter` / `ArgumentsHost` contracts.
