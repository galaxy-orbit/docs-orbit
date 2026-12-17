# GraphQL Resolvers

Resolvers handle GraphQL queries, mutations, and subscriptions in Orbit.

## Basic Resolver

`@Resolver(() => User)` takes a type function; `@Query(() => Type)` / `@Mutation(() => Type)` also require a type function and do not accept a string field name:

```typescript
import { Resolver, Query, Mutation, Args, Int } from '@galaxy-stack/orbit-graphql';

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

`@Resolver()` does not require the class to be `@Injectable()` — `GraphQLModule.forRoot({ resolvers: [UsersResolver] })` registers resolvers as providers so constructor DI works.

## Field Resolvers

`@ResolveField()` attaches to a field declared on the `@ObjectType()`; the method name or the passed name must match the field:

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

## Input Validation

`@Args(name, options?)` only takes type/default options — there is no pipe argument. Validate inside the resolver or normalize data with Zod in the service:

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

## Context & Info

`@Context()` receives the per-request context (`{ request, loaders, ...userContext }`); `@Info()` receives `GraphQLResolveInfo`; `@Root()`/`@Parent()` receive the parent value:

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

`@Context('user')` (passing a property name) returns exactly that one field of the context.
