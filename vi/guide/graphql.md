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

Guard và interceptor chạy cho **mọi field resolver** — query, mutation, `@ResolveField` và subscription — với cùng decorator và provider toàn cục như route HTTP. `@UseGuards` / `@UseInterceptors` import từ `@galaxy-stack/orbit-core` (hoặc `@galaxy-stack/orbit-common`), còn `@galaxy-stack/orbit-auth` / `@galaxy-stack/orbit-throttler` dùng nguyên trên resolver.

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

Thứ tự thực thi cho một field:

1. Provider `APP_GUARD` / `APP_INTERCEPTOR` (theo thứ tự thu thập; hỗ trợ nhiều provider)
2. `app.useGlobalGuards()` / `app.useGlobalInterceptors()`
3. Tùy chọn cấp module `GraphQLModule.forRoot({ guards, interceptors })` (instance, class hoặc token container)
4. Decorator trên lớp resolver
5. Decorator trên phương thức resolver

Guard từ chối field bằng `Forbidden resource` (`FORBIDDEN`) hoặc ném `HttpException`; interceptor bọc lời gọi resolver (`next.handle()`) và có thể biến đổi kết quả. Mỗi guard/interceptor nhận `ExecutionContext` kiểu GraphQL: `getType()` là `'graphql'`, `getClass()` / `getHandler()` là lớp/phương thức resolver, `getRequest()` là `Request` HTTP, `getResponse()` là `OrbitResponse` theo request (header ghi vào đó được gộp vào response), `switchToRpc()` trả context GraphQL và `switchToWs()` trả tên field subscription.

```typescript
import { Throttle, SkipThrottle } from '@galaxy-stack/orbit-throttler';

@Resolver()
export class ProductResolver {
  @Query(() => [Product])
  @Throttle(20, 60) // 20 request / 60s cho field này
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

Header rate-limit (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After`) được ghi lên response HTTP của GraphQL, và field bị chặn mang `extensions: { code: 'TOO_MANY_REQUESTS', statusCode: 429, retryAfter, throttler }`. Mỗi field được giới hạn độc lập (key gồm tên lớp và tên field resolver). Nhiều tier có tên (`throttlers: [...]`, `@Throttle({ short: { ... } })`, `@SkipThrottle({ short: true })`, limit dạng hàm, `keyGenerator`) cũng hoạt động trên field GraphQL — xem [Giới hạn tốc độ](/vi/guide/rate-limiting#nhieu-muc-gioi-han).

### Lỗi, header và mã trạng thái

Lỗi GraphQL vẫn trả **HTTP 200** với mảng `errors`. Lỗi từ guard/interceptor được chuẩn hóa vào `extensions`: `UnauthorizedException` → 401 `UNAUTHENTICATED`, `ForbiddenException` → 403 `FORBIDDEN`, `NotFoundException` → 404 `NOT_FOUND`, `ThrottlerException` → 429 `TOO_MANY_REQUESTS` (kèm `retryAfter` và `throttler`), các status khác thành `HTTP_418` / `PAYMENT_REQUIRED`… Lỗi `Error` thường do resolver ném không có `extensions`; lỗi đã có `extensions` (vd. `GraphQLError` với `code` tùy biến) được giữ nguyên. Về lan truyền lỗi: field `@Query` gốc mặc định non-null nên field gốc bị từ chối cho `data: null`; `@Field({ nullable: true })` hoặc root nullable cho dữ liệu một phần với field lỗi là `null`.

Ghi của `@Res()` và `getResponse()` từ guard/interceptor được buffer rồi gộp vào response cuối (sau đó áp secure headers). `res.status()` / `res.json()` không thay thế envelope GraphQL.

### Tham số

Decorator tham số của Orbit/common hoạt động cạnh các decorator GraphQL (`@Args`, `@Context`, `@Parent`, `@Info`):

| Decorator | Giá trị trên resolver |
|---|---|
| `@Req()` | `Request` HTTP |
| `@Res()` | `OrbitResponse` theo request |
| `@Headers()` / `@Headers('X-Foo')` | map header chữ thường / một header (không phân biệt hoa thường) |
| `@Ip()` | IP đầu tiên trong `X-Forwarded-For`, nếu không có là `'unknown'` |
| `@HostParam()` / `@HostParam('host')` | hostname của URL |
| `@HostParam('hostname')` | header `Host` nếu có, nếu không là hostname URL |
| `@HostParam('sub')` | nhãn đầu tiên của hostname URL |
| `@Session()` | object session theo request (mới mỗi request; guard có thể seed) |
| `@CurrentUser()` / `@CurrentUser('sub')` | payload JWT đã xác thực / một claim (package auth) |
| `createParamDecorator(fn)` | `fn(data, executionContext)` với execution context GraphQL |

`@Body()`, `@Query()`, `@Param()` và decorator file không có tương đương GraphQL — hãy dùng `@Args()`.

### Subscription và thực thi thô

Guard và interceptor cũng chạy khi subscription bắt đầu. `GraphQLWebSocketServer` / `createSubscriptionServer` nhận `onConnect`; hãy trả context có `request` để guard auth/throttler đọc được header:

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

Gọi thô `graphql({ schema, source, contextValue })` / `subscribe()` cũng chạy lớp enhancer: truyền `contextValue: { request }` (hoặc `{ request, user }`) để `APP_GUARD`, `guards` cấp module và `@UseGuards()` trên resolver được áp dụng. Không có request, guard auth từ chối với `No token provided`.

### Resolver theo request

Resolver inject `REQUEST` hoặc phụ thuộc provider `Scope.REQUEST` khiến handler thành request-scoped; `GraphQLHandler` khi đó tự resolve handler mới cho mỗi request. Gắn handler vào route controller để router mở request scope:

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

Khi gọi handler từ middleware tùy biến, bọc trong `container.runWithRequestScope(async () => { container.setRequestValue(REQUEST, request); return handler.handle(request); })` để token `REQUEST` được gắn. Resolver request-scoped và `app.useGlobalGuards()` / `useGlobalInterceptors()` cho GraphQL cần `@galaxy-stack/orbit-core >= 0.3.1`; trên core cũ handler dùng instance resolve lúc khởi động (provider `APP_GUARD`, tùy chọn module, decorator lớp/phương thức, auth và throttler vẫn hoạt động).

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
