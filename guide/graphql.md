# GraphQL

Orbit provides a code-first GraphQL implementation with decorators.

## Installation

```bash
bun add @galaxy-stack/orbit-graphql graphql
```

## Setup

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { GraphQLModule } from '@galaxy-stack/orbit-graphql';

@Module({
  imports: [
    GraphQLModule.forRoot({
      path: '/graphql',
      playground: true,
      introspection: true,
      resolvers: [UserResolver],
    }),
  ],
})
export class AppModule {}
```

`GraphQLModule.forRoot(options)` builds the schema and provides `GRAPHQL_SCHEMA` plus `'GraphQLHandler'`; resolvers listed in `resolvers` are registered as DI providers. The module does not mount an HTTP route by itself — resolve the handler and forward to it:

```typescript
const app = await OrbitFactory.create(AppModule);
const handler = await app.getContainer().resolve<GraphQLHandler>('GraphQLHandler');
app.use(async (request, next) => {
  if (new URL(request.url).pathname !== '/graphql') return next();
  return handler.handle(request);
});
await app.listen();
```

## Object Types

```typescript
import { ObjectType, Field, Int, ID } from '@galaxy-stack/orbit-graphql';

@ObjectType()
export class User {
  @Field(() => ID)
  id: string;

  @Field()
  name: string;

  @Field()
  email: string;

  @Field(() => Int)
  age: number;

  @Field(() => [Post])
  posts: Post[];
}
```

When `typeFn` is omitted, the `design:type` is used: `String` → `String`, `Number` → `Float`, `Boolean` → `Boolean`, `Date` → `DateTime` (ISO-8601), registered enum → GraphQL enum.

## Resolvers

```typescript
import { Resolver, Query, Mutation, Args, Int, ID } from '@galaxy-stack/orbit-graphql';

@Resolver(() => User)
export class UserResolver {
  constructor(private userService: UserService) {}

  @Query(() => [User])
  users() {
    return this.userService.findAll();
  }

  @Query(() => User, { nullable: true })
  user(@Args('id', { type: () => ID }) id: string) {
    return this.userService.findOne(id);
  }

  @Mutation(() => User)
  createUser(@Args('input') input: CreateUserInput) {
    return this.userService.create(input);
  }
}
```

`@Query(() => Type, options?)` / `@Mutation(() => Type, options?)` take a type-returning function; root fields and arguments are **non-null by default** — pass `{ nullable: true }` to make a field/argument optional. `@Args(name, { type?, nullable?, defaultValue? })` — omit `type` to infer from `design:paramtypes` (including `@InputType()`); use an `@ArgsType()` class with a bare `@Args()` to expand its fields into top-level arguments. `GraphQLHandler` answers **400** for malformed JSON, missing query, syntax errors and validation errors, and **200** with `errors` for resolver execution errors.

## Input Types

```typescript
import { InputType, Field } from '@galaxy-stack/orbit-graphql';

@InputType()
export class CreateUserInput {
  @Field()
  name: string;

  @Field()
  email: string;

  @Field({ nullable: true })
  age?: number;
}
```

## Field Resolvers

`@ResolveField()` attaches a resolver for a field declared on the target `@ObjectType()` (referenced via `@Resolver(() => User)`):

```typescript
@Resolver(() => User)
export class UserResolver {
  constructor(
    private userService: UserService,
    private postService: PostService,
  ) {}

  @ResolveField(() => [Post])
  async posts(@Parent() user: User) {
    return this.postService.findByUserId(user.id);
  }
}
```

## DataLoader

Prevent N+1 queries:

```typescript
import { createDataLoader } from '@galaxy-stack/orbit-graphql';

@Resolver(() => User)
export class UserResolver {
  private postsLoader = createDataLoader<number, Post[]>(
    async (userIds) => {
      const posts = await this.postService.findByUserIds(userIds);
      return userIds.map(id => posts.filter(p => p.userId === id));
    }
  );

  @ResolveField(() => [Post])
  async posts(@Parent() user: User) {
    return this.postsLoader.load(user.id);
  }
}
```

## Subscriptions

```typescript
import { Resolver, Subscription, Mutation, Args, PubSub } from '@galaxy-stack/orbit-graphql';

const pubSub = new PubSub();

@Resolver()
export class NotificationResolver {
  @Subscription(() => Notification, {
    name: 'notificationAdded',
    filter: (payload, variables) => {
      return payload.notificationAdded.userId === variables.userId;
    },
    resolve: (payload) => payload.notificationAdded,
  })
  notificationAdded(@Args('userId') userId: string) {
    return pubSub.asyncIterator('notificationAdded');
  }

  @Mutation(() => Notification)
  async sendNotification(@Args('input') input: SendNotificationInput) {
    const notification = await this.notificationService.create(input);
    await pubSub.publish('notificationAdded', { notificationAdded: notification });
    return notification;
  }
}
```

`@Subscription(typeFn?, options?)` or `@Subscription('name', options?)`; `filter(payload, variables, context, info)` filters the iterator, `resolve(payload, args, context, info)` maps the payload.

## Guards and Interceptors

Guards and interceptors run for **every resolver field** — queries, mutations, `@ResolveField` resolvers and subscriptions — with the same decorators and global providers as HTTP routes. `@UseGuards` / `@UseInterceptors` come from `@galaxy-stack/orbit-core` (or `@galaxy-stack/orbit-common`), and `@galaxy-stack/orbit-auth` / `@galaxy-stack/orbit-throttler` work on resolvers unchanged.

```typescript
import { APP_GUARD } from '@galaxy-stack/orbit-core';
import { AuthModule, JwtAuthGuard, Public, Roles, CurrentUser } from '@galaxy-stack/orbit-auth';
import { Resolver, Query, Args } from '@galaxy-stack/orbit-graphql';

@Resolver(() => User)
export class UserResolver {
  @Query(() => User)
  @Roles('admin')
  user(@Args('id') id: string, @CurrentUser('sub') userId: string) {
    return this.users.findById(id);
  }

  @Query(() => String)
  @Public()
  health() {
    return 'ok';
  }
}

// AppModule
imports: [
  GraphQLModule.forRoot({ resolvers: [UserResolver] }),
  AuthModule.forRoot({ jwt: { secret: process.env.JWT_SECRET! } }),
],
providers: [{ provide: APP_GUARD, useExisting: JwtAuthGuard }],
```

Execution order for a field:

1. `APP_GUARD` / `APP_INTERCEPTOR` providers (collection order; multiple providers are supported)
2. `app.useGlobalGuards()` / `app.useGlobalInterceptors()`
3. `GraphQLModule.forRoot({ guards, interceptors })` module-level entries (instances, classes or container tokens)
4. resolver class decorators
5. resolver method decorators

Guards reject the field with `Forbidden resource` (`FORBIDDEN`) or by throwing an `HttpException`; interceptors wrap the resolver call (`next.handle()`) and can transform the result. Every guard/interceptor receives a GraphQL-flavored `ExecutionContext`: `getType()` is `'graphql'`, `getClass()` / `getHandler()` are the resolver class and method, `getRequest()` is the HTTP `Request`, `getResponse()` is the per-request `OrbitResponse` (headers written there are merged into the response), `switchToRpc()` exposes the GraphQL context and `switchToWs()` the subscription field name.

```typescript
import { Throttle, SkipThrottle } from '@galaxy-stack/orbit-throttler';

@Resolver()
export class ProductResolver {
  @Query(() => [Product])
  @Throttle(20, 60) // 20 requests / 60s for this field
  products() {
    return this.products.findAll();
  }

  @Query(() => String)
  @SkipThrottle()
  ping() {
    return 'pong';
  }
}
```

Rate-limit headers (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After`) are written on the GraphQL HTTP response, and a rejected field carries `extensions: { code: 'TOO_MANY_REQUESTS', statusCode: 429, retryAfter, throttler }`. Each field is throttled independently (the key includes the resolver class and field name). Named tiers (`throttlers: [...]`, `@Throttle({ short: { ... } })`, `@SkipThrottle({ short: true })`, function-valued limits, `keyGenerator`) work on GraphQL fields too — see [Rate limiting](/guide/rate-limiting#named-multiple-limits).

### Errors, headers and status codes

GraphQL failures still return **HTTP 200** with an `errors` array. Guard/interceptor errors are normalized into `extensions`: `UnauthorizedException` → 401 `UNAUTHENTICATED`, `ForbiddenException` → 403 `FORBIDDEN`, `NotFoundException` → 404 `NOT_FOUND`, `ThrottlerException` → 429 `TOO_MANY_REQUESTS` (plus `retryAfter` and `throttler`), and arbitrary statuses map to e.g. `HTTP_418` / `PAYMENT_REQUIRED`. A plain `Error` thrown by a resolver has no `extensions`; an error that already carries `extensions` (for example a `GraphQLError` with a custom `code`) is preserved verbatim. For error bubbling, root `@Query` fields are non-null by default, so a rejected root field sets `data: null`; a nullable `@Field({ nullable: true })` or nullable root field yields partial data with the failed field set to `null`.

`@Res()` and guard/interceptor `getResponse()` writes are buffered and merged onto the final response (then secure headers are applied). `res.status()` / `res.json()` do not replace the GraphQL envelope.

### Parameters

Orbit/common parameter decorators work alongside the GraphQL ones (`@Args`, `@Context`, `@Parent`, `@Info`):

| Decorator | Value on a resolver |
|---|---|
| `@Req()` | the HTTP `Request` |
| `@Res()` | per-request `OrbitResponse` |
| `@Headers()` / `@Headers('X-Foo')` | lowercase header map / single header (case-insensitive) |
| `@Ip()` | first `X-Forwarded-For` entry, otherwise `'unknown'` |
| `@HostParam()` / `@HostParam('host')` | URL hostname |
| `@HostParam('hostname')` | `Host` header when present, else URL hostname |
| `@HostParam('sub')` | first label of the URL hostname |
| `@Session()` | per-request session object (fresh for each request; a guard may seed it) |
| `@CurrentUser()` / `@CurrentUser('sub')` | verified JWT payload / one claim (auth package) |
| `createParamDecorator(fn)` | `fn(data, executionContext)` with the GraphQL execution context |

`@Body()`, `@Query()`, `@Param()` and file decorators have no GraphQL equivalent — use `@Args()`.

### Subscriptions and raw execution

Guards and interceptors run when a subscription starts too. `GraphQLWebSocketServer` / `createSubscriptionServer` accept `onConnect`; return a context with a `request` so auth and throttler guards can read the headers:

```typescript
const ws = new GraphQLWebSocketServer({
  schema: handler.getSchema(),
  onConnect: (params: any) => ({
    request: new Request('ws://localhost/graphql', {
      headers: { authorization: params?.authorization ?? '' },
    }),
  }),
});
```

Raw `graphql({ schema, source, contextValue })` / `subscribe()` runs the same enhancement layer: pass `contextValue: { request }` (or `{ request, user }`) and `APP_GUARD` providers, module `guards` and resolver `@UseGuards()` are applied. Without a request an auth guard rejects with `No token provided`.

### Request-scoped resolvers

A resolver that injects `REQUEST` or depends on a `Scope.REQUEST` provider makes its handler request-scoped; `GraphQLHandler` then resolves a fresh handler per request automatically. Mount the handler on a controller route so the router opens the request scope:

```typescript
import { Controller, Post, Req } from '@galaxy-stack/orbit-core';
import type { GraphQLHandler } from '@galaxy-stack/orbit-graphql';

@Controller('graphql')
export class GraphQLController {
  constructor(private readonly handler: GraphQLHandler) {}

  @Post()
  handle(@Req() request: Request) {
    return this.handler.handle(request);
  }
}
```

When calling the handler from custom middleware, wrap the call in `container.runWithRequestScope(async () => { container.setRequestValue(REQUEST, request); return handler.handle(request); })` so the `REQUEST` token is bound. Request-scoped resolvers and `app.useGlobalGuards()` / `useGlobalInterceptors()` for GraphQL require `@galaxy-stack/orbit-core >= 0.3.1`; on older cores the handler falls back to the startup-resolved instance (global `APP_GUARD` providers, module options, class/method decorators and auth/throttling still work).

## Schema Directives

SDL directives such as `@deprecated` are expressed through `@Field` options `deprecationReason`/`description` (there is no `Directive` decorator in `orbit-graphql`; the federation `Directive` lives in `orbit-graphql-federation`):

```typescript
import { Field, ObjectType } from '@galaxy-stack/orbit-graphql';

@ObjectType()
export class User {
  @Field({ deprecationReason: 'Use fullName instead' })
  name: string;

  @Field()
  fullName: string;
}
```

## Enums

```typescript
import { registerEnumType, Field, ObjectType } from '@galaxy-stack/orbit-graphql';

export enum UserRole {
  ADMIN = 'ADMIN',
  USER = 'USER',
}

registerEnumType(UserRole, { name: 'UserRole' });

@ObjectType()
export class Profile {
  @Field(() => UserRole)
  role: UserRole;
}
```
