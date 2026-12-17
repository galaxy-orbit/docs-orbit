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

`ModuleScanner` registers all providers/controllers of every module in one shared container and does **not** isolate providers per module — `exports` mainly marks providers as public (and feeds global modules). Re-exporting a whole module (`exports: [CommonModule]`) is **not supported**; export individual providers (`exports: [CommonService]`).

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

## Module Re-exporting

Re-exporting an imported module is not supported by the scanner; export its providers instead:

```typescript
@Module({
  imports: [CommonModule],
  exports: [CommonService], // not exports: [CommonModule]
})
export class CoreModule {}
```

## Forward References

Handle circular dependencies between modules in `imports`:

```typescript
import { forwardRef } from '@galaxy-stack/orbit-core';

@Module({
  imports: [forwardRef(() => PostModule)],
})
export class UserModule {}
```

`forwardRef()` is only handled by `ModuleScanner` in `imports`. For circular provider dependencies (constructors), the container does not support `forwardRef` — split the logic or use a factory/setter to break the cycle.

## Global vs. Exports (Current Limitations)

- Module encapsulation (exports-only visibility) is not enforced; every provider lives in one flat container.
- `exports` entries that are modules are ignored (only provider tokens are meaningful).
- Providers of a global module are registered app-wide, ahead of regular modules.
