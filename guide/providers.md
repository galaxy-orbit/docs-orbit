# Providers

Providers are the fundamental concept in Orbit's dependency injection system. Services, repositories, factories, and helpers can all be providers.

## Basic Service

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
export class UserService {
  private users: User[] = [];

  findAll(): User[] {
    return this.users;
  }

  findOne(id: string): User | undefined {
    return this.users.find(u => u.id === id);
  }

  create(data: CreateUserDto): User {
    const user = { id: crypto.randomUUID(), ...data };
    this.users.push(user);
    return user;
  }
}
```

## Provider Types

### Class Providers

```typescript
@Module({
  providers: [UserService], // Shorthand
})
export class UserModule {}

// Equivalent to:
@Module({
  providers: [
    {
      provide: UserService,
      useClass: UserService,
    },
  ],
})
export class UserModule {}
```

### Value Providers

```typescript
@Module({
  providers: [
    {
      provide: 'CONFIG',
      useValue: {
        apiUrl: 'https://api.example.com',
        timeout: 5000,
      },
    },
  ],
})
export class AppModule {}
```

### Factory Providers

```typescript
@Module({
  providers: [
    {
      provide: 'DATABASE_CONNECTION',
      useFactory: async (config: ConfigService) => {
        return await createConnection(config.get('DATABASE_URL'));
      },
      inject: [ConfigService],
    },
  ],
})
export class DatabaseModule {}
```

### Existing Providers (Aliases)

```typescript
@Module({
  providers: [
    UserService,
    {
      provide: 'AliasedUserService',
      useExisting: UserService,
    },
  ],
})
export class UserModule {}
```

## Injection Scopes

### Singleton (Default)

One instance shared across the entire application:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
export class ConfigService {}
```

### Request Scope

New instance per request scope (the container runs each request inside `container.runWithRequestScope(fn)` when the app has request/transient-scoped providers or the route has enhancers, with the request available through the `REQUEST` token):

```typescript
import { Injectable, Inject, Scope, REQUEST } from '@galaxy-stack/orbit-core';

@Injectable({ scope: Scope.REQUEST })
export class RequestContextService {
  constructor(@Inject(REQUEST) private request: Request) {}
}
```

Outside a request scope, a `Scope.REQUEST` provider is created fresh on every resolve.

### Transient Scope

New instance every time it's injected:

```typescript
@Injectable({ scope: Scope.TRANSIENT })
export class LoggerService {}
```

## Optional Dependencies

```typescript
import { Injectable, Optional } from '@galaxy-stack/orbit-core';

@Injectable()
export class UserService {
  constructor(
    @Optional() private logger?: LoggerService
  ) {}
}
```

## Custom Injection Tokens

`InjectionToken<T>` is a TypeScript type (`string | symbol | Type<T> | Abstract<T>`) — there is no `new InjectionToken()`. Use a string or `Symbol()`:

```typescript
// tokens.ts
export const DATABASE_CONNECTION = Symbol('DATABASE_CONNECTION');

// module.ts
@Module({
  providers: [
    {
      provide: DATABASE_CONNECTION,
      useFactory: () => createConnection(),
    },
  ],
})
export class DatabaseModule {}

// service.ts
@Injectable()
export class UserRepository {
  constructor(
    @Inject(DATABASE_CONNECTION) private db: Connection
  ) {}
}
```

## Circular Dependencies

`forwardRef()` is resolved by the module scanner for **module imports** and by the container for **circular provider dependencies** (constructor parameters or class properties): `@Inject(forwardRef(() => OtherService))` breaks the cycle and both providers receive identical singletons (`a.b === b && b.a === a`). Property injection uses `@Inject(forwardRef(() => OtherService)) field!: OtherService` (with `@Optional()` leaving it `undefined` when missing). Cycles with no `forwardRef()` edge still throw `Circular dependency detected: A -> B -> A`, so a missed `forwardRef()` fails loudly rather than producing a partially constructed provider. `forwardRef` is exported from `@galaxy-stack/orbit-core` (canonical) and `@galaxy-stack/orbit-common`.
