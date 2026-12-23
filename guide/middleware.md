# Middleware

Middleware runs before route handlers. Orbit middleware is **fetch-style**: `(request: Request, next: () => Promise<Response>) => Promise<Response>`, where `request` is the native Web `Request` and `next()` returns the final `Response`. Class-based middleware implements `NestMiddleware` (`use(request, next)`).

## Creating Middleware

### Functional Middleware

```typescript
import type { MiddlewareFunction } from '@galaxy-stack/orbit-core';

export const loggerMiddleware: MiddlewareFunction = async (request, next) => {
  console.log(`[${new Date().toISOString()}] ${request.method} ${request.url}`);
  return next();
};
```

### Class Middleware

`NestMiddleware` is defined in `@galaxy-stack/orbit-common` and is also available from `@galaxy-stack/orbit-core` when re-exported by the middleware barrel; import it from `@galaxy-stack/orbit-common` if your installed core version does not re-export it. Any class with `use(request, next)` also works without implementing the interface.

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import type { NestMiddleware } from '@galaxy-stack/orbit-common';

@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(request: Request, next: () => Promise<Response>): Promise<Response> {
    console.log(`Request: ${request.method} ${request.url}`);
    return next();
  }
}
```

## Applying Middleware

### Global Middleware

```typescript
const app = await BunFactory.create(AppModule);
app.use(loggerMiddleware);
```

`app.use(middleware, { forRoutes, exclude })` accepts path pattern arrays (strings such as `'/users/*'`). `app.use()` also accepts `CorsMiddleware`, `StaticMiddleware`, class middleware and instances.

### Module-based Middleware

`NestModule`, `MiddlewareConsumer` and `RequestMethod` are exported from `@galaxy-stack/orbit-core`: 

```typescript
import { Module, type MiddlewareConsumer, type NestModule } from '@galaxy-stack/orbit-core';

@Module({
  controllers: [UserController],
})
export class UserModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(LoggerMiddleware)
      .forRoutes('/users', '/posts');
  }
}
```

`consumer.apply(...middlewares).forRoutes(...routes)` and `.exclude(...routes)` accept:

- path strings — `'/users'`, `'/users/*'`, `'*'` (a missing leading `/` is normalized, so `'users'` works too)
- route objects `{ path, method }` — `path` is normalized the same way; `method` accepts a method name, an array, or `RequestMethod.ALL`
- controller classes — expand to the controller's `@Controller()` prefix (`'/users'`), or to each decorated route path when the controller has no prefix (to `'*'` when it has neither)

### Route-specific Middleware

```typescript
import { Module, RequestMethod, type MiddlewareConsumer, type NestModule } from '@galaxy-stack/orbit-core';

@Module({})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(AuthMiddleware)
      .forRoutes(
        { path: '/users', method: RequestMethod.ALL },
        { path: '/posts', method: RequestMethod.POST },
      );
  }
}
```

### Excluding Routes

```typescript
consumer
  .apply(AuthMiddleware)
  .exclude(
    { path: '/auth/login', method: RequestMethod.POST },
    { path: '/auth/register', method: RequestMethod.POST },
  )
  .forRoutes('*');
```

`exclude` and `forRoutes` are evaluated against the request pathname and HTTP method before the middleware runs. `exclude` wins over `forRoutes`. With `app.setGlobalPrefix(prefix)` set, middleware paths follow the configured routes: `getRoutes()` includes the prefix, so `forRoutes` patterns match the prefixed path (e.g. `/api/users`), and the version-stripped/raw matching rules from [API Versioning](/guide/versioning) still apply.

## Middleware Order

Actual execution order for a request:

1. `CorsMiddleware` if `OrbitFactory.create(AppModule, { cors: ... })` was configured
2. Module-configured middleware from `NestModule.configure()` (in the order modules/providers were compiled)
3. Middleware registered with `app.use(...)` after `create()` (in registration order)

All middleware run before guards, interceptors, pipes and the route handler. Within the same list, middleware runs in registration order and awaits `next()`; code before `await next()` runs on the way in, code after runs on the way out.

```typescript
app.use(requestIdMiddleware);   // 1st among app.use()
app.use(timingMiddleware);      // 2nd
app.use(loggerMiddleware);      // 3rd
```

## Built-in Middleware

### CORS Middleware

```typescript
import { BunFactory, CorsMiddleware } from '@galaxy-stack/orbit-core';

const app = await BunFactory.create(AppModule);
app.use(new CorsMiddleware({
  origin: ['https://example.com'],
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,
}));
// Shortcut: app.enableCors({ origin: ['https://example.com'] });
```

### Static Files Middleware

```typescript
import { StaticMiddleware } from '@galaxy-stack/orbit-core';

app.use(new StaticMiddleware({
  root: './public',
  prefix: '/static',
  maxAge: 86400,
  etag: true,
}));
// Shortcut: app.useStaticAssets({ root: './public', prefix: '/static' });
```

`StaticMiddleware` only handles matching static paths and calls `next()` otherwise.

## Common Middleware Examples

### Authentication Middleware

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import type { NestMiddleware } from '@galaxy-stack/orbit-common';

@Injectable()
export class AuthMiddleware implements NestMiddleware {
  constructor(private authService: AuthService) {}

  async use(request: Request, next: () => Promise<Response>): Promise<Response> {
    const token = request.headers.get('authorization')?.replace('Bearer ', '');

    if (token) {
      try {
        const user = await this.authService.validateToken(token);
        (request as any).user = user;
      } catch {
        // Invalid token — continue without user
      }
    }

    return next();
  }
}
```

### Request ID Middleware

```typescript
export const requestIdMiddleware: MiddlewareFunction = async (request, next) => {
  const requestId = request.headers.get('x-request-id') || crypto.randomUUID();
  const response = await next();
  const headers = new Headers(response.headers);
  headers.set('x-request-id', requestId);
  return new Response(response.body, { status: response.status, headers });
};
```

### Timing Middleware

```typescript
export const timingMiddleware: MiddlewareFunction = async (request, next) => {
  const start = Date.now();
  const response = await next();
  const headers = new Headers(response.headers);
  headers.set('x-response-time', `${Date.now() - start}ms`);
  return new Response(response.body, { status: response.status, headers });
};
```

(`Response.headers` is immutable, so modifying headers requires cloning the response as shown, or using the core secure-header helpers.)

## Async Middleware

Middleware can be async:

```typescript
export const asyncMiddleware: MiddlewareFunction = async (request, next) => {
  await someAsyncOperation();
  const response = await next();
  await anotherAsyncOperation();
  return response;
};
```

See [NestModule and MiddlewareConsumer](/api/module-interfaces) and [api/pipeline-interfaces](/api/pipeline-interfaces).
