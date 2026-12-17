# GraphQL

Orbit cung cấp triển khai GraphQL code-first với decorator.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-graphql graphql
```

## Thiết lập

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

`GraphQLModule.forRoot(options)` dựng schema và cung cấp `GRAPHQL_SCHEMA` cùng `'GraphQLHandler'`; các resolver trong `resolvers` được đăng ký làm provider DI. Module không tự gắn route HTTP — lấy handler và chuyển tiếp:

```typescript
const app = await OrbitFactory.create(AppModule);
const handler = await app.getContainer().resolve<GraphQLHandler>('GraphQLHandler');
app.use(async (request, next) => {
  if (new URL(request.url).pathname !== '/graphql') return next();
  return handler.handle(request);
});
await app.listen();
```

## Kiểu đối tượng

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

Khi bỏ `typeFn`, kiểu `design:type` được dùng: `String` → `String`, `Number` → `Float`, `Boolean` → `Boolean`, `Date` → `DateTime` (ISO-8601), enum đã đăng ký → GraphQL enum.

## Resolver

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

`@Query(() => Type, options?)` / `@Mutation(() => Type, options?)` nhận hàm trả về kiểu; field gốc và tham số **mặc định non-null** — truyền `{ nullable: true }` để cho phép bỏ trống. `@Args(name, { type?, nullable?, defaultValue? })` — bỏ `type` sẽ suy ra từ `design:paramtypes` (kể cả `@InputType()`); dùng lớp `@ArgsType()` với `@Args()` không tên để mở rộng các field thành tham số cấp cao nhất. `GraphQLHandler` trả **400** cho JSON hỏng, thiếu query, lỗi cú pháp và lỗi validation, còn **200** kèm `errors` cho lỗi thực thi resolver.

## Kiểu đầu vào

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

## Field Resolver

`@ResolveField()` gắn resolver cho trường đã khai báo trên `@ObjectType()` đích (tham chiếu qua `@Resolver(() => User)`):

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

Ngăn chặn truy vấn N+1:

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

## Subscription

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

`@Subscription(typeFn?, options?)` hoặc `@Subscription('name', options?)`; `filter(payload, variables, context, info)` lọc iterator, `resolve(payload, args, context, info)` biến đổi payload.

## Guard và Interceptor

`GraphQLHandler` thực thi GraphQL trực tiếp, không chạy `@UseGuards()` / interceptor của core trên resolver — hãy kiểm soát quyền trong resolver hoặc qua factory `context`. `@UseGuards`/`@CurrentUser` (nếu dùng) import từ core/common/auth, không phải `orbit-graphql`:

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

## Schema Directive

Các directive SDL như `@deprecated` biểu diễn qua tùy chọn `deprecationReason`/`description` của `@Field` (không có decorator `Directive` trong `orbit-graphql`; `Directive` federation nằm trong `orbit-graphql-federation`):

```typescript
import { Field, ObjectType } from '@galaxy-stack/orbit-graphql';

@ObjectType()
export class User {
  @Field({ deprecationReason: 'Sử dụng fullName thay thế' })
  name: string;

  @Field()
  fullName: string;
}
```

## Enum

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
