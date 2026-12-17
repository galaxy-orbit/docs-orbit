# @galaxy-stack/orbit-docs

Interactive API playground and TypeScript SDK generator.

## Installation

```bash
bun add @galaxy-stack/orbit-docs
```

## Features

- Interactive API playground
- TypeScript SDK generation
- OpenAPI-style endpoint metadata
- Request/response examples
- Authentication header testing

## API Playground

Build a standalone, dependency-free HTML playground from endpoint metadata, or serve it from a fetch handler:

```typescript
import { createPlayground, type EndpointDoc } from '@galaxy-stack/orbit-docs';

const playground = createPlayground({
  title: 'My API',
  description: 'API documentation',
  version: '1.0.0',
  baseUrl: 'https://api.example.com',
  theme: 'dark', // 'light' | 'dark' | 'auto'
});

playground.addTag('users', 'User operations');
playground.addEndpoint({
  method: 'GET',
  path: '/users',
  summary: 'List users',
  tags: ['users'],
  parameters: [
    { name: 'limit', in: 'query', schema: { type: 'integer' }, example: 20 },
  ],
  responses: {
    '200': {
      description: 'A list of users',
      content: {
        'application/json': {
          schema: {
            type: 'array',
            items: {
              type: 'object',
              properties: { id: { type: 'string' }, name: { type: 'string' } },
            },
          },
        },
      },
    },
  },
});

const html = playground.generateHtml();

// Serve the playground (and its Try-It form) from any fetch-style runtime:
const handler = playground.createHandler();
app.use(handler);
```

`PlaygroundConfig`: `title`, `description`, `version`, `baseUrl`, `theme`, `logo`, `favicon`, `customCss`, `defaultHeaders`, `persistAuth`.

`ApiPlayground` methods: `addEndpoint(endpoint)`, `addEndpoints(endpoints)`, `addTag(name, description)`, `generateHtml()`, `createHandler()`.

Endpoint shape: `EndpointDoc` (`method`, `path`, `summary`, `description`, `tags`, `parameters`, `requestBody`, `responses`, `security`, `deprecated`), with helper types `ParameterDoc`, `RequestBodyDoc`, `ResponseDoc`, `SchemaDoc`, `SecurityRequirement`.

## SDK Generation

```typescript
import { createSdkGenerator } from '@galaxy-stack/orbit-docs';

const generator = createSdkGenerator({
  name: 'orbit-client',
  version: '1.0.0',
  baseUrl: 'https://api.example.com',
});

generator.addEndpoints(endpoints); // EndpointDoc[]
const sdk = generator.generate();

for (const [filePath, contents] of sdk.files) {
  // Write each file into the generated SDK project.
  console.log(filePath, contents.length);
}
```

`generate()` returns a `GeneratedSdk` whose `files` map contains `src/client.ts`, `src/types.ts`, `src/index.ts`, `package.json`, `tsconfig.json`, and `README.md`.

`TypeScriptSdkGenerator` / `createSdkGenerator(options)`:

- `addEndpoint(endpoint)`, `addEndpoints(endpoints)`
- `generate(): GeneratedSdk`
- `SdkGeneratorOptions`: `name` (required), `version`, `baseUrl`, `description`, `author`

## Generated SDK Usage

```typescript
import { OrbitClient, ApiError } from './sdk';

const client = new OrbitClient({
  baseUrl: 'https://api.example.com',
  headers: {
    Authorization: 'Bearer token',
  },
});

const users = await client.getUsers({ limit: 20 });
const user = await client.createUsers({ name: 'John', email: 'john@example.com' });
```

Generated methods are derived from endpoint paths and HTTP methods (e.g. `GET /users` → `getUsers`, `POST /users` → `createUsers`, `GET /users/:id` → `getUsersById`).

## Exports

```typescript
export {
  ApiPlayground,
  createPlayground,
  TypeScriptSdkGenerator,
  createSdkGenerator,
};
```
