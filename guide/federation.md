# GraphQL Federation

Build a distributed GraphQL architecture with Apollo Federation v2 support.

## Subgraph Setup

`@galaxy-stack/orbit-graphql-federation` provides `FederationSchemaBuilder` (extends `SchemaBuilder`) to build a subgraph schema with `_service { sdl }` and `_entities(representations)`. There is no `GraphQLFederationModule`; build the schema and wire it into `GraphQLHandler`/`app` yourself:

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
builder.registerEntity(User, userObjectType); // prebuilt GraphQLObjectType
builder.registerReferenceResolver('User', async (rep) => usersService.findById(rep.id));
const schema = builder.buildSubgraphSchema();
```

`FederationSchemaBuilder` exposes `buildSubgraphSchema(options?)`, `registerEntity(type, objectType)`, `registerReferenceResolver(typename, resolver)`, `getEntityDirectives(type)`, `getFieldDirectives(type, fieldName)`. `FederationSchemaOptions`: `{ resolvers?: any[], orphanedTypes?: any[] }`.

## Entity Definition

Federation decorators live in `@galaxy-stack/orbit-graphql-federation` (not `orbit-graphql`): `@Key(fields)`, `@External()`, `@Requires(fields)`, `@Provides(fields)`, `@Extends()`, `@Shareable()`, `@Inaccessible()`, `@Override(from)`, `@Tag(name)`, `@Directive(sdl)`. `ObjectType`/`Field` still come from `@galaxy-stack/orbit-graphql`:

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

`@Key('id')` (field string) or `@Key({ fields: 'id', resolvable: false })`; `@Key` records the field set so `getEntityDirectives` emits `@key(fields: "id")`.

## Reference Resolver

`@ResolveReference()` (alias `@ReferenceResolver()`) comes from `orbit-graphql-federation`, while `@Resolver` comes from `orbit-graphql`. The decorator records method metadata; register the reference function with `builder.registerReferenceResolver('User', ...)`:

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

## Extending External Types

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

## Gateway Configuration

The Apollo Federation gateway is out of Orbit's scope (use `@apollo/gateway` or a standalone router). An Orbit subgraph serves SDL via the `{ _service { sdl } }` query and resolves entities via `_entities(representations: [...])`.

## Exports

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
