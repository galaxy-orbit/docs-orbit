# @galaxy-stack/orbit-graphql

Code-first GraphQL with DataLoader and subscriptions.

## Installation

```bash
bun add @galaxy-stack/orbit-graphql graphql
```

## Setup

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { GraphQLModule } from '@galaxy-stack/orbit-graphql';
import { UserResolver } from './user.resolver';

@Module({
  imports: [
    GraphQLModule.forRoot({
      path: '/graphql',          // GraphQL endpoint handled by GraphQLHandler
      playground: true,          // Serve GraphiQL on GET /graphql
      introspection: true,       // Allow __schema / __type queries
      resolvers: [UserResolver], // Resolver classes are registered as DI providers
      loaders: {},               // Optional DataLoader factories by name
      security: {
        maxDepth: 10,
        maxComplexity: 1000,
        maxAliases: 30,
      },
    }),
  ],
})
export class AppModule {}
```

`GraphQLModule.forRoot(options)` builds the schema and provides `GRAPHQL_SCHEMA`, the options token and `'GraphQLHandler'`. `GraphQLModule.forRootAsync({ imports?, useFactory, inject?, resolvers? })` is also available. Resolver classes listed in `resolvers` are registered as providers so their constructor dependencies are injected by the container.

`GraphQLModule` does not mount the HTTP route itself: resolve the handler and forward requests:

```typescript
import { OrbitFactory } from '@galaxy-stack/orbit-core';
import type { GraphQLHandler } from '@galaxy-stack/orbit-graphql';
import { AppModule } from './app.module';

const app = await OrbitFactory.create(AppModule);
const handler = await app.getContainer().resolve<GraphQLHandler>('GraphQLHandler');
app.use(async (request, next) => {
  if (new URL(request.url).pathname !== '/graphql') return next();
  return handler.handle(request);
});
await app.listen();
```

`GraphQLModuleOptions`: `path`, `playground`, `introspection`, `autoSchemaFile`, `sortSchema`, `secureHeaders` (default `true`), `security`, `context`, `formatError`, `resolvers`, `loaders`, `guards`, `interceptors`.

## Object Types

```typescript
import { ObjectType, Field, Int, ID, Float } from '@galaxy-stack/orbit-graphql';

@ObjectType()
export class User {
  @Field(() => ID)
  id: string;

  @Field()
  email: string;

  @Field()
  name: string;

  @Field(() => Int, { nullable: true })
  age?: number;

  @Field(() => [Post])
  posts: Post[];

  @Field()
  createdAt: Date;

  @Field(() => Int)
  postCount: number;
}

@ObjectType()
export class Post {
  @Field(() => ID)
  id: string;

  @Field()
  title: string;

  @Field()
  content: string;

  @Field(() => User)
  author: User;
}
```

`@Field(typeFn?, options?)` accepts `{ name?, description?, nullable?, defaultValue?, deprecationReason?, complexity? }`. `ID`, `Int`, `Float` are Orbit scalar helpers that map to the GraphQL `ID`, `Int` and `Float` scalars. When no explicit `typeFn` is supplied, the runtime `design:type` is used: `String` → `String`, `Number` → `Float`, `Boolean` → `Boolean`, `Date` → `DateTime` (ISO-8601), and enum classes registered with `registerEnumType` → GraphQL enum. Fields are non-null unless `nullable: true`.

Interfaces: declare an `@InterfaceType()` class and list it on object types with `@ObjectType({ interfaces: [Node] })`. `ObjectType`/`InputType`/`InterfaceType` also accept `(name?, options?)`; `@ResolveField` can target interface fields.

```typescript
import { InterfaceType, ObjectType, Field, ID } from '@galaxy-stack/orbit-graphql';

@InterfaceType()
export class Node {
  @Field(() => ID) id: string;
}

@ObjectType({ interfaces: [Node] })
export class User {
  @Field(() => ID) id: string;
  @Field() name: string;
}
```

## Input Types

```typescript
import { InputType, Field } from '@galaxy-stack/orbit-graphql';

@InputType()
export class CreateUserInput {
  @Field()
  email: string;

  @Field()
  name: string;

  @Field({ nullable: true })
  age?: number;
}

@InputType()
export class UpdateUserInput {
  @Field({ nullable: true })
  email?: string;

  @Field({ nullable: true })
  name?: string;
}
```

## Resolvers

```typescript
import { Resolver, Query, Mutation, Args, Int, ID } from '@galaxy-stack/orbit-graphql';

@Resolver(() => User)
export class UserResolver {
  constructor(private userService: UserService) {}

  @Query(() => [User])
  async users(): Promise<User[]> {
    return this.userService.findAll();
  }

  @Query(() => User, { nullable: true })
  async user(@Args('id', { type: () => ID }) id: string): Promise<User | null> {
    return this.userService.findById(id);
  }

  @Mutation(() => User)
  async createUser(@Args('input') input: CreateUserInput): Promise<User> {
    return this.userService.create(input);
  }

  @Mutation(() => User)
  async updateUser(
    @Args('id', { type: () => ID }) id: string,
    @Args('input') input: UpdateUserInput,
  ): Promise<User> {
    return this.userService.update(id, input);
  }

  @Mutation(() => Boolean)
  async deleteUser(@Args('id', { type: () => ID }) id: string): Promise<boolean> {
    await this.userService.delete(id);
    return true;
  }
}
```

`@Args(name, { type?, nullable?, defaultValue?, description? })` — when `type` is omitted the argument type is inferred from the parameter's `design:paramtypes` (including `@InputType()` classes). Arguments are **non-null by default**; pass `{ nullable: true }` to make one optional. Root `@Query`/`@Mutation`/`@Subscription` fields are non-null by default too (`{ nullable: true }` unwraps the `NonNull` wrapper); object fields are non-null unless `nullable: true`.

`@ArgsType()` classes group arguments — `@Args()` with no name (or bound to an `@ArgsType()` parameter type) expands the class fields into top-level arguments:

```typescript
import { ArgsType, Field, Args } from '@galaxy-stack/orbit-graphql';

@ArgsType()
export class UsersArgs {
  @Field({ nullable: true }) limit?: number;
  @Field({ nullable: true }) offset?: number;
}

@Query(() => [User])
users(@Args() args: UsersArgs) { /* users(limit: 10, offset: 0) */ }
```

`@Context()`, `@Parent()`, `@Root()` and `@Info()` are also available.

## Field Resolvers

`@ResolveField()` attaches a resolver for a field already declared on the `@ObjectType()` target (referenced via `@Resolver(() => User)`):

```typescript
import { Resolver, ResolveField } from '@galaxy-stack/orbit-graphql';
import { Parent } from '@galaxy-stack/orbit-graphql';

@Resolver(() => User)
export class UserResolver {
  constructor(private postService: PostService) {}

  @ResolveField(() => [Post])
  async posts(@Parent() user: User): Promise<Post[]> {
    return this.postService.findByUserId(user.id);
  }

  @ResolveField(() => Int)
  async postCount(@Parent() user: User): Promise<number> {
    return this.postService.countByUserId(user.id);
  }
}
```

## DataLoader

Prevent N+1 queries with `createDataLoader` and module-level `loaders`:

```typescript
import {
  GraphQLModule,
  createDataLoader,
  Loader,
  DataLoader,
} from '@galaxy-stack/orbit-graphql';

GraphQLModule.forRoot({
  resolvers: [PostResolver],
  loaders: {
    users: () =>
      createDataLoader<number, User>(async (ids) => {
        const users = await usersService.findByIds(ids);
        return ids.map((id) => users.find((u) => u.id === id) ?? new Error('not found'));
      }),
  },
});

@Resolver(() => Post)
export class PostResolver {
  @ResolveField(() => User)
  async author(
    @Parent() post: Post,
    @Loader('users') usersLoader: DataLoader<number, User>,
  ): Promise<User> {
    return usersLoader.load(post.authorId);
  }
}
```

A loader can also be created per-resolver instance (`private authorLoader = createDataLoader(...)`). `DataLoader` exposes `load(key)`, `loadMany(keys)`, `clear(key)`, `clearAll()`, `prime(key, value)`; options: `cacheKeyFn`, `cache`, `maxBatchSize`, `batchScheduleFn`.

## Subscriptions

```typescript
import {
  Resolver,
  Subscription,
  Mutation,
  Args,
  PubSub,
} from '@galaxy-stack/orbit-graphql';

const pubSub = new PubSub();

@Resolver()
export class NotificationResolver {
  @Subscription(() => Notification, { name: 'notificationAdded' })
  notificationAdded() {
    return pubSub.asyncIterator('NOTIFICATION_ADDED');
  }

  @Mutation(() => Notification)
  async sendNotification(@Args('input') input: SendNotificationInput) {
    const notification = await this.notificationService.create(input);
    await pubSub.publish('NOTIFICATION_ADDED', { notificationAdded: notification });
    return notification;
  }
}
```

`@Subscription(typeFn?, { name?, filter?, resolve?, description?, nullable? })` also accepts `@Subscription('name', { filter })`. `filter(payload, variables, context, info)` filters the async iterator per subscription; `resolve(payload, args, context, info)` transforms each payload.

For WebSocket subscriptions use `createSubscriptionServer({ schema, context?, onConnect?, onDisconnect?, keepAlive? })` (or `new GraphQLWebSocketServer(...)`) and call `server.handleConnection(socket, request)` from your Bun WebSocket handler. `withFilter(asyncIteratorFn, filterFn)` is exported as a GraphQL-style helper.

## Context & Guards

`@Context()` injects the per-request context created from `GraphQLModuleOptions.context` (the handler adds `request`, `loaders` and a non-enumerable runtime handle; `user` from `AuthGuard` is available as `context.user`):

```typescript
import { Resolver, Query, Context } from '@galaxy-stack/orbit-graphql';

@Resolver()
export class SecureResolver {
  @Query(() => User)
  me(@Context() ctx: { request: Request; user?: User }): User | null {
    return ctx.user ?? null;
  }
}
```

Guards and interceptors are **executed** for every resolver field (queries, mutations, `@ResolveField` and subscriptions), using the same decorators and global providers as HTTP routes:

```typescript
import { APP_GUARD, UseGuards, UseInterceptors } from '@galaxy-stack/orbit-core';
import { JwtAuthGuard, Public, Roles, CurrentUser } from '@galaxy-stack/orbit-auth';
import { ThrottlerGuard, Throttle, SkipThrottle } from '@galaxy-stack/orbit-throttler';
import { Resolver, Query, Args } from '@galaxy-stack/orbit-graphql';

@Resolver(() => User)
@UseInterceptors(LoggingInterceptor)
export class UserResolver {
  @Query(() => User)
  @Roles('admin')
  @Throttle(20, 60)
  user(@Args('id') id: string, @CurrentUser('sub') sub: string) {
    return this.users.findById(id);
  }

  @Query(() => String)
  @Public()
  @SkipThrottle()
  health() {
    return 'ok';
  }
}

// AppModule providers: APP_GUARD `useExisting: JwtAuthGuard` and `useExisting: ThrottlerGuard`
```

Execution order per field: `APP_GUARD`/`APP_INTERCEPTOR` providers (collection order) → `app.useGlobalGuards()`/`useGlobalInterceptors()` → module `guards`/`interceptors` options → resolver class decorators → resolver method decorators. Guards returning `false` reject with `Forbidden resource`; `HttpException`-style errors map to GraphQL `extensions` (`code`, `statusCode`, plus `retryAfter`/`throttler` for rate limits). Resolver failures stay in the HTTP 200 `errors` envelope; root fields are non-null by default, so a rejected root field yields `data: null`, while nullable fields yield partial data.

Every guard/interceptor gets a GraphQL `ExecutionContext`:

| Member | GraphQL value |
|---|---|
| `getType()` | `'graphql'` |
| `getClass()` / `getHandler()` | resolver class / resolver method |
| `getRequest()` / `getResponse()` | HTTP `Request` / per-request `OrbitResponse` (headers merged into the response) |
| `switchToHttp()` | `getRequest()`, `getResponse()`, `getNext()` |
| `switchToRpc()` | `getData()` (root/args), `getContext()` (GraphQL context) |
| `switchToWs()` | `getData()`, `getPattern()` (field name) |

`GraphQLEnhancerRuntime` / `GraphQLExecutionContext` / `createGraphQLExecutionContext` / `resolveGraphQLEnhancerRuntime` / `enrichGraphQLError` / `normalizeGraphQLEnhancerError` / `graphQLStatusCodeToErrorCode` and `GRAPHQL_RUNTIME_KEY` are exported for advanced integrations and raw `graphql()` execution (the runtime is attached to the schema, so raw `graphql({ schema, source, contextValue: { request } })` and `subscribe()` also run `APP_GUARD`, module guards and resolver decorators; the WebSocket subscription server passes the connection context as `request`).

Request-scoped resolvers: a resolver injecting `REQUEST` or depending on a `Scope.REQUEST` provider causes `GraphQLHandler` to resolve a fresh handler per request. Mount the handler on a controller route (`@Controller('graphql')` with `@Post()` forwarding to `handler.handle(request)`) so the router opens the request scope; from custom middleware wrap the call in `container.runWithRequestScope(...)` and `container.setRequestValue(REQUEST, request)`. Requires `@galaxy-stack/orbit-core >= 0.3.1` (older cores fall back to the startup-resolved handler and to startup-resolved app global enhancers).

Orbit/common parameter decorators also resolve on resolvers: `@Req()`, `@Res()`, `@Headers()` / `@Headers('X-Foo')`, `@Ip()` (first `X-Forwarded-For`, else `'unknown'`), `@HostParam()` / `'host'` (URL hostname) / `'hostname'` (`Host` header) / `'sub'` (first hostname label), `@Session()` (per-request object) and `createParamDecorator()` (`(data, executionContext)`). `@CurrentUser()` resolves after guards run. `@Body`/`@Query`/`@Param` have no GraphQL equivalent — use `@Args()`.

### HTTP status codes

- **400** for malformed JSON, a non-object body, a missing/empty `query`, GraphQL syntax errors, and validation errors (unknown fields, wrong argument types, security rules such as depth/complexity/alias limits) — body `{ errors: [...] }`.
- **200** with `{ errors: [...] }` for resolver execution errors and errors thrown by the `context` factory.
- **500** only for unexpected server faults outside the above.
- **404** when the request path is not the configured `path`; **405** for non-POST requests (except `GET` when `playground` is enabled).

## Enums

```typescript
import { registerEnumType, Field, ObjectType } from '@galaxy-stack/orbit-graphql';

export enum UserRole {
  ADMIN = 'ADMIN',
  USER = 'USER',
  GUEST = 'GUEST',
}

registerEnumType(UserRole, {
  name: 'UserRole',
  description: 'User role enum',
});

@ObjectType()
export class Profile {
  @Field(() => UserRole)
  role: UserRole;
}
```

## Exports

```typescript
export {
  GraphQLModule,
  GraphQLHandler,
  GraphQLWebSocketServer,
  createSubscriptionServer,
  SchemaBuilder,
  Resolver,
  Query,
  Mutation,
  Subscription,
  ResolveField,
  Args,
  Context,
  Parent,
  Root,
  Info,
  Loader,
  ObjectType,
  InputType,
  InterfaceType,
  ArgsType,
  Field,
  Int,
  Float,
  ID,
  registerEnumType,
  PubSub,
  withFilter,
  DataLoader,
  createDataLoader,
  createDataLoaderContext,
  depthLimit,
  complexityLimit,
  aliasLimit,
  blockIntrospection,
  GRAPHQL_SCHEMA,
  GraphQLExecutionContext,
  createGraphQLExecutionContext,
  GraphQLEnhancerRuntime,
  registerGraphQLRuntime,
  getRegisteredGraphQLRuntime,
  attachGraphQLRuntime,
  resolveGraphQLEnhancerRuntime,
  enrichGraphQLError,
  normalizeGraphQLEnhancerError,
  graphQLStatusCodeToErrorCode,
  applyCommonParameterDecorators,
  GRAPHQL_RUNTIME_KEY,
};
```
