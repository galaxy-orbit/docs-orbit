# @galaxy-stack/orbit-graphql

GraphQL code-first với DataLoader và subscription.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-graphql graphql
```

## Thiết lập

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { GraphQLModule } from '@galaxy-stack/orbit-graphql';
import { UserResolver } from './user.resolver';

@Module({
  imports: [
    GraphQLModule.forRoot({
      path: '/graphql',          // Endpoint GraphQL do GraphQLHandler xử lý
      playground: true,          // Phục vụ GraphiQL trên GET /graphql
      introspection: true,       // Cho phép truy vấn __schema / __type
      resolvers: [UserResolver], // Lớp resolver được đăng ký làm provider DI
      loaders: {},               // Factory DataLoader tùy chọn theo tên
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

`GraphQLModule.forRoot(options)` tạo schema và cung cấp `GRAPHQL_SCHEMA`, token tùy chọn và `'GraphQLHandler'`. Ngoài ra có `GraphQLModule.forRootAsync({ imports?, useFactory, inject?, resolvers? })`. Các lớp resolver trong `resolvers` được đăng ký làm provider để container inject phụ thuộc constructor.

`GraphQLModule` không tự gắn route HTTP: resolve handler và chuyển tiếp request:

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

`GraphQLModuleOptions`: `path`, `playground`, `introspection`, `autoSchemaFile`, `sortSchema`, `secureHeaders` (mặc định `true`), `security`, `context`, `formatError`, `resolvers`, `loaders`.

## Kiểu đối tượng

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

`@Field(typeFn?, options?)` nhận `{ name?, description?, nullable?, defaultValue?, deprecationReason?, complexity? }`. `ID`, `Int`, `Float` là helper scalar của Orbit, ánh xạ tới scalar `ID`, `Int`, `Float` của GraphQL. Khi không truyền `typeFn`, kiểu runtime `design:type` được dùng: `String` → `String`, `Number` → `Float`, `Boolean` → `Boolean`, `Date` → `DateTime` (ISO-8601), và enum đã đăng ký bằng `registerEnumType` → GraphQL enum. Trường là non-null trừ khi `nullable: true`.

Interface: khai báo lớp `@InterfaceType()` và liệt kê trên object type bằng `@ObjectType({ interfaces: [Node] })`. `ObjectType`/`InputType`/`InterfaceType` cũng nhận `(name?, options?)`; `@ResolveField` có thể nhắm field của interface.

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

## Kiểu đầu vào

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

## Resolver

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

`@Args(name, { type?, nullable?, defaultValue?, description? })` — khi bỏ `type`, kiểu tham số được suy ra từ `design:paramtypes` (bao gồm lớp `@InputType()`). Tham số **mặc định non-null**; truyền `{ nullable: true }` để cho phép bỏ trống. Field gốc `@Query`/`@Mutation`/`@Subscription` cũng mặc định non-null (`{ nullable: true }` bỏ bọc `NonNull`); field của object non-null trừ khi `nullable: true`.

Lớp `@ArgsType()` gom nhiều tham số — `@Args()` không tên (hoặc gắn với tham số kiểu `@ArgsType()`) mở rộng các field của lớp thành tham số cấp cao nhất:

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

Ngoài ra có `@Context()`, `@Parent()`, `@Root()` và `@Info()`.

## Field Resolver

`@ResolveField()` gắn resolver cho trường đã khai báo trên `@ObjectType()` đích (tham chiếu qua `@Resolver(() => User)`):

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

Ngăn chặn truy vấn N+1 với `createDataLoader` và `loaders` cấp module:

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

Loader cũng có thể tạo theo từng instance resolver (`private authorLoader = createDataLoader(...)`). `DataLoader` có `load(key)`, `loadMany(keys)`, `clear(key)`, `clearAll()`, `prime(key, value)`; tùy chọn: `cacheKeyFn`, `cache`, `maxBatchSize`, `batchScheduleFn`.

## Subscription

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

`@Subscription(typeFn?, { name?, filter?, resolve?, description?, nullable? })` cũng nhận `@Subscription('name', { filter })`. `filter(payload, variables, context, info)` lọc async iterator cho từng subscription; `resolve(payload, args, context, info)` biến đổi từng payload.

Với subscription WebSocket, dùng `createSubscriptionServer({ schema, context?, onConnect?, onDisconnect?, keepAlive? })` (hoặc `new GraphQLWebSocketServer(...)`) và gọi `server.handleConnection(socket, request)` từ handler WebSocket của Bun. `withFilter(asyncIteratorFn, filterFn)` được export như helper kiểu GraphQL.

## Context & Guard

`@Context()` inject ngữ cảnh theo request được tạo từ `GraphQLModuleOptions.context`:

```typescript
import { Resolver, Query, Context } from '@galaxy-stack/orbit-graphql';
import { UseGuards } from '@galaxy-stack/orbit-core';

@Resolver()
export class SecureResolver {
  @Query(() => User)
  me(@Context() ctx: { request: Request; user?: User }): User | null {
    return ctx.user ?? null;
  }
}
```

`GraphQLHandler` thực thi GraphQL trực tiếp và không chạy `@UseGuards()` / interceptor của core — hãy kiểm soát quyền bên trong resolver hoặc qua factory `context` / hook `formatError`.

### Mã trạng thái HTTP

- **400** cho JSON hỏng, body không phải object, thiếu/rỗng `query`, lỗi cú pháp GraphQL và lỗi validation (field không tồn tại, sai kiểu tham số, luật bảo mật như giới hạn depth/complexity/alias) — body `{ errors: [...] }`.
- **200** kèm `{ errors: [...] }` cho lỗi thực thi resolver và lỗi do factory `context` ném ra.
- **500** chỉ cho lỗi server bất ngờ ngoài các trường hợp trên.
- **404** khi path không khớp `path` đã cấu hình; **405** cho request không phải POST (trừ `GET` khi bật `playground`).

## Enum

```typescript
import { registerEnumType, Field, ObjectType } from '@galaxy-stack/orbit-graphql';

export enum UserRole {
  ADMIN = 'ADMIN',
  USER = 'USER',
  GUEST = 'GUEST',
}

registerEnumType(UserRole, {
  name: 'UserRole',
  description: 'Enum vai trò người dùng',
});

@ObjectType()
export class Profile {
  @Field(() => UserRole)
  role: UserRole;
}
```

## Xuất khẩu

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
};
```
