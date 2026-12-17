# GraphQL Federation

Xây dựng kiến trúc GraphQL phân tán với hỗ trợ Apollo Federation v2.

## Thiết lập Subgraph

`@galaxy-stack/orbit-graphql-federation` cung cấp `FederationSchemaBuilder` (kế thừa `SchemaBuilder`) để dựng schema subgraph có `_service { sdl }` và `_entities(representations)`. Không có `GraphQLFederationModule`; hãy dựng schema và gắn vào `GraphQLHandler`/`app` của bạn:

```typescript
import {
  FederationSchemaBuilder,
  Key,
  External,
  ResolveReference,
} from '@galaxy-stack/orbit-graphql-federation';
import { Resolver } from '@galaxy-stack/orbit-graphql';

const builder = new FederationSchemaBuilder();
builder.addResolver(new UsersResolver());
builder.registerEntity(User, userObjectType); // GraphQLObjectType đã dựng
builder.registerReferenceResolver('User', async (rep) => usersService.findById(rep.id));
const schema = builder.buildSubgraphSchema();
```

`FederationSchemaBuilder` có `buildSubgraphSchema(options?)`, `registerEntity(type, objectType)`, `registerReferenceResolver(typename, resolver)`, `getEntityDirectives(type)`, `getFieldDirectives(type, fieldName)`. `FederationSchemaOptions`: `{ resolvers?: any[], orphanedTypes?: any[] }`.

## Định nghĩa thực thể

Các decorator federation nằm trong `@galaxy-stack/orbit-graphql-federation` (không phải `orbit-graphql`): `@Key(fields)`, `@External()`, `@Requires(fields)`, `@Provides(fields)`, `@Extends()`, `@Shareable()`, `@Inaccessible()`, `@Override(from)`, `@Tag(name)`, `@Directive(sdl)`. `ObjectType`/`Field` vẫn đến từ `@galaxy-stack/orbit-graphql`:

```typescript
import { ObjectType, Field } from '@galaxy-stack/orbit-graphql';
import { Key, Directive } from '@galaxy-stack/orbit-graphql-federation';

@ObjectType()
@Key({ fields: 'id' })
@Directive('@entity')
export class User {
  @Field()
  id: number;

  @Field()
  name: string;

  @Field()
  email: string;
}
```

`@Key('id')` (chuỗi field) hoặc `@Key({ fields: 'id', resolvable: false })`; `@Key` ghi field set để `getEntityDirectives` in ra `@key(fields: "id")`.

## Resolver tham chiếu

`@ResolveReference()` (alias `@ReferenceResolver()`) đến từ `orbit-graphql-federation`, còn `@Resolver` đến từ `orbit-graphql`. Decorator ghi metadata method; hãy đăng ký hàm reference bằng `builder.registerReferenceResolver('User', ...)`:

```typescript
import { Resolver } from '@galaxy-stack/orbit-graphql';
import { ResolveReference } from '@galaxy-stack/orbit-graphql-federation';

@Resolver(() => User)
export class UsersResolver {
  constructor(private readonly usersService: UsersService) {}

  @ResolveReference()
  async resolveReference(reference: { id: number }) {
    return this.usersService.findById(reference.id);
  }
}
```

## Mở rộng kiểu bên ngoài

```typescript
import { ObjectType, Field } from '@galaxy-stack/orbit-graphql';
import { Extends, Key, External, Shareable } from '@galaxy-stack/orbit-graphql-federation';

@ObjectType()
@Extends()
@Key('id')
export class User {
  @Field()
  @External()
  id: number;

  @Field(() => [Post])
  @Shareable()
  posts: Post[];
}
```

## Cấu hình Gateway

Gateway Apollo Federation nằm ngoài phạm vi Orbit (thường dùng `@apollo/gateway` hoặc router độc lập). Subgraph của Orbit phục vụ SDL qua query `{ _service { sdl } }` và resolve entity qua `_entities(representations: [...])`.

## Xuất khẩu

```typescript
export {
  FederationSchemaBuilder,
  FederationSchemaOptions,
  Key,
  External,
  Requires,
  Provides,
  Extends,
  Shareable,
  Inaccessible,
  Override,
  Tag,
  Directive,
  ResolveReference,
  ReferenceResolver,
  KEY_METADATA,
  EXTERNAL_METADATA,
  REQUIRES_METADATA,
  PROVIDES_METADATA,
  EXTENDS_METADATA,
  SHAREABLE_METADATA,
  RESOLVE_REFERENCE_METADATA,
};
```
