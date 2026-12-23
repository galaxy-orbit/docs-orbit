# Interface Module

Interface cho cấu hình module, module động, provider và module middleware.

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

`imports` nhận class module, object `DynamicModule`, tham chiếu `forwardRef()`, và factory lười `() => Module`. Nhiều module động cùng một class (vd. `forRoot()` + `forFeature()`) đều được biên dịch; class tĩnh dedupe theo metatype và cùng một object `DynamicModule` dedupe theo danh tính. `exports` nhận token provider, object provider, class module, object `DynamicModule` và entry `forwardRef()`. Class module trong `exports` **re-export** các provider được export của module đó một cách bắc cầu (provider riêng tư vẫn riêng tư); mặc định mọi provider được đăng ký vào một container dùng chung, và `OrbitFactory.create(root, { strictModuleBoundaries: true })` bật kiểm tra ranh giới lúc compile (`ModuleBoundaryError`) — xem [Module](/vi/guide/modules#ranh-gioi-module) và [Re-export Module](/vi/guide/modules#re-export-module).

## DynamicModule

```typescript
interface DynamicModule extends ModuleMetadata {
  module: Type<any>;
  global?: boolean;
}
```

## Ví dụ Module động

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

## Kiểu Provider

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

`useFactory` có thể async — container await nó. `useExisting` tạo alias tới token khác.

## NestModule và MiddlewareConsumer

`NestModule` và `MiddlewareConsumer` được export từ `@galaxy-stack/orbit-core` (và `@galaxy-stack/orbit-common`). Module cài `configure(consumer)` sẽ áp dụng middleware cho các route khớp:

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

Middleware chạy theo thứ tự đăng ký trước khi định tuyến: middleware toàn cục `app.use()` trước, rồi middleware cấu hình theo module. Xem [Middleware](/vi/guide/middleware).

## Module toàn cục

```typescript
import { Global, Module } from '@galaxy-stack/orbit-core';

@Global()
@Module({ providers: [ConfigService], exports: [ConfigService] })
export class ConfigModule {}
```

Cả `@Global()` và `@Module({ global: true })` đều đánh dấu class module là toàn cục, và `global: true` trên `DynamicModule` cũng hoạt động.
