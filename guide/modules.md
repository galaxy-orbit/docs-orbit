# Modules

Modules are the fundamental building blocks of Orbit applications. They help organize your code into cohesive blocks of functionality.

## Overview

A module is a class decorated with `@Module()` that provides metadata about how the application should be structured.

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { UserController } from './user.controller';
import { UserService } from './user.service';

@Module({
  controllers: [UserController],
  providers: [UserService],
})
export class UserModule {}
```

## Module Decorator Options

| Property | Description |
|----------|-------------|
| `imports` | Modules to import (module class, `DynamicModule`, `forwardRef()`, or lazy factory `() => Module`) |
| `controllers` | Controllers to be instantiated |
| `providers` | Providers to be instantiated by the DI container |
| `exports` | Providers to expose to other modules (metadata — see limitations below) |
| `global` | Marks the module global; equivalent to `@Global()` |

## Feature Modules

Organize your application by feature:

```typescript
// users/user.module.ts
@Module({
  controllers: [UserController],
  providers: [UserService, UserRepository],
  exports: [UserService],
})
export class UserModule {}

// posts/post.module.ts
@Module({
  imports: [UserModule], // Import UserModule to use UserService
  controllers: [PostController],
  providers: [PostService],
})
export class PostModule {}
```

`ModuleScanner` registers all providers/controllers of every module in one shared container and does **not** isolate providers per module — `exports` marks providers as public (and feeds global modules, strict boundary validation and devtools graphs). A module can also be listed in `exports` to **re-export** everything it exports; see [Module Re-exporting](#module-re-exporting).

## Root Module

Every application has a root module:

```typescript
@Module({
  imports: [
    ConfigModule.forRoot(),
    DatabaseModule.forRoot(),
    UserModule,
    PostModule,
  ],
})
export class AppModule {}
```

## Global Modules

A module is global when it is decorated with `@Global()`, declared with `@Module({ global: true })`, or returned as a `DynamicModule` with `global: true`. Providers of a global module are registered for the whole application (immediately during compile):

```typescript
import { Global, Module } from '@galaxy-stack/orbit-core';

@Global()
@Module({
  providers: [ConfigService],
  exports: [ConfigService],
})
export class ConfigModule {}
```

Or with a dynamic module:

```typescript
@Module({})
export class ConfigModule {
  static forRoot(options: ConfigOptions = {}): DynamicModule {
    return {
      module: ConfigModule,
      global: true,
      providers: [ConfigService, { provide: CONFIG_OPTIONS, useValue: options }],
      exports: [ConfigService],
    };
  }
}
```

## Dynamic Modules

Create configurable modules:

```typescript
import { Module, type DynamicModule } from '@galaxy-stack/orbit-core';

@Module({})
export class DatabaseModule {
  static forRoot(options: DatabaseOptions): DynamicModule {
    return {
      module: DatabaseModule,
      providers: [
        {
          provide: 'DATABASE_OPTIONS',
          useValue: options,
        },
        DatabaseService,
      ],
      exports: [DatabaseService],
      global: true,
    };
  }
}
```

### Multiple dynamic modules from one class

Every **dynamic module instance** is compiled independently, so a module class can expose several factories in the same `imports` array:

```typescript
@Module({
  imports: [
    DatabaseModule.forRoot({ type: 'sqlite', database: ':memory:' }),
    DatabaseModule.forFeature([User], new Map([[User, users]])),
  ],
})
export class AppModule {}
```

`forRoot()` and `forFeature()` both return a `DynamicModule` whose `module` is `DatabaseModule`; both are scanned, both contribute their providers/exports, and their providers do not overwrite each other. The rules:

- **Dynamic modules dedupe by object identity.** Two distinct objects returned from `forRoot()` / `forFeature()` (or two `forFeature` calls for different entities) each compile. The *same* `DynamicModule` object referenced twice is compiled once.
- **Static modules dedupe by class.** A class module imported through several paths (diamond imports) compiles once and shares its providers.
- `getAllModules()` / devtools list every compiled module instance (one entry per distinct dynamic module plus one per static class).
- Global `APP_GUARD` / `APP_PIPE` / `APP_INTERCEPTOR` / `APP_FILTER` providers are collected per compiled instance: two distinct dynamic instances contribute separately, a shared instance contributes once.
- `configure()` middleware still runs once per module class even when several dynamic instances share it.

## Module Re-exporting

An `exports` entry may be a **module class** as well as a provider token. Listing an imported module re-exports its exported providers transitively, so consumers of `CoreModule` can inject everything `CommonModule` exports without importing `CommonModule` themselves:

```typescript
@Module({
  providers: [CommonService],
  exports: [CommonService],
})
export class CommonModule {}

@Module({
  imports: [CommonModule],
  exports: [CommonModule], // re-exports CommonService transitively
})
export class CoreModule {}

@Module({
  imports: [CoreModule],
  controllers: [UsersController], // may now inject CommonService
})
export class UsersModule {}
```

- Re-exports are resolved through the import chain, so `A exports B`, `B exports C` makes `C`'s exported providers visible to importers of `A`.
- Under `strictModuleBoundaries: true`, a provider may inject tokens exported by a re-exported module exactly like direct `imports` exports; private providers of a re-exported module stay private.
- Re-exporting does not change the shared runtime container: `exports` still describes visibility metadata (used by boundary validation and global modules), and each token keeps a single shared instance.

## Forward References

Handle circular dependencies between modules in `imports`:

```typescript
import { forwardRef } from '@galaxy-stack/orbit-core';

@Module({
  imports: [forwardRef(() => PostModule)],
})
export class UserModule {}
```

`forwardRef()` is handled by `ModuleScanner` in `imports` and by the DI container for **circular provider dependencies** — decorate a constructor parameter with `@Inject(forwardRef(() => OtherService))` (see [Circular Dependencies](/guide/dependency-injection#circular-dependencies)). Truly unresolvable cycles still throw `Circular dependency detected: A -> B -> A`.

## Module Boundaries

By default Orbit keeps a **single shared container**: `ModuleScanner` registers every module's providers in one container, so a provider can be resolved across modules even without `exports`. `exports` is retained as public metadata (used for global modules and devtools graphs), and a token still resolves to **one shared instance** across every module that injects it (the same shared-instance caveat as NestJS).

You can opt into **compile-time boundary validation** without giving up that runtime model:

```typescript
import { OrbitFactory, ModuleBoundaryError } from '@galaxy-stack/orbit-core';

// Fails fast at bootstrap if any provider/controller injects a token it cannot see
const app = await OrbitFactory.create(AppModule, { strictModuleBoundaries: true });
```

With `strictModuleBoundaries: true` (`false` by default), the compiler validates every compiled module before registering anything. A provider, controller, or module class may inject a token only when it is:

- **declared in the same module** (its own `providers` / `controllers`);
- **exported by a module it imports** directly, or re-exported transitively through the import chain;
- **provided by a global module** — `@Global()`, `@Module({ global: true })`, or a `DynamicModule` with `global: true`;
- a **framework token**: `Container`, `REQUEST`, `APP_GUARD`, `APP_PIPE`, `APP_INTERCEPTOR`, `APP_FILTER`, or any module class.

Optional dependencies (`@Optional()`) are exempt — they are allowed to resolve to `undefined`. When validation fails, bootstrap rejects with a **`ModuleBoundaryError`** that aggregates every violation instead of stopping at the first one:

```typescript
try {
  await OrbitFactory.create(AppModule, { strictModuleBoundaries: true });
} catch (error) {
  if (error instanceof ModuleBoundaryError) {
    for (const violation of error.violations) {
      console.error(violation.module.name, violation.consumerKind, violation.consumer, '->', violation.dependency);
      console.error(violation.message);
    }
  }
}
```

Each violation carries `{ module, consumerKind: 'provider' | 'controller' | 'module', consumer, dependency, message }`; `error.message` already lists every offender and how to fix it (declare the provider locally, import a module that exports it, or mark its module `@Global()`). `ModuleBoundaryError`, `validateModuleBoundaries` and the `ModuleBoundaryViolation` type are exported from `@galaxy-stack/orbit-core`, and `new ModuleCompiler(container, scanner, { strictModuleBoundaries: true })` exposes the same validation to custom tooling.

Design notes:

- **Default stays flat.** Without the option, cross-module injection keeps working exactly as before — nothing breaks for existing apps or libraries that rely on shared providers without `exports`.
- **Validation is a bootstrap check, not a runtime sandbox.** The container still resolves any registered token; strict mode catches unintended cross-module dependencies while the module graph is compiled.
- `exports` entries that are **modules** re-export that module's exported providers (transitively); private (non-exported) providers never become visible through a re-export.
- Providers of a global module are registered app-wide, ahead of regular modules.
