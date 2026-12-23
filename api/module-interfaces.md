# Module Interfaces

Interfaces for module configuration, dynamic modules, providers and middleware modules.

## ModuleMetadata

```typescript
import type { Type, DynamicModule, ForwardReference, InjectionToken } from '@galaxy-stack/orbit-core';

type ModuleImport = Type | DynamicModule | ForwardReference | (() => Type | DynamicModule);
type ModuleExport = InjectionToken | Provider | DynamicModule | ForwardReference;

interface ModuleMetadata {
  imports?: ModuleImport[];
  controllers?: Type<any>[];
  providers?: Provider[];
  exports?: ModuleExport[];
  global?: boolean;
}
```

`imports` accepts module classes, `DynamicModule` objects, `forwardRef()` references, and lazy factories `() => Module`. Multiple dynamic modules built from the same class (e.g. `forRoot()` + `forFeature()`) each compile; static classes dedupe by metatype and the same `DynamicModule` object dedupes by identity. `exports` accepts provider tokens, provider objects, module classes, `DynamicModule` objects and `forwardRef()` entries. A module class in `exports` **re-exports** that module's exported providers transitively (private providers stay private); by default all providers are registered in one shared container, and `OrbitFactory.create(root, { strictModuleBoundaries: true })` enables compile-time boundary validation (`ModuleBoundaryError`) — see [Modules](/guide/modules#module-boundaries) and [Module Re-exporting](/guide/modules#module-re-exporting).

## DynamicModule

```typescript
interface DynamicModule extends ModuleMetadata {
  module: Type<any>;
  global?: boolean;
}
```

## Example Dynamic Module

```typescript
import { Module, type DynamicModule, type Type } from '@galaxy-stack/orbit-core';

@Module({})
export class DatabaseModule {
  static forRoot(options: DatabaseOptions): DynamicModule {
    return {
      module: DatabaseModule,
      global: true,
      providers: [
        { provide: 'DATABASE_OPTIONS', useValue: options },
        {
          provide: DatabaseService,
          useFactory: (opts: DatabaseOptions) => new DatabaseService(opts),
          inject: ['DATABASE_OPTIONS'],
        },
      ],
      exports: [DatabaseService],
    };
  }

  static forFeature(entities: Type<any>[]): DynamicModule {
    const providers = entities.map((entity) => ({
      provide: `REPOSITORY_${entity.name}`,
      useFactory: (db: DatabaseService) => db.getRepository(entity),
      inject: [DatabaseService],
    }));

    return {
      module: DatabaseModule,
      providers,
      exports: providers.map((p) => p.provide),
    };
  }
}
```

## Provider Types

```typescript
import type { InjectionToken, Type, Scope } from '@galaxy-stack/orbit-core';

interface ClassProvider<T = any> {
  provide: InjectionToken<T>;
  useClass: Type<T>;
  scope?: Scope;
}

interface ValueProvider<T = any> {
  provide: InjectionToken<T>;
  useValue: T;
}

interface FactoryProvider<T = any> {
  provide: InjectionToken<T>;
  useFactory: (...args: any[]) => T | Promise<T>;
  inject?: InjectionToken[];
  scope?: Scope;
}

interface ExistingProvider<T = any> {
  provide: InjectionToken<T>;
  useExisting: InjectionToken<T>;
}

type Provider<T = any> = Type<T> | ClassProvider<T> | ValueProvider<T> | FactoryProvider<T> | ExistingProvider<T>;
```

`useFactory` may be async — the container awaits it. `useExisting` creates an alias to another token.

## NestModule and MiddlewareConsumer

`NestModule` and `MiddlewareConsumer` are exported from `@galaxy-stack/orbit-core` (and `@galaxy-stack/orbit-common`). A module implementing `configure(consumer)` gets its middleware applied to matching routes:

```typescript
import { Module, type NestModule, type MiddlewareConsumer } from '@galaxy-stack/orbit-core';

@Module({ controllers: [UserController] })
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(LoggerMiddleware)
      .exclude({ path: 'health', method: RequestMethod.GET })
      .forRoutes('*');
  }
}
```

Middleware runs in registration order before routing: global `app.use()` middleware first, then module-configured middleware. See [Middleware](/guide/middleware).

## Global Modules

```typescript
import { Global, Module } from '@galaxy-stack/orbit-core';

@Global()
@Module({ providers: [ConfigService], exports: [ConfigService] })
export class ConfigModule {}
```

Both `@Global()` and `@Module({ global: true })` mark a class module global, and `global: true` on a `DynamicModule` works as well.
