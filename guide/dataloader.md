# DataLoader

DataLoader solves the N+1 query problem in GraphQL by batching and caching database requests.

## Setup

`GraphQLModule.forRoot({ loaders })` creates a fresh `DataLoaderContext` per request; each loader is a factory returning a `DataLoader`. There is no `DataLoaderModule`:

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { GraphQLModule, createDataLoader } from '@galaxy-stack/orbit-graphql';

@Module({
  imports: [
    GraphQLModule.forRoot({
      resolvers: [PostsResolver],
      loaders: {
        users: () =>
          createDataLoader<number, User>(async (ids) => {
            const users = await usersService.findByIds(ids);
            return ids.map((id) => users.find((u) => u.id === id) ?? new Error('not found'));
          }),
      },
    }),
  ],
})
export class AppModule {}
```

## Using DataLoader in Resolvers

`@Loader('users')` pulls the loader from `context.loaders` (created by `GraphQLHandler` from the `loaders` option) and injects it as a parameter:

```typescript
import { Resolver, ResolveField, Parent, Loader, DataLoader } from '@galaxy-stack/orbit-graphql';

@Resolver(() => Post)
export class PostsResolver {
  @ResolveField(() => User)
  async author(
    @Parent() post: Post,
    @Loader('users') usersLoader: DataLoader<number, User>,
  ) {
    return usersLoader.load(post.authorId);
  }
}
```

`@Loader(name)` also works when the loader is registered manually in a `DataLoaderContext` (`ctx.registerLoader(name, factory)`).

## Creating a DataLoader directly

`createDataLoader(batchFn, options?)` (alias of `new DataLoader({ batchFn, ...options })`):

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { createDataLoader, DataLoader } from '@galaxy-stack/orbit-graphql';

@Injectable()
export class UsersLoader {
  constructor(private readonly usersService: UsersService) {}

  create(): DataLoader<number, User> {
    return createDataLoader<number, User>(
      async (ids) => {
        const users = await this.usersService.findByIds(ids);
        return ids.map((id) => users.find((u) => u.id === id) ?? new Error('not found'));
      },
      { cache: true, maxBatchSize: 100, cacheKeyFn: (key) => String(key) },
    );
  }
}
```

## DataLoader API

- `load(key)` — returns `Promise<V>`
- `loadMany(keys)` — returns `Promise<(V | Error)[]>`
- `clear(key)`, `clearAll()`, `prime(key, value)`
- Options: `cache` (default `true`), `cacheKeyFn`, `maxBatchSize`, `batchScheduleFn`

`DataLoaderFactory` is just the type `() => DataLoader<K, V>`, not an object `{ batch }` as older documentation claimed.

## DataLoaderContext

`createDataLoaderContext()` creates a `DataLoaderContext` with `registerLoader(name, factory)`, `getLoader<K, V>(name)`, `clearAll()` — handy when building a schema/handler manually in tests.
