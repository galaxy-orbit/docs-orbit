# @galaxy-stack/orbit-core

Package core cung cấp nền tảng cho ứng dụng Orbit: container DI, hệ thống module, router, pipeline thực thi, factory ứng dụng và các decorator dùng chung (re-export từ `@galaxy-stack/orbit-common`).

## Cài đặt

```bash
bun add @galaxy-stack/orbit-core reflect-metadata
```

`@galaxy-stack/orbit-core` import `reflect-metadata` khi nạp, nhưng hãy nạp nó ở entry point để metadata decorator được phát trước khi lớp nào được định nghĩa.

## Sử dụng cơ bản

```typescript
import 'reflect-metadata';
import { OrbitFactory, Module, Controller, Get, Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
class AppService {
  getHello() {
    return 'Hello World!';
  }
}

@Controller()
class AppController {
  constructor(private appService: AppService) {}

  @Get()
  hello() {
    return this.appService.getHello();
  }
}

@Module({
  controllers: [AppController],
  providers: [AppService],
})
class AppModule {}

const app = await OrbitFactory.create(AppModule);
await app.listen(3000);
```

`BunFactory` là alias của `OrbitFactory`; `GalaxyFactory` là alias lỗi thời.

## API ứng dụng (`OrbitApplication`)

`OrbitFactory.create(rootModule, options?)` compile đồ thị module, resolve controller, dựng route, thu thập enhancer `APP_*` và trả về `OrbitApplication`.

`OrbitApplicationOptions`: `{ port?, hostname?, logger?: boolean | Console, cors?: boolean | CorsOptions, security?: boolean | SecureHeaderOptions, render?: RenderHook, strictModuleBoundaries?: boolean }`. `strictModuleBoundaries: true` kiểm tra đóng gói module lúc compile: provider/controller chỉ được inject token khai báo cục bộ, được export bởi imports, do module toàn cục cung cấp, token framework (`Container`, `REQUEST`, `APP_*`), hoặc phụ thuộc `@Optional()` — nếu không `create()` reject bằng `ModuleBoundaryError` liệt kê mọi vi phạm (mặc định `false`: container dùng chung).

| Thành viên | Mô tả |
|---|---|
| `listen(port?)` | Khởi động `Bun.serve`. Mặc định `options.port` (hoặc 3000); cài listener graceful shutdown và chạy hook `OnModuleInit` / `OnApplicationBootstrap` |
| `close(signal?)` | Dừng server, chạy `BeforeApplicationShutdown`, `OnApplicationShutdown`, `OnModuleDestroy`, rồi callback `onShutdown` |
| `use(middleware, options?)` | Thêm fetch middleware `(request, next) => Response`. Tùy chọn `{ forRoutes?: string[], exclude?: string[] }` (đường dẫn bắt đầu bằng `/`) |
| `enableCors(options?)` | Thêm middleware CORS |
| `useStaticAssets(options)` | Phục vụ file tĩnh (`Partial<StaticServeOptions>`: `root`, `prefix?`, `index?`, `dotFiles?`, `maxAge?`, `immutable?`, `etag?`, `lastModified?`, `cacheMaxSize?`, `cacheTtl?`) |
| `useGlobalGuards(...items)` | Thêm guard toàn cục (class hoặc instance, chấp nhận mảng) |
| `useGlobalPipes(...items)` | Thêm pipe toàn cục |
| `useGlobalInterceptors(...items)` | Thêm interceptor toàn cục |
| `useGlobalFilters(...items)` | Thêm filter toàn cục |
| `getGlobalEnhancers()` | Snapshot `{ tokens, instances: { guards, pipes, interceptors, filters } }` |
| `enableVersioning(options?)` | Bật API versioning tương thích NestJS (chainable; không tham số = URI prefix `v`). Xem [Phiên bản API](/vi/guide/versioning) |
| `getVersioningManager()` | `VersioningManager` đang chạy, hoặc `null` khi chưa bật versioning |
| `getVersioningOptions()` | Options versioning đã áp mặc định, hoặc `null` |
| `onShutdown(callback)` | Đăng ký callback tắt `(signal?) => void` |
| `enableShutdownHooks()` | No-op tương thích NestJS — `listen()` luôn cài graceful shutdown |
| `getContainer()` | `Container` DI (resolve provider bằng `await app.getContainer().resolve(Token)`) |
| `getRoutes()` | `RouteDefinition[]`: `{ path, method, controller, methodName, handler, version? }`. `path` là path controller/route không kèm prefix phiên bản URI; `version` là phiên bản tường minh từ `@Version()` / `@Controller({ version })` (`undefined` khi chỉ có `defaultVersion`) |
| `setRoutes(routes)`, `setModules(modules)`, `setMiddlewareConfigurations(configs)` | Dùng bởi devtools / test |
| `getServer()` | Server `Bun.serve` bên dưới (hoặc `null`) |
| `port` | Cổng đã bind (sau `listen()`) |

**Không có** `app.getService()`, `app.getUrl()`, `app.setGlobalPrefix()` hay `BunFactory.createMicroservice()`. Microservice dùng `MicroserviceFactory.create()` từ `@galaxy-stack/orbit-microservices`; resolve service qua `app.getContainer().resolve(Token)`. API versioning là tùy chọn: gọi `app.enableVersioning(options?)` trước `listen()` — router sau đó đăng ký/khớp route theo phiên bản (xem [Phiên bản API](/vi/guide/versioning)).

## Decorator Module

```typescript
@Module({
  imports: [],      // Lớp module, DynamicModule, forwardRef(), hoặc factory lười () => Module
  controllers: [],  // Controller HTTP
  providers: [],    // Service/provider injectable
  exports: [],      // Provider chia sẻ (metadata; được thực thi khi bật strictModuleBoundaries: true)
  global: true,     // Đăng ký provider toàn cục (giống @Global())
})
export class AppModule {}
```

## Decorator

Core export decorator route, tham số, injectable, module, pipeline, versioning và transform. Các decorator dùng chung được re-export từ `@galaxy-stack/orbit-common`:

- **Module / DI**: `Module`, `Global`, `Injectable`, `Inject`, `Optional`, `Scope`
- **Controller & route**: `Controller`, `Get`, `Post`, `Put`, `Patch`, `Delete`, `Options`, `Head`, `All`, `HttpCode`, `Header`, `Redirect`, `Render`, `Version`
- **Tham số**: `Param`, `Query`, `Body`, `Headers`, `Req`/`Request`, `Res`/`Response`, `Ip`, `Session`, `HostParam`, `UploadedFile`, `UploadedFiles`, `createParamDecorator`
- **Pipeline**: `UseGuards`, `UsePipes`, `UseInterceptors`, `UseFilters`, `Catch`, `SetMetadata`
- **Transform**: `Transform`, `Trim`, `ToInt`, `ToFloat`, `ToNumber`, `ToBoolean`, `ToDate`, `ToLowerCase`, `ToUpperCase`, `ToArray`, `DefaultValue`, `applyTransforms`
- **Token enhancer toàn cục**: `APP_GUARD`, `APP_PIPE`, `APP_INTERCEPTOR`, `APP_FILTER`, `APP_ENHANCER_TOKENS`, `CACHE_MANAGER`, `REQUEST`

## Container

`Container` quản lý đăng ký và resolve provider:

- `register(provider)`, `registerMany(providers)`, `has(token)`
- `resolve<T>(token)` (async) và `get<T>(token)` (đồng bộ, trả instance đã resolve hoặc `undefined`)
- `clear()`, `getAllInstances()` (async — resolve mọi provider)
- Request scope: `runWithRequestScope(fn)`, `setRequestValue(token, value)`, `getRequestValue(token)`, `isInRequestScope()`, `getRequestStore()`, `getEffectiveScope(token)` (`Scope.REQUEST`/`DEFAULT`/`TRANSIENT` đã tính, hoặc `undefined`)
- `providersMap` — provider đã đăng ký (`Map<InjectionToken, InstanceWrapper>`)

Quy tắc resolve: constructor injection qua `design:paramtypes` + ghi đè `@Inject`, scope `DEFAULT`/`REQUEST`/`TRANSIENT` với bong bóng phạm vi (provider `DEFAULT` inject token `REQUEST` hoặc phụ thuộc provider `REQUEST` sẽ thành request-scoped), alias `useExisting` thừa hưởng phạm vi hiệu lực của target, factory provider async, và lỗi `Circular dependency detected`. `OrbitFactory.create` cũng đăng ký instance `OrbitApplication` vào container (`container.resolve(OrbitApplication)` / `container.has(OrbitApplication)`), để handler phi HTTP như GraphQL đọc được các đăng ký `app.useGlobalGuards()`/`useGlobalInterceptors()`. Ranh giới module là **tùy chọn**: mặc định dùng một container chung (một instance mỗi token, chia sẻ giữa các module), `exports` là metadata, còn `strictModuleBoundaries: true` thêm kiểm tra lúc compile (`ModuleBoundaryError`). Module động dedupe theo danh tính object, module tĩnh theo class. `forwardRef()` chỉ hỗ trợ trong `imports` của module.

## Thứ tự pipeline

1. Middleware: CORS (từ tùy chọn `create`) → middleware `NestModule.configure()` → middleware `app.use()`
2. Guard: toàn cục (`APP_GUARD` rồi `useGlobalGuards`) → controller → method
3. Interceptor: toàn cục → controller → method → handler (ngoài cùng trước)
4. Pipe: toàn cục → controller → method → inline
5. Handler thực thi
6. Exception filter khi có lỗi: toàn cục → controller → method; tôn trọng `@Catch(...types)`

Trong interceptor/pipe/guard, hợp đồng dựa trên Promise: `OrbitInterceptor` (alias `NestInterceptor`/`GalaxyInterceptor`) trả `Promise<T> | T`; `ExecutionContext` có `switchToHttp()`, `getArgs()`, `getType()`, `getHandler()`, `getClass()`, `getNext()`.

`RequestHandler` tạo controller `OrbitResponse` cho mọi request và truyền vào pipeline, nên `context.getResponse()` không bao giờ là `null` — guard/interceptor/filter có thể gọi `setHeader(name, value)` / `header(name, value)`, và header đã buffer được gộp vào `Response` cuối (kể cả guard từ chối, ngoại lệ ném ra và phản hồi của filter). Handler chỉ nhận controller làm tham số khi khai `@Res()`; trả `undefined` từ handler đó sẽ gửi response đã buffer (hoặc `204`), còn trả `Response` hoặc giá trị sẽ thắng.

## Tiện ích Resilience, Cluster & Vòng đời

- **Circuit breaker**: `CircuitBreaker`, `CircuitBreakerRegistry`, `circuitBreakerRegistry`, `circuitBreaker(action, options?)`, `withCircuitBreaker(name, action, options?)` (trả `() => Promise<T>`), `CircuitOpenError`, `CircuitTimeoutError`
- **Timeout**: `timeout(options?: TimeoutOptions)` (trả `TimeoutMiddleware`; tùy chọn `{ timeout?, message?, statusCode?, onTimeout? }`), `createTimeoutHandler(ms, handler)`, `TimeoutMiddleware`, `RequestTimeoutError`
- **Cluster**: `ClusterManager`, `isPrimaryProcess()`, `isWorkerProcess()`, `notifyReady()`, `onShutdown()`
- **Graceful shutdown**: `GracefulShutdownManager`, `getGracefulShutdownManager()`, `gracefulShutdown()`
- **Telemetry**: `onRequestTelemetry(listener)` (trả hàm huỷ), `emitRequestTelemetry`
- **Re-export config**: `ConfigModule`, `ConfigService`, `registerAs`, `CONFIG_OPTIONS`, `CONFIGURATION_TOKEN`, `CONFIGURATION_SERVICE_TOKEN`
- **Re-export validation**: `ValidationPipe`, `ZodValidationPipe`, `createZodDto`, `TrimPipe`, `Parse*Pipe`, `DefaultValuePipe`
- **Versioning**: `VersioningManager`, `versioningManager`, `VersioningType` (`URI`/`HEADER`/`MEDIA_TYPE`/`CUSTOM`), `Version`, `VERSION_METADATA`, `VERSION_NEUTRAL`, cùng helper `normalizeRequestVersion`, `resolveEffectiveVersion`, `expandVersionedRoutePaths`; đã nối vào router HTTP qua `app.enableVersioning(options?)` (xem [Phiên bản API](/vi/guide/versioning))

## Xuất khẩu

```typescript
// Factory & ứng dụng
export { OrbitFactory, BunFactory, GalaxyFactory, OrbitApplication, RequestHandler, RouteExplorer, RouteDefinition, OrbitResponse };

// Lớp chính
export { Container, ModuleScanner, ModuleCompiler, ValidationPipe, ExecutionPipeline, CorsMiddleware, StaticMiddleware, TimeoutMiddleware, MiddlewareRegistry, ModuleBoundaryError, validateModuleBoundaries };
export { CircuitBreaker, CircuitBreakerRegistry, circuitBreakerRegistry, CircuitOpenError, CircuitTimeoutError };
export { ClusterManager, GracefulShutdownManager };
export { VersioningManager, versioningManager, normalizeRequestVersion, resolveEffectiveVersion, expandVersionedRoutePaths };

// Decorator
export {
  Module, Global, Controller, Injectable, Inject, Optional,
  Get, Post, Put, Patch, Delete, Options, Head, All,
  HttpCode, Header, Redirect, Render,
  Param, Query, Body, Headers, Req, Request, Res, Response, Ip, Session, HostParam,
  UploadedFile, UploadedFiles, createParamDecorator,
  UseGuards, UsePipes, UseInterceptors, UseFilters, Catch, SetMetadata,
  Transform, Trim, ToInt, ToFloat, ToNumber, ToBoolean, ToDate, ToLowerCase, ToUpperCase, ToArray, DefaultValue, applyTransforms,
  Version,
};

// Token & interface
export {
  APP_GUARD, APP_PIPE, APP_INTERCEPTOR, APP_FILTER, APP_ENHANCER_TOKENS, CACHE_MANAGER, REQUEST,
  Scope, RequestMethod, VersioningType, VERSION_METADATA, VERSION_NEUTRAL,
  OnModuleInit, OnModuleDestroy, OnApplicationBootstrap, BeforeApplicationShutdown, OnApplicationShutdown,
  CanActivate, PipeTransform, OrbitInterceptor, GalaxyInterceptor, NestInterceptor, CallHandler,
  ExceptionFilter, ExecutionContext, ArgumentsHost, ArgumentMetadata, Middleware, MiddlewareFunction, NestModule, MiddlewareConsumer,
};
```

Xem [Tài liệu tham khảo API](/vi/api/decorators) cho ngữ nghĩa decorator đầy đủ và [Hướng dẫn](/vi/guide/introduction) cho các mẫu sử dụng.
