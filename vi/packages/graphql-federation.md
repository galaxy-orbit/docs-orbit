# @galaxy-stack/orbit-graphql-federation

Hỗ trợ Apollo Federation v2 cho GraphQL phân tán.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-graphql @galaxy-stack/orbit-graphql-federation graphql
```

## Tính năng

- Directive Federation v2 (`@key`, `@external`, `@requires`, `@provides`, `@extends`, `@shareable`, `@inaccessible`, `@override`, `@tag`, `@Directive` tùy chỉnh)
- Tạo schema subgraph (`_service { sdl }`, `_entities`)
- Giải quyết thực thể với reference resolver
- Helper directive SDL

## Thiết lập Subgraph

Subgraph được tạo bằng `FederationSchemaBuilder` (kế thừa `SchemaBuilder` của orbit-graphql):

```typescript
import { FederationSchemaBuilder } from '@galaxy-stack/orbit-graphql-federation';

const builder = new FederationSchemaBuilder();
builder.registerEntity(Product, productObjectType);
builder.registerReferenceResolver('Product', async (rep) => {
  return products.find((p) => p.upc === rep.upc) ?? null;
});

const schema = builder.buildSubgraphSchema();
// schema cung cấp _service { sdl } và _entities(representations: [_Any!]!)
```

`_entities` nhận representation dạng chuỗi JSON **hoặc** object inline (scalar `_Any` tùy chỉnh parse cả hai, kể cả literal GraphQL), nên `_entities(representations: ["{\"__typename\":\"Product\",\"upc\":\"1\"}"])` và `_entities(representations: [{ __typename: "Product", upc: "1" }])` đều chạy. `__typename` không tồn tại resolve thành `null` thay vì làm lỗi cả batch.

## Định nghĩa thực thể

Directive được import từ `@galaxy-stack/orbit-graphql-federation`:

```typescript
import { ObjectType, Field } from '@galaxy-stack/orbit-graphql';
import { Key, External, Shareable } from '@galaxy-stack/orbit-graphql-federation';

@ObjectType()
@Key('id')
export class User {
  @Field()
  id: number;

  @Field()
  name: string;

  @Field({ nullable: true })
  @External()
  email?: string;
}
```

## Resolver tham chiếu

```typescript
import { Resolver } from '@galaxy-stack/orbit-graphql';
import { ResolveReference } from '@galaxy-stack/orbit-graphql-federation';

@Resolver(() => User)
export class UsersResolver {
  constructor(private usersService: UsersService) {}

  @ResolveReference()
  resolveReference(ref: { id: number }) {
    return this.usersService.findById(ref.id);
  }
}
```

`@ReferenceResolver()` là alias của `@ResolveReference()`.

## Mở rộng kiểu bên ngoài

```typescript
import { ObjectType, Field } from '@galaxy-stack/orbit-graphql';
import { Key, Extends, External, Requires } from '@galaxy-stack/orbit-graphql-federation';

@ObjectType()
@Extends()
@Key('id')
export class User {
  @Field()
  @External()
  id: number;

  @Field(() => [Post])
  @Requires('id')
  posts: Post[];
}
```

## Directive

Cấp class: `@Key(fields)` (hoặc `@Key({ fields, resolvable })`), `@Extends()`, `@Shareable()`, `@Inaccessible()`, `@Tag(name)`, `@Directive(sdl)`.

Cấp thuộc tính: `@External()`, `@Requires(fields)`, `@Provides(fields)`, `@Shareable()`, `@Inaccessible()`, `@Override(from)`, `@Tag(name)`, `@Directive(sdl)`.

Cấp phương thức: `@ResolveReference()` (alias `@ReferenceResolver()`) và `@Directive(sdl)`.

| Directive | Mô tả |
|-----------|------|
| `@Key(fields)` | Định nghĩa khóa chính thực thể |
| `@Extends()` | Mở rộng kiểu bên ngoài |
| `@External()` | Đánh dấu trường thuộc subgraph khác |
| `@Requires(fields)` | Chỉ định phụ thuộc trường |
| `@Provides(fields)` | Khai báo trường được cung cấp |
| `@Shareable()` | Đánh dấu kiểu/trường có thể resolve ở nhiều subgraph |
| `@Inaccessible()` | Ẩn kiểu/trường khỏi API supergraph |
| `@Override(from)` | Ghi đè trường từ subgraph khác |
| `@Tag(name)` | Thêm tag federation |

Phương thức `FederationSchemaBuilder`: `registerEntity(type, objectType)`, `registerReferenceResolver(typename, resolver)`, `buildSubgraphSchema(options?)`, `generateFederatedSDL(schema)`, `getEntityDirectives(type)`, `getFieldDirectives(type, fieldName)`.

## Xuất khẩu

```typescript
export {
  FederationSchemaBuilder,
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
};
```
