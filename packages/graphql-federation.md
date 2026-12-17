# @galaxy-stack/orbit-graphql-federation

Apollo Federation v2 support for distributed GraphQL.

## Installation

```bash
bun add @galaxy-stack/orbit-graphql @galaxy-stack/orbit-graphql-federation graphql
```

## Features

- Federation v2 directives (`@key`, `@external`, `@requires`, `@provides`, `@extends`, `@shareable`, `@inaccessible`, `@override`, `@tag`, custom `@Directive`)
- Subgraph schema generation (`_service { sdl }`, `_entities`)
- Entity resolution with reference resolvers
- SDL directive helpers

## Subgraph Setup

Subgraphs are built with `FederationSchemaBuilder` (which extends the orbit-graphql `SchemaBuilder`):

```typescript
import { FederationSchemaBuilder } from '@galaxy-stack/orbit-graphql-federation';

const builder = new FederationSchemaBuilder();
builder.registerEntity(Product, productObjectType);
builder.registerReferenceResolver('Product', async (rep) => {
  return products.find((p) => p.upc === rep.upc) ?? null;
});

const schema = builder.buildSubgraphSchema();
// schema exposes _service { sdl } and _entities(representations: [_Any!]!)
```

`_entities` accepts representations as JSON strings **or** inline objects (the custom `_Any` scalar parses both, including GraphQL literals), so `_entities(representations: ["{\"__typename\":\"Product\",\"upc\":\"1\"}"])` and `_entities(representations: [{ __typename: "Product", upc: "1" }])` both work. Unknown `__typename` entries resolve to `null` rather than failing the batch.

## Defining Entities

Directives come from `@galaxy-stack/orbit-graphql-federation`:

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

## Reference Resolvers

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

`@ReferenceResolver()` is an alias of `@ResolveReference()`.

## Extending External Types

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

## Directives

Class-level: `@Key(fields)` (or `@Key({ fields, resolvable })`), `@Extends()`, `@Shareable()`, `@Inaccessible()`, `@Tag(name)`, `@Directive(sdl)`.

Property-level: `@External()`, `@Requires(fields)`, `@Provides(fields)`, `@Shareable()`, `@Inaccessible()`, `@Override(from)`, `@Tag(name)`, `@Directive(sdl)`.

Method-level: `@ResolveReference()` (alias `@ReferenceResolver()`) and `@Directive(sdl)`.

| Directive | Description |
|-----------|-------------|
| `@Key(fields)` | Defines the entity primary key |
| `@Extends()` | Extends an external type |
| `@External()` | Marks a field as owned by another subgraph |
| `@Requires(fields)` | Declares field dependencies |
| `@Provides(fields)` | Declares fields provided by this subgraph |
| `@Shareable()` | Marks a type/field as resolvable by multiple subgraphs |
| `@Inaccessible()` | Hides a type/field from the supergraph API |
| `@Override(from)` | Overrides a field from another subgraph |
| `@Tag(name)` | Adds a federation tag |

`FederationSchemaBuilder` methods: `registerEntity(type, objectType)`, `registerReferenceResolver(typename, resolver)`, `buildSubgraphSchema(options?)`, `generateFederatedSDL(schema)`, `getEntityDirectives(type)`, `getFieldDirectives(type, fieldName)`.

## Exports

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
