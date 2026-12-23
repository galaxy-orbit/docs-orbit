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
| `setGlobalPrefix(prefix, options?)` | Gắn prefix cho mọi route (chainable); `options.exclude` nhận chuỗi path hoặc `{ path, method }`. Thứ tự ghép route theo NestJS: global prefix → tiền tố phiên bản URI → path controller → path method. Xem [Global Prefix](/vi/guide/versioning#global-prefix) |
| `getGlobalPrefix()` | Global prefix đã cấu hình (`''` khi chưa đặt); dùng bởi tooling như `createDocument` của Swagger |
| `getGlobalPrefixOptions()` | `{ exclude?: [...] }` truyền cho `setGlobalPrefix` (object rỗng khi chưa đặt) |
| `get(token, options?)` | Resolve provider từ container (`await app.get(Token)`); `strict` mặc định `true` và ném lỗi rõ ràng khi thiếu token — truyền `{ strict: false }` để nhận `undefined` |
| `resolve(token, options?)` | Alias của `get(token, options?)` cho tương thích NestJS (`app.resolve(Token)`) |
| `getHttpServer()` | HTTP server bên dưới từ `Bun.serve` (cùng object với `getServer()`; `null` trước `listen()`) |
| `enableVersioning(options?)` | Bật API versioning tương thích NestJS (chainable; không tham số = URI prefix `v`). Xem [Phiên bản API](/vi/guide/versioning) |
| `getVersioningManager()` | `VersioningManager` đang chạy, hoặc `null` khi chưa bật versioning |
| `getVersioningOptions()` | Options versioning đã áp mặc định, hoặc `null` |
| `onShutdown(callback)` | Đăng ký callback tắt `(signal?) => void` |
| `enableShutdownHooks()` | No-op tương thích NestJS — `listen()` luôn cài graceful shutdown |
| `getContainer()` | `Container` DI (resolve provider bằng `await app.getContainer().resolve(Token)`) |
| `getRoutes()` | `RouteDefinition[]`: `{ path, method, controller, methodName, handler, version?, host? }`. `path` là path controller/route không kèm prefix phiên bản URI (và gồm global prefix khi đặt `setGlobalPrefix()`); `version` là phiên bản tường minh từ `@Version()` / `@Controller({ version })` (`undefined` khi chỉ có `defaultVersion`); `host` là ràng buộc host (`undefined` với route không ràng buộc) |
| `setRoutes(routes)`, `setModules(modules)`, `setMiddlewareConfigurations(configs)` | Dùng bởi devtools / test |
| `getServer()` | Server `Bun.serve` bên dưới (hoặc `null`) |
| `port` | Cổng đã bind (sau `listen()`) |

**Không có** `app.getService()`, `app.getUrl()` hay `BunFactory.createMicroservice()`. Microservice dùng `MicroserviceFactory.create()` từ `@galaxy-stack/orbit-microservices`; resolve service qua `app.getContainer().resolve(Token)` (hoặc helper DI `app.get(token)` / `app.resolve(token)`). Không có shortcut đăng ký route động `app.get(route, handler)` — `app.get(token)` là tra DI, tương ứng helper DI của Nest chứ không phải method đăng ký HTTP. API versioning là tùy chọn: gọi `app.enableVersioning(options?)` trước `listen()` — router sau đó đăng ký/khớp route theo phiên bản (xem [Phiên bản API](/vi/guide/versioning)). `app.setGlobalPrefix(prefix, { exclude })` và định tuyến theo Host được hỗ trợ; xem [Định tuyến theo Host](/vi/guide/controllers#host-based-routing).

## Decorator Module

```typescript
@Module({
  imports: [],      // Lớp module, DynamicModule, forwardRef(), hoặc factory lười () => Module
  controllers: [],  // Controller HTTP
  providers: [],    // Service/provider injectable
  exports: [],      // Provider chia sẻ hoặc class module để re-export (metadata; được thực thi khi bật strictModuleBoundaries: true)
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
- Request scope: `runWithRequestScope(fn)`, `setRequestValue(token, value)`, `getRequestValue(token)`, `isInRequestScope()`, `getRequestStore()`, `getEffectiveScope(token)` (`Scope.REQUEST`/`DEFAULT`/`TRANSIENT` đã tính, hoặc `undefined`), `hasRequestScopedProviders()` (có cache; dùng để bỏ scope ALS cho app chỉ có singleton), `resolveIfReady(token)` (fast path đồng bộ cho singleton)
- `providersMap` — provider đã đăng ký (`Map<InjectionToken, InstanceWrapper>`)

Quy tắc resolve: constructor injection qua `design:paramtypes` + ghi đè `@Inject`, scope `DEFAULT`/`REQUEST`/`TRANSIENT` với bong bóng phạm vi (provider `DEFAULT` inject token `REQUEST` hoặc phụ thuộc provider `REQUEST` sẽ thành request-scoped), alias `useExisting` thừa hưởng phạm vi hiệu lực của target, factory provider async, và lỗi `Circular dependency detected`. Provider vòng tròn — tham số constructor hoặc thuộc tính class — resolve bằng `@Inject(forwardRef(() => OtherService))` (cùng instance singleton; dạng property hỗ trợ `@Optional()` và `@Inject()` trần suy token; xem [Phụ thuộc vòng tròn](/vi/guide/dependency-injection#phu-thuoc-vong-tron)). `forwardRef` được export từ cả `orbit-core` (chuẩn) và `orbit-common`. `OrbitFactory.create` cũng đăng ký instance `OrbitApplication` vào container (`container.resolve(OrbitApplication)` / `container.has(OrbitApplication)`), để handler phi HTTP như GraphQL đọc được các đăng ký `app.useGlobalGuards()`/`useGlobalInterceptors()`. Ranh giới module là **tùy chọn**: mặc định dùng một container chung (một instance mỗi token, chia sẻ giữa các module), `exports` là metadata (class module trong `exports` re-export bắc cầu), còn `strictModuleBoundaries: true` thêm kiểm tra lúc compile (`ModuleBoundaryError`). Module động dedupe theo danh tính object, module tĩnh theo class. `forwardRef()` hoạt động cho `imports` của module và vòng provider trong constructor.

## Thứ tự pipeline

1. Middleware: CORS (từ tùy chọn `create`) → middleware `NestModule.configure()` → middleware `app.use()`
2. Guard: toàn cục (`APP_GUARD` rồi `useGlobalGuards`) → controller → method
3. Interceptor: toàn cục → controller → method → handler (ngoài cùng trước)
4. Pipe: toàn cục → controller → method → inline
5. Handler thực thi
6. Exception filter khi có lỗi: toàn cục → controller → method; tôn trọng `@Catch(...types)`

Trong interceptor/pipe/guard, hợp đồng dựa trên Promise: `OrbitInterceptor` (alias `NestInterceptor`/`GalaxyInterceptor`) trả `Promise<T> | T`; `ExecutionContext` có `switchToHttp()`, `getArgs()`, `getType()`, `getHandler()`, `getClass()`, `getNext()`.

`RequestHandler` chỉ cấp phát controller `OrbitResponse` khi handler khai `@Res()` hoặc route có enhancer (guard/pipe/interceptor/filter khai toàn cục, ở class hoặc method — inline pipe ở tham số tự nó không cấp; route có enhancer luôn được cấp), rồi truyền vào pipeline, nên bất cứ khi nào `context.getResponse()` truy cập được thì nó không bao giờ là `null` — guard/interceptor/filter có thể gọi `setHeader(name, value)` / `header(name, value)`, và header đã buffer được gộp vào `Response` cuối (kể cả guard từ chối, ngoại lệ ném ra và phản hồi của filter). Route tĩnh không enhancer đi fast path, không cấp context lẫn response controller. Handler chỉ nhận controller làm tham số khi khai `@Res()`; trả `undefined` từ handler đó sẽ gửi response đã buffer (hoặc `204`), còn trả `Response` hoặc giá trị sẽ thắng.

## Tiện ích Resilience, Cluster & Vòng đời

- **Circuit breaker**: `CircuitBreaker`, `CircuitBreakerRegistry`, `circuitBreakerRegistry`, `circuitBreaker(action, options?)`, `withCircuitBreaker(name, action, options?)` (trả `() => Promise<T>`), `CircuitOpenError`, `CircuitTimeoutError`
- **Timeout**: `timeout(options?: TimeoutOptions)` (trả `TimeoutMiddleware`; tùy chọn `{ timeout?, message?, statusCode?, onTimeout? }`), `createTimeoutHandler(ms, handler)`, `TimeoutMiddleware`, `RequestTimeoutError`
- **Cluster**: `ClusterManager`, `isPrimaryProcess()`, `isWorkerProcess()`, `notifyReady()`, `onShutdown()`
- **Graceful shutdown**: `GracefulShutdownManager`, `getGracefulShutdownManager()`, `gracefulShutdown()`
- **Telemetry**: `onRequestTelemetry(listener)` (trả hàm huỷ), `emitRequestTelemetry`, `hasRequestTelemetryListeners()` (cổng hot path — true khi có ít nhất một listener)
- **Re-export config**: `ConfigModule`, `ConfigService`, `registerAs`, `CONFIG_OPTIONS`, `CONFIGURATION_TOKEN`, `CONFIGURATION_SERVICE_TOKEN`
- **Re-export validation**: `ValidationPipe`, `ZodValidationPipe`, `createZodDto`, `TrimPipe`, `Parse*Pipe`, `DefaultValuePipe`
- **Versioning**: `VersioningManager`, `versioningManager`, `VersioningType` (`URI`/`HEADER`/`MEDIA_TYPE`/`CUSTOM`), `Version`, `VERSION_METADATA`, `VERSION_NEUTRAL`, cùng helper `normalizeRequestVersion`, `resolveEffectiveVersion`, `expandVersionedRoutePaths`; đã nối vào router HTTP qua `app.enableVersioning(options?)` (xem [Phiên bản API](/vi/guide/versioning))

## Xuất khẩu

```typescript
// Factory & ứng dụng
export { OrbitFactory, BunFactory, GalaxyFactory, OrbitApplication, RequestHandler, RouteExplorer, RouteDefinition, OrbitResponse };
export type { GlobalPrefixOptions, GlobalPrefixExcludeRoute };

// Lớp chính
export { Container, ModuleScanner, ModuleCompiler, ValidationPipe, ExecutionPipeline, CorsMiddleware, StaticMiddleware, TimeoutMiddleware, MiddlewareRegistry, ModuleBoundaryError, validateModuleBoundaries };
export { normalizeGlobalPrefix, normalizeExports, normalizeExportEntry, collectModuleExportedProviders, collectModuleExportedTokens, normalizeHost, normalizeHostPattern, stripHostPort, compileHostPatterns, matchHostPatterns, getRequestHostInfo, getMatchedHostParams, setMatchedHostParams };
export { CircuitBreaker, CircuitBreakerRegistry, circuitBreakerRegistry, CircuitOpenError, CircuitTimeoutError };
export { ClusterManager, GracefulShutdownManager };
export { VersioningManager, versioningManager, normalizeRequestVersion, resolveEffectiveVersion, expandVersionedRoutePaths };

// Decorator
export {
  Module, Global, Controller, Injectable, Inject, Optional,
  Get, Post, Put, Patch, Delete, Options, Head, All,
  HttpCode, Header, Redirect, Render,
  Param, Query, Body, Headers, Req, Request, Res, Response, Ip, Session, HostParam,
  UploadedFile, UploadedFiles, createParamDecorator, isParameterDecoratorOptions,
  UseGuards, UsePipes, UseInterceptors, UseFilters, Catch, SetMetadata, applyDecorators, mixin,
  Transform, Trim, ToInt, ToFloat, ToNumber, ToBoolean, ToDate, ToLowerCase, ToUpperCase, ToArray, DefaultValue, applyTransforms,
  Version, forwardRef, isForwardReference,
};
export type { ParameterDecoratorOptions, ResponseDecoratorOptions, RouteOptions, ModuleExport };

// Mã trạng thái & ngoại lệ (định nghĩa chuẩn ở orbit-common, core re-export)
export { HttpStatus, IntrinsicException, HttpException, BadRequestException, UnauthorizedException, ForbiddenException, NotFoundException, MethodNotAllowedException, NotAcceptableException, RequestTimeoutException, ConflictException, GoneException, PreconditionFailedException, PayloadTooLargeException, UnsupportedMediaTypeException, ImATeapotException, MisdirectedException, UnprocessableEntityException, LockedException, FailedDependencyException, InternalServerErrorException, NotImplementedException, BadGatewayException, ServiceUnavailableException, GatewayTimeoutException, HttpVersionNotSupportedException };

// Token & interface
export {
  APP_GUARD, APP_PIPE, APP_INTERCEPTOR, APP_FILTER, APP_ENHANCER_TOKENS, CACHE_MANAGER, REQUEST,
  Scope, RequestMethod, VersioningType, VERSION_METADATA, VERSION_NEUTRAL,
  OnModuleInit, OnModuleDestroy, OnApplicationBootstrap, BeforeApplicationShutdown, OnApplicationShutdown,
  CanActivate, PipeTransform, OrbitInterceptor, GalaxyInterceptor, NestInterceptor, CallHandler,
  ExceptionFilter, ExecutionContext, ArgumentsHost, ArgumentMetadata, Middleware, MiddlewareFunction, NestModule, MiddlewareConsumer,
};
```

**Kiểm tra export của bundle standalone:** package publish được dựng bằng `bun build --packages external` (orbit-common được import lúc chạy thay vì inline, khác bản monorepo), nên một re-export khai báo trong `dist/*.d.ts` có thể thiếu trong `dist/index.js` — lỗi này đã xảy ra ở **0.4.0** (thiếu runtime `RequestMethod` và `isAppEnhancerToken`) và được sửa ở **0.4.1**. Trước khi publish, chạy `cd packages/core && bash scripts/check-standalone-exports.sh` (mong đợi `standalone bundle OK: 204 runtime exports`; thoát mã 1 kèm tên symbol thiếu); `packages/core/src/export-surface.test.ts` là test nhanh đi kèm.

Xem [Tài liệu tham khảo API](/vi/api/decorators) cho ngữ nghĩa decorator đầy đủ và [Hướng dẫn](/vi/guide/introduction) cho các mẫu sử dụng.
