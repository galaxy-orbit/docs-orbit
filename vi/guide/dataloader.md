# DataLoader

DataLoader giải quyết vấn đề truy vấn N+1 trong GraphQL bằng cách nhóm và lưu trữ các yêu cầu cơ sở dữ liệu.

## Thiết lập

`GraphQLModule.forRoot({ loaders })` tạo một `DataLoaderContext` mới cho mỗi request; mỗi loader là một factory trả về `DataLoader`. Không có `DataLoaderModule`:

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

## Sử dụng trong Resolver

`@Loader('users')` lấy loader từ `context.loaders` (do `GraphQLHandler` tạo từ tùy chọn `loaders`) và truyền vào tham số:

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

`@Loader(name)` cũng dùng được khi loader được đăng ký trong `DataLoaderContext` thủ công (`ctx.registerLoader(name, factory)`).

## Tạo DataLoader trực tiếp

`createDataLoader(batchFn, options?)` (alias của `new DataLoader({ batchFn, ...options })`):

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

## API DataLoader

- `load(key)` — trả về `Promise<V>`
- `loadMany(keys)` — trả về `Promise<(V | Error)[]>`
- `clear(key)`, `clearAll()`, `prime(key, value)`
- Tùy chọn: `cache` (mặc định `true`), `cacheKeyFn`, `maxBatchSize`, `batchScheduleFn`

`DataLoaderFactory` chỉ là kiểu `() => DataLoader<K, V>`, không phải object `{ batch }` như một số tài liệu cũ.

## DataLoaderContext

`createDataLoaderContext()` tạo `DataLoaderContext` với `registerLoader(name, factory)`, `getLoader<K, V>(name)`, `clearAll()` — hữu ích khi dựng schema/handler thủ công trong test.
