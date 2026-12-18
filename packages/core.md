# @galaxy-stack/orbit-core

The core package provides the foundation for Orbit applications: the DI container, module system, router, execution pipeline, application factory and shared decorators (re-exported from `@galaxy-stack/orbit-common`).

## Installation

```bash
bun add @galaxy-stack/orbit-core reflect-metadata
```

`@galaxy-stack/orbit-core` imports `reflect-metadata` at load time, but load it at your entry point too so decorator metadata is emitted before any class is defined.

## Basic Usage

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

`BunFactory` is an alias of `OrbitFactory`; `GalaxyFactory` is a deprecated alias.

## Application API (`OrbitApplication`)

`OrbitFactory.create(rootModule, options?)` compiles the module graph, resolves controllers, builds routes, collects `APP_*` enhancers and returns an `OrbitApplication`.

`OrbitApplicationOptions`: `{ port?, hostname?, logger?: boolean | Console, cors?: boolean | CorsOptions, security?: boolean | SecureHeaderOptions, render?: RenderHook, strictModuleBoundaries?: boolean }`. `strictModuleBoundaries: true` validates module encapsulation at compile time: a provider/controller may only inject tokens declared locally, exported by its imports, provided by a global module, framework tokens (`Container`, `REQUEST`, `APP_*`), or `@Optional()` dependencies — otherwise `create()` rejects with `ModuleBoundaryError` listing every violation (default `false`: shared flat container).

| Member | Description |
|---|---|
| `listen(port?)` | Start `Bun.serve`. Defaults to `options.port` (or 3000); installs graceful shutdown listeners and runs `OnModuleInit` / `OnApplicationBootstrap` hooks |
| `close(signal?)` | Stop the server, run `BeforeApplicationShutdown`, `OnApplicationShutdown`, `OnModuleDestroy`, then `onShutdown` callbacks |
| `use(middleware, options?)` | Add fetch middleware `(request, next) => Response`. Optional `{ forRoutes?: string[], exclude?: string[] }` (leading `/` paths) |
| `enableCors(options?)` | Append CORS middleware |
| `useStaticAssets(options)` | Serve static files (`Partial<StaticServeOptions>`: `root`, `prefix?`, `index?`, `dotFiles?`, `maxAge?`, `immutable?`, `etag?`, `lastModified?`, `cacheMaxSize?`, `cacheTtl?`) |
| `useGlobalGuards(...items)` | Append global guards (classes or instances, arrays accepted) |
| `useGlobalPipes(...items)` | Append global pipes |
| `useGlobalInterceptors(...items)` | Append global interceptors |
| `useGlobalFilters(...items)` | Append global filters |
| `getGlobalEnhancers()` | Snapshot `{ tokens, instances: { guards, pipes, interceptors, filters } }` |
| `enableVersioning(options?)` | Enable NestJS-compatible API versioning (chainable; no args = URI with prefix `v`). See [API Versioning](/guide/versioning) |
| `getVersioningManager()` | Active `VersioningManager`, or `null` when versioning is disabled |
| `getVersioningOptions()` | Resolved versioning options (defaults applied), or `null` |
| `onShutdown(callback)` | Register a shutdown callback `(signal?) => void` |
| `enableShutdownHooks()` | NestJS-compat no-op — `listen()` always installs graceful shutdown |
| `getContainer()` | The DI `Container` (resolve providers with `await app.getContainer().resolve(Token)`) |
| `getRoutes()` | `RouteDefinition[]`: `{ path, method, controller, methodName, handler, version? }`. `path` is the controller/route path without a URI version prefix; `version` is the explicit version from `@Version()` / `@Controller({ version })` (`undefined` when only `defaultVersion` applies) |
| `setRoutes(routes)`, `setModules(modules)`, `setMiddlewareConfigurations(configs)` | Used by devtools / tests |
| `getServer()` | Underlying `Bun.serve` server (or `null`) |
| `port` | Bound port (after `listen()`) |

There is **no** `app.getService()`, `app.getUrl()`, `app.setGlobalPrefix()` or `BunFactory.createMicroservice()`. Microservices use `MicroserviceFactory.create()` from `@galaxy-stack/orbit-microservices`; resolve services through `app.getContainer().resolve(Token)`. API versioning is opt-in: call `app.enableVersioning(options?)` before `listen()` — the router then registers/`matches` versioned routes (see [API Versioning](/guide/versioning)).

## Module Decorator

```typescript
@Module({
  imports: [],      // Module classes, DynamicModule, forwardRef(), or lazy () => Module
  controllers: [],  // HTTP controllers
  providers: [],    // Injectable services / providers
  exports: [],      // Shared providers (metadata; enforced with strictModuleBoundaries: true)
  global: true,     // Register providers globally (same as @Global())
})
export class AppModule {}
```

## Decorators

Core exports route, parameter, injectable, module, pipeline, versioning and transform decorators. Shared ones are re-exported from `@galaxy-stack/orbit-common`:

- **Module / DI**: `Module`, `Global`, `Injectable`, `Inject`, `Optional`, `Scope`
- **Controllers & routes**: `Controller`, `Get`, `Post`, `Put`, `Patch`, `Delete`, `Options`, `Head`, `All`, `HttpCode`, `Header`, `Redirect`, `Render`, `Version`
- **Parameters**: `Param`, `Query`, `Body`, `Headers`, `Req`/`Request`, `Res`/`Response`, `Ip`, `Session`, `HostParam`, `UploadedFile`, `UploadedFiles`, `createParamDecorator`
- **Pipeline**: `UseGuards`, `UsePipes`, `UseInterceptors`, `UseFilters`, `Catch`, `SetMetadata`
- **Transforms**: `Transform`, `Trim`, `ToInt`, `ToFloat`, `ToNumber`, `ToBoolean`, `ToDate`, `ToLowerCase`, `ToUpperCase`, `ToArray`, `DefaultValue`, `applyTransforms`
- **Global enhancer tokens**: `APP_GUARD`, `APP_PIPE`, `APP_INTERCEPTOR`, `APP_FILTER`, `APP_ENHANCER_TOKENS`, `CACHE_MANAGER`, `REQUEST`

## Container

`Container` manages provider registration and resolution:

- `register(provider)`, `registerMany(providers)`, `has(token)`
- `resolve<T>(token)` (async) and `get<T>(token)` (sync, returns resolved instance or `undefined`)
- `clear()`, `getAllInstances()` (async — resolves every provider)
- Request scope: `runWithRequestScope(fn)`, `setRequestValue(token, value)`, `getRequestValue(token)`, `isInRequestScope()`, `getRequestStore()`, `getEffectiveScope(token)` (computed `Scope.REQUEST`/`DEFAULT`/`TRANSIENT`, or `undefined`)
- `providersMap` — registered providers (`Map<InjectionToken, InstanceWrapper>`)

Resolution rules: constructor injection via `design:paramtypes` + `@Inject` overrides, scopes `DEFAULT`/`REQUEST`/`TRANSIENT` with scope bubbling (a `DEFAULT` provider that injects the `REQUEST` token or depends on a `REQUEST` provider becomes request-scoped), `useExisting` aliases inherit the target's effective scope, async factory providers, and `Circular dependency detected` errors. `OrbitFactory.create` also registers the `OrbitApplication` instance in the container (`container.resolve(OrbitApplication)` / `container.has(OrbitApplication)`), so non-HTTP handlers such as GraphQL can read imperative `app.useGlobalGuards()`/`useGlobalInterceptors()` registrations. Module boundaries are **opt-in**: the default is one shared container (one instance per token, shared across modules), `exports` is metadata, and `strictModuleBoundaries: true` adds compile-time validation (`ModuleBoundaryError`). Dynamic modules dedupe by object identity, static modules by class. `forwardRef()` is supported for module `imports` only.

## Pipeline Order

1. Middleware: CORS (from `create` options) → module `NestModule.configure()` middleware → `app.use()` middleware
2. Guards: global (`APP_GUARD` then `useGlobalGuards`) → controller → method
3. Interceptors: global → controller → method → handler (outermost first)
4. Pipes: global → controller → method → inline
5. Handler executes
6. Exception filters when anything throws: global → controller → method; `@Catch(...types)` honoured

Inside interceptor/pipes/guards, contracts are Promise-based: `OrbitInterceptor` (alias `NestInterceptor`/`GalaxyInterceptor`) returns `Promise<T> | T`; `ExecutionContext` exposes `switchToHttp()`, `getArgs()`, `getType()`, `getHandler()`, `getClass()`, `getNext()`.

`RequestHandler` creates an `OrbitResponse` controller for every request and passes it to the pipeline, so `context.getResponse()` is never `null` — guards/interceptors/filters can call `setHeader(name, value)` / `header(name, value)`, and buffered headers are merged into the final `Response` (including guard rejections, thrown exceptions and filter responses). The handler receives the controller as an argument only when it declares `@Res()`; returning `undefined` from such a handler sends the buffered response (or `204`), while returning a `Response` or value wins.

## Resilience, Cluster & Lifecycle Helpers

- **Circuit breaker**: `CircuitBreaker`, `CircuitBreakerRegistry`, `circuitBreakerRegistry`, `circuitBreaker(action, options?)`, `withCircuitBreaker(name, action, options?)` (returns `() => Promise<T>`), `CircuitOpenError`, `CircuitTimeoutError`
- **Timeout**: `timeout(options?: TimeoutOptions)` (returns `TimeoutMiddleware`; options `{ timeout?, message?, statusCode?, onTimeout? }`), `createTimeoutHandler(ms, handler)`, `TimeoutMiddleware`, `RequestTimeoutError`
- **Cluster**: `ClusterManager`, `isPrimaryProcess()`, `isWorkerProcess()`, `notifyReady()`, `onShutdown()`
- **Graceful shutdown**: `GracefulShutdownManager`, `getGracefulShutdownManager()`, `gracefulShutdown()`
- **Telemetry**: `onRequestTelemetry(listener)` (returns unsubscribe), `emitRequestTelemetry`
- **Config re-exports**: `ConfigModule`, `ConfigService`, `registerAs`, `CONFIG_OPTIONS`, `CONFIGURATION_TOKEN`, `CONFIGURATION_SERVICE_TOKEN`
- **Validation re-exports**: `ValidationPipe`, `ZodValidationPipe`, `createZodDto`, `TrimPipe`, `Parse*Pipe`, `DefaultValuePipe`
- **Versioning**: `VersioningManager`, `versioningManager`, `VersioningType` (`URI`/`HEADER`/`MEDIA_TYPE`/`CUSTOM`), `Version`, `VERSION_METADATA`, `VERSION_NEUTRAL`, plus helpers `normalizeRequestVersion`, `resolveEffectiveVersion`, `expandVersionedRoutePaths`; wired into the HTTP router through `app.enableVersioning(options?)` (see [API Versioning](/guide/versioning))

## Exports

```typescript
// Factory & application
export { OrbitFactory, BunFactory, GalaxyFactory, OrbitApplication, RequestHandler, RouteExplorer, RouteDefinition, OrbitResponse };

// Core classes
export { Container, ModuleScanner, ModuleCompiler, ValidationPipe, ExecutionPipeline, CorsMiddleware, StaticMiddleware, TimeoutMiddleware, MiddlewareRegistry, ModuleBoundaryError, validateModuleBoundaries };
export { CircuitBreaker, CircuitBreakerRegistry, circuitBreakerRegistry, CircuitOpenError, CircuitTimeoutError };
export { ClusterManager, GracefulShutdownManager };
export { VersioningManager, versioningManager, normalizeRequestVersion, resolveEffectiveVersion, expandVersionedRoutePaths };

// Decorators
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

// Tokens & interfaces
export {
  APP_GUARD, APP_PIPE, APP_INTERCEPTOR, APP_FILTER, APP_ENHANCER_TOKENS, CACHE_MANAGER, REQUEST,
  Scope, RequestMethod, VersioningType, VERSION_METADATA, VERSION_NEUTRAL,
  OnModuleInit, OnModuleDestroy, OnApplicationBootstrap, BeforeApplicationShutdown, OnApplicationShutdown,
  CanActivate, PipeTransform, OrbitInterceptor, GalaxyInterceptor, NestInterceptor, CallHandler,
  ExceptionFilter, ExecutionContext, ArgumentsHost, ArgumentMetadata, Middleware, MiddlewareFunction, NestModule, MiddlewareConsumer,
};
```

See [API Reference](/api/decorators) for full decorator semantics and [Guides](/guide/introduction) for usage patterns.