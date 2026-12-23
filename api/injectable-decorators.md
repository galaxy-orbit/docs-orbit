# Injectable Decorators

Decorators for dependency injection. Import them from `@galaxy-stack/orbit-core` or `@galaxy-stack/orbit-common` — both share the same metadata.

## @Injectable

Mark a class as an injectable provider. `@Injectable()` is optional for providers listed in a module's `providers` array (the container resolves classes on demand), but it is required for classes that are injected without being registered, and it is what carries a scope option.

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
export class UsersService {
  findAll() {
    return [];
  }
}
```

### Scope Options

```typescript
import { Injectable, Scope } from '@galaxy-stack/orbit-core';

@Injectable({ scope: Scope.DEFAULT })   // singleton (default) — one instance per app
export class SingletonService {}

@Injectable({ scope: Scope.REQUEST })   // one instance per request scope
export class RequestScopedService {}

@Injectable({ scope: Scope.TRANSIENT }) // fresh instance on every resolution
export class TransientService {}
```

A `DEFAULT` provider that depends (directly or transitively) on a `REQUEST`-scoped provider is automatically resolved with request scope. See [Dependency Injection](/guide/dependency-injection) for request scope and the `REQUEST` token.

## @Inject

Inject a provider by token (class, string, or symbol). Without `@Inject`, the container uses the constructor parameter type emitted by `emitDecoratorMetadata`.

```typescript
import { Injectable, Inject } from '@galaxy-stack/orbit-core';

@Injectable()
export class UsersService {
  constructor(
    @Inject('DATABASE_CONNECTION') private db: DatabaseConnection,
    @Inject(ConfigService) private config: ConfigService,
  ) {}
}
```

## @Optional

Mark a dependency as optional. If the token is missing (or a factory fails), the container injects `undefined` instead of throwing.

```typescript
import { Optional, Inject, Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
export class NotificationService {
  constructor(
    @Optional() @Inject('EMAIL_SERVICE') private emailService?: EmailService,
  ) {}

  notify(message: string) {
    if (this.emailService) {
      this.emailService.send(message);
    }
  }
}
```

## Custom Injection Tokens

`InjectionToken<T>` is a TypeScript **type** (`string | symbol | Type<T> | Abstract<T>`), not a class — there is no `new InjectionToken()`. Use a string or a `Symbol()`:

```typescript
import { Module, Injectable, Inject, type InjectionToken } from '@galaxy-stack/orbit-core';

export const CONFIG: InjectionToken<AppConfig> = Symbol('CONFIG');
export const LOGGER: InjectionToken<Logger> = Symbol('LOGGER');

@Module({
  providers: [
    { provide: CONFIG, useValue: { apiUrl: 'https://api.example.com' } },
    { provide: LOGGER, useFactory: () => new ConsoleLogger() },
  ],
})
export class AppModule {}

@Injectable()
export class ApiService {
  constructor(
    @Inject(CONFIG) private config: AppConfig,
    @Inject(LOGGER) private logger: Logger,
  ) {}
}
```

## Forward Reference

`forwardRef()` is resolved by the module scanner for **module imports** and by the DI container for **circular provider dependencies**, on a constructor parameter or a class property. Use `@Inject(forwardRef(() => Service))` and both providers resolve to the same singleton instances (`a.b === b && b.a === a`):

```typescript
import { Inject, Injectable, forwardRef } from '@galaxy-stack/orbit-core';

@Injectable()
export class AService {
  constructor(@Inject(forwardRef(() => BService)) private b: BService) {}
}

@Injectable()
export class BService {
  constructor(@Inject(forwardRef(() => AService)) private a: AService) {}
}

@Module({ imports: [forwardRef(() => PostModule)] })
export class UserModule {}
```

```typescript
@Injectable()
export class AService {
  @Inject(forwardRef(() => BService)) private b!: BService;
}
```

Property injection works both-sided or single-sided (`@Optional()` on a property leaves it `undefined`; bare `@Inject()` infers the token from `design:type`), and `forwardRef()` also works inside factory `inject: [forwardRef(...)]`, `useExisting` aliases and custom token providers. A cycle with no `forwardRef()` edge still throws `Circular dependency detected: A -> B -> A`, and a `forwardRef()` outside the cycle does not make it resolvable. `forwardRef` is exported from both `@galaxy-stack/orbit-core` (canonical) and `@galaxy-stack/orbit-common`.
