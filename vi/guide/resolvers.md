# Trình xử lý GraphQL

Trình xử lý thực hiện các truy vấn, mutation và subscription GraphQL trong Orbit.

## Trình xử lý cơ bản

`@Resolver(() => User)` nhận hàm trả về kiểu; `@Query(() => Type)` / `@Mutation(() => Type)` cũng cần hàm kiểu, không nhận tên field dạng chuỗi:

```typescript
import { Resolver, Query, Mutation, Args } from '@galaxy-stack/orbit-graphql';

@Resolver(() => User)
export class UsersResolver {
  constructor(private readonly usersService: UsersService) {}

  @Query(() => [User])
  async getUsers() {
    return this.usersService.findAll();
  }

  @Query(() => User, { nullable: true })
  async getUser(@Args('id', { type: () => Int }) id: number) {
    return this.usersService.findById(id);
  }

  @Mutation(() => User)
  async createUser(@Args('input') input: CreateUserInput) {
    return this.usersService.create(input);
  }
}
```

`@Resolver()` không bắt buộc lớp `@Injectable()` — `GraphQLModule.forRoot({ resolvers: [UsersResolver] })` đăng ký resolver làm provider nên constructor DI hoạt động.

## Trình xử lý trường

`@ResolveField()` gắn với trường đã khai báo trên `@ObjectType()`; method name hoặc tên truyền vào phải trùng tên field:

```typescript
@Resolver(() => User)
export class UsersResolver {
  @ResolveField(() => [Post])
  async posts(@Parent() user: User) {
    return this.postsService.findByUserId(user.id);
  }

  @ResolveField(() => String)
  getFullName(@Parent() user: User) {
    return `${user.firstName} ${user.lastName}`;
  }
}
```

## Xác thực đầu vào

`@Args(name, options?)` chỉ nhận tùy chọn kiểu/giá trị mặc định — không nhận pipe như tham số thứ hai. Hãy xác thực trong resolver hoặc chuẩn bị dữ liệu bằng Zod trong service:

```typescript
import { InputType, Field } from '@galaxy-stack/orbit-graphql';
import { z } from 'zod';

@InputType()
export class CreateUserInput {
  @Field()
  name: string;

  @Field()
  email: string;
}

const schema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
});

@Mutation(() => User)
async createUser(@Args('input') input: CreateUserInput) {
  const data = schema.parse(input);
  return this.usersService.create(data);
}
```

## Ngữ cảnh & Thông tin

`@Context()` nhận context per-request (`{ request, loaders, ...userContext }`); `@Info()` nhận `GraphQLResolveInfo`; `@Root()`/`@Parent()` nhận giá trị cha:

```typescript
@Resolver()
export class UsersResolver {
  @Query(() => User, { nullable: true })
  async getCurrentUser(@Context() ctx: { request: Request; user?: User }) {
    return ctx.user;
  }

  @Query(() => [Post])
  async getPosts(@Info() info: GraphQLResolveInfo) {
    const fields = getRequestedFields(info);
    return this.postsService.findAll({ select: fields });
  }
}
```

`@Context('user')` (truyền tên thuộc tính) trả về đúng một trường của context.
