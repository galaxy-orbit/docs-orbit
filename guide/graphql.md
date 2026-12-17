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

`GraphQLHandler` executes GraphQL directly and does not run core `@UseGuards()` / interceptors on resolvers — enforce access inside resolvers or through the `context` factory. `@UseGuards`/`@CurrentUser` (if used) come from core/common/auth, not `orbit-graphql`:

```typescript
import { Resolver, Query, Context } from '@galaxy-stack/orbit-graphql';

@Resolver(() => User)
export class UserResolver {
  @Query(() => User)
  me(@Context() ctx: { request: Request; user?: User }) {
    return ctx.user ?? null;
  }
}
```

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
