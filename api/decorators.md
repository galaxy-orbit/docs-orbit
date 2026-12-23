# Decorators Reference

Complete reference for all Orbit decorators. Every decorator below is exported from both `@galaxy-stack/orbit-core` and `@galaxy-stack/orbit-common` unless noted; importing from either package is equivalent.

## Module & Class Decorators

### @Module

Defines a module with its dependencies.

```typescript
import { Module } from '@galaxy-stack/orbit-core';

@Module({
  imports: [OtherModule],      // Modules to import (classes, DynamicModule, forwardRef, lazy factory)
  controllers: [MyController], // HTTP controllers
  providers: [MyService],      // Injectable providers (class, useClass, useValue, useFactory, useExisting)
  exports: [MyService],        // Providers to share (metadata; enforced with strictModuleBoundaries)
  global: true,                // Optional: equivalent to @Global()
})
class MyModule {}
```

### @Global

Makes a module global (its providers are registered for the whole application). `@Module({ global: true })` is equivalent.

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

Declares a class as an HTTP controller.

```typescript
@Controller()              // No prefix
@Controller('users')       // With prefix
@Controller({ path: 'users', host: 'admin.example.com' }) // only routed for that Host
```

## Route Decorators

### HTTP Methods

```typescript
@Get()                    // GET /
@Get('path')              // GET /path
@Get(':id')               // GET /:id
@Get('files/*')           // trailing wildcard only
@Get({ path: 'stats', host: ':sub.example.com' }) // route-level host pattern

@Post()
@Put()
@Patch()
@Delete()
@Options()
@Head()
@All()                    // All methods
```

### @HttpCode

Set the success response status code (never overrides error status `>= 400`).

```typescript
@Post()
@HttpCode(201)
create() {}
```

### @Header

Set response header(s); repeatable and additive.

```typescript
@Get()
@Header('Cache-Control', 'max-age=3600')
@Header('X-Custom', 'value')
getData() {}
```

### @Redirect

Redirect responses. Implemented by the request handler: static URL responds with `Location` and the given status (handler body ignored, `@Header()` kept); `@Redirect()` with an empty URL uses the handler's return value (`string` URL or `{ url | location, statusCode }`).

```typescript
@Get('old')
@Redirect('/new', 301)
redirect() { return {}; }

@Get('dynamic')
@Redirect()
dynamicRedirect() { return { url: '/target', statusCode: 302 }; }
```

### @Render

Render a template through the `render` hook passed to `OrbitFactory.create(AppModule, { render })`. Without a hook, the route responds `501` JSON with a clear message.

```typescript
@Get()
@Render('index')
index() {
  return { title: 'Home' };
}
```

## Parameter Decorators

### Request Data

```typescript
@Get(':id')
handler(
  @Param() params: Record<string, string>,   // All path params
  @Param('id') id: string,                   // Single path param
  @Query() query: Record<string, string>,    // All query params
  @Query('page') page: string,               // Single query param
  @Query('page', new DefaultValuePipe('1'), ParseIntPipe) page: number, // Inline pipes
  @Body() body: object,                      // Request body
  @Body('name') name: string,                // Body property
  @Headers() headers: Record<string, string>,// All headers
  @Headers('auth') auth: string,             // Single header (case-insensitive)
  @Ip() ip: string,                          // First x-forwarded-for or 'unknown'
  @HostParam('host') host: string,           // Host / hostname / sub-domain label
  @Session() session: Record<string, any>,   // Per-request session object
  @UploadedFile('file') file: File,          // Multipart file (lazy FormData parsing)
  @UploadedFiles('docs') docs: File[],       // Multipart files
) {}
```

### Request/Response Objects

```typescript
@Get()
handler(
  @Req() request: Request,        // Raw Web Request (@Request is an alias)
  @Res() response: OrbitResponse, // Response controller: status/header/json/send/redirect
) {}
```

Returning a `Response` wins; returning a value serializes normally; returning `undefined` with `@Res()` sends the buffered `OrbitResponse` (or `204` if nothing was sent).

### Custom Decorators

```typescript
const CurrentUser = createParamDecorator((data: string | undefined, ctx: ExecutionContext) => {
  const request = ctx.switchToHttp().getRequest<{ user?: Record<string, any> }>();
  return data ? request.user?.[data] : request.user;
});

@Get()
handler(@CurrentUser() user: User) {}
```

## Injectable Decorators

### @Injectable

Marks a class as injectable and sets its lifetime.

```typescript
@Injectable()
class MyService {}

@Injectable({ scope: Scope.REQUEST })
class RequestScopedService {}

@Injectable({ scope: Scope.TRANSIENT })
class TransientService {}
```

### @Inject

Inject by token (class, string or symbol).

```typescript
constructor(
  @Inject('CONFIG') config: Config,
  @Inject(DATABASE_TOKEN) db: Database,
) {}
```

### @Optional

Mark dependency as optional (injects `undefined` when missing).

```typescript
constructor(
  @Optional() logger?: LoggerService,
) {}
```

## Pipeline Decorators

### @UseGuards

Apply guard classes or instances; guards run global → controller → method. A `false` result yields `403`.

```typescript
@UseGuards(AuthGuard)
@UseGuards(AuthGuard, RolesGuard)
```

### @UsePipes

Apply pipes; they run for every parameter in scope (use validation `scope` when mixing parameter kinds).

```typescript
@UsePipes(ValidationPipe)
@UsePipes(new ValidationPipe({ transform: true, scope: 'body' }))
```

### @UseInterceptors

Apply promise-based interceptors; the first registered is the outermost.

```typescript
@UseInterceptors(LoggingInterceptor)
@UseInterceptors(CacheInterceptor, TransformInterceptor)
```

### @UseFilters

Apply exception filters. `@Catch(...types)` restricts which thrown errors a filter handles.

```typescript
@UseFilters(HttpExceptionFilter)
```

### @Catch

Declare the exception types a filter handles. `@Catch(HttpException)` matches `instanceof HttpException`; `@Catch()` or no `@Catch` catches everything.

```typescript
@Catch(HttpException, BadRequestException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) { /* ... */ }
}
```

## Metadata Decorators

### @SetMetadata / Reflector

Set custom metadata on a class or method and read it with `Reflector` (injectable).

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

`applyDecorators(...decorators)` composes class, method, property or parameter decorators into one reusable decorator (NestJS-style; replacement-aware, so a method decorator that returns a new descriptor feeds the next one):

```typescript
import { applyDecorators, SetMetadata, UseGuards } from '@galaxy-stack/orbit-core';

export const AdminOnly = () =>
  applyDecorators(SetMetadata('role', 'admin'), UseGuards(RolesGuard));

@Get()
@AdminOnly()
adminOnly() {}
```

`mixin(Class)` applies `@Injectable()` and gives the class a unique name — useful for classes returned from dynamic-module factories (`forRoot()`), where NestJS uses the same helper. Both are exported from `@galaxy-stack/orbit-common` and re-exported by `@galaxy-stack/orbit-core`. `HttpStatus` (NestJS-compatible status enum) is also exported from both packages.

## Lifecycle

```typescript
class MyService implements OnModuleInit, OnApplicationBootstrap, OnApplicationShutdown, OnModuleDestroy {
  onModuleInit() {}
  onApplicationBootstrap() {}
  onApplicationShutdown(signal?: string) {}
  onModuleDestroy() {}
}
```

## Versioning Decorators

### @Version

Declares the API version(s) a controller or handler responds to. Writes `VERSION_METADATA` on the handler (method-level `@Version` overrides the controller) or class; the router applies it once `app.enableVersioning()` is called. See [API Versioning](/guide/versioning).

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
