# Dependency Injection

Orbit's Dependency Injection (DI) system manages the creation and lifecycle of your application's components.

## How It Works

When you use the `@Injectable()` decorator, Orbit registers the class with the DI container. Constructor parameters are automatically resolved via `design:paramtypes` (requires `experimentalDecorators` + `emitDecoratorMetadata`):

```typescript
@Injectable()
export class UserService {
  constructor(
    private databaseService: DatabaseService,
    private loggerService: LoggerService,
  ) {}
}
```

The container:
1. Reads constructor parameter types via reflection
2. Resolves each dependency recursively
3. Creates and caches instances based on scope
4. Injects resolved dependencies

## Container Resolution Flow

```text
container.resolve(UserController)
        |
        v
  Read constructor params (design:paramtypes + @Inject overrides)
        |
        v
  Resolve each dependency (recursive)
        |
        v
  new UserController(userService, authService)  [cached per scope]
```

`container.resolve(token)` (async) and `container.get(token)` (sync, returns an already-resolved instance or `undefined`) exist; `container.has(token)` checks registration; `container.getAllInstances()` resolves every provider. `container.runWithRequestScope(fn)` runs `fn` inside an `AsyncLocalStorage` request scope; `container.setRequestValue(REQUEST, request)` binds the current request there and `container.isInRequestScope()` reports whether a scope is active.

## Registration Methods

### Using @Injectable()

```typescript
import { Injectable, Module } from '@galaxy-stack/orbit-core';

@Injectable()
export class UserService {}

@Module({
  providers: [UserService],
})
export class UserModule {}
```

### Using Provider Objects

```typescript
@Module({
  providers: [
    { provide: UserService, useClass: UserService },
    { provide: 'API_KEY', useValue: 'secret-key' },
    {
      provide: 'CONNECTION',
      useFactory: (config: ConfigService) => createConnection(config),
      inject: [ConfigService],
    },
    { provide: 'ALIAS', useExisting: UserService },
  ],
})
export class AppModule {}
```

## Injection Tokens

### Class Tokens

```typescript
@Injectable()
export class UserService {}

// Inject by class reference
constructor(private userService: UserService) {}
```

### String Tokens

```typescript
{ provide: 'DATABASE_URL', useValue: 'postgres://...' }

// Inject with @Inject
constructor(@Inject('DATABASE_URL') private dbUrl: string) {}
```

### Symbol Tokens

```typescript
import { Inject } from '@galaxy-stack/orbit-core';

const DATABASE = Symbol('DATABASE');

{ provide: DATABASE, useFactory: createDb }

constructor(@Inject(DATABASE) private db: Database) {}
```

### Optional Dependencies

```typescript
import { Injectable, Optional } from '@galaxy-stack/orbit-core';

@Injectable()
export class UserService {
  constructor(@Optional() private logger?: LoggerService) {}
}
```

## Scopes

### Singleton (Default)

```typescript
@Injectable() // or @Injectable({ scope: Scope.DEFAULT })
export class ConfigService {}
```

- Created once when first requested
- Same instance shared everywhere
- Lives for the application lifetime

### Request

```typescript
import { Injectable, Inject, Scope, REQUEST } from '@galaxy-stack/orbit-core';

@Injectable({ scope: Scope.REQUEST })
export class RequestLogger {
  constructor(@Inject(REQUEST) private request: Request) {}
}
```

- Every HTTP request runs inside its own `AsyncLocalStorage` scope (`container.runWithRequestScope`), with the `REQUEST` token bound to the current Web `Request`
- One instance per request scope; garbage collected with the scope
- Outside a request scope, each `resolve()` creates a fresh instance; resolving the `REQUEST` token outside a request scope throws a descriptive error
- Injecting `REQUEST` does **not** require `@Injectable({ scope: Scope.REQUEST })`: since `@galaxy-stack/orbit-core 0.3.1` a provider (or controller) that injects the `REQUEST` token is automatically request-scoped, so it can never leak the first request's instance to later ones

### Transient

```typescript
@Injectable({ scope: Scope.TRANSIENT })
export class TemporaryService {}
```

- New instance on every resolution/injection (within a request scope it is recreated per resolution, not cached in the store)
- Never shared
- Useful for stateful services

## Scope Bubbling

A `DEFAULT` provider or controller that depends (directly or transitively) on a `REQUEST` provider becomes request-scoped automatically — the container computes the effective scope from the provider's constructor dependencies (or factory `inject` list) and caches it:

```typescript
@Injectable({ scope: Scope.REQUEST })
export class RequestContext {}

@Injectable() // effective scope: REQUEST because of its dependency
export class UserService {
  constructor(private ctx: RequestContext) {}
}
```

The same bubbling applies to controllers: a controller whose constructor depends on a request-scoped provider is resolved per request and receives the request-bound instance. `useExisting` aliases inherit the effective scope of their target, so aliasing a request-scoped provider (e.g. `{ provide: APP_GUARD, useExisting: RequestScopedGuard }`) resolves per request instead of caching the first request's instance. `container.getEffectiveScope(token)` (public since 0.3.1) returns the computed `Scope.REQUEST` / `DEFAULT` / `TRANSIENT`, or `undefined` for an unknown token.

## Async Providers

`useFactory` supports async; the container awaits the factory before injecting:

```typescript
{
  provide: 'DATABASE',
  useFactory: async () => {
    const connection = await createConnection();
    await connection.runMigrations();
    return connection;
  },
}
```

## Circular Dependencies

`forwardRef()` is resolved by the module scanner for **module imports**. The container does **not** resolve `forwardRef(() => Service)` in constructor injectors — inject a forward reference as a provider dependency and it fails or produces the wrapper object. Circular provider dependencies are reported as `Circular dependency detected: A -> B -> A`. Break cycles with a factory provider, an `@Optional()` dependency, or a shared third service:

```typescript
import { forwardRef } from '@galaxy-stack/orbit-core';

@Module({
  imports: [forwardRef(() => PostModule)],
})
export class UserModule {}
```

## Module Boundaries

By default `ModuleScanner` registers providers of every module in **one shared container**, so a provider can be resolved across modules even without `exports`; a token resolves to one shared instance across every importer. `exports` is public metadata (and feeds global modules and devtools graphs). Still list providers you intend to share in `exports`:

```typescript
@Module({
  providers: [UserService],
  exports: [UserService],
})
export class UserModule {}
```

To enforce those boundaries at compile time, opt into strict validation:

```typescript
const app = await OrbitFactory.create(AppModule, { strictModuleBoundaries: true });
```

Bootstrap then throws `ModuleBoundaryError` (listing every violation) if any provider or controller injects a token that is not declared in its own module, exported by its imports (directly or via re-export), provided by a global module, a framework token (`Container`, `REQUEST`, `APP_*`), or an `@Optional()` dependency. The container itself is unchanged: the default mode stays flat and shared. See [Module boundaries](/guide/modules#module-boundaries) for the full rules and error shape.

See [Modules](/guide/modules) and [Providers](/guide/providers).
