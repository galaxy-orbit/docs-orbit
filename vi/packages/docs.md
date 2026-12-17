# @galaxy-stack/orbit-docs

Sân chơi API tương tác và trình tạo SDK TypeScript.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-docs
```

## Tính năng

- Sân chơi API tương tác
- Tạo SDK TypeScript
- Metadata endpoint theo phong cách OpenAPI
- Ví dụ yêu cầu/phản hồi
- Kiểm tra header xác thực

## Sân chơi API

Tạo trang HTML sân chơi độc lập, không phụ thuộc từ metadata endpoint, hoặc phục vụ nó từ fetch handler:

```typescript
import { createPlayground, type EndpointDoc } from '@galaxy-stack/orbit-docs';

const playground = createPlayground({
  title: 'API của tôi',
  description: 'Tài liệu API',
  version: '1.0.0',
  baseUrl: 'https://api.example.com',
  theme: 'dark', // 'light' | 'dark' | 'auto'
});

playground.addTag('users', 'Thao tác người dùng');
playground.addEndpoint({
  method: 'GET',
  path: '/users',
  summary: 'Danh sách người dùng',
  tags: ['users'],
  parameters: [
    { name: 'limit', in: 'query', schema: { type: 'integer' }, example: 20 },
  ],
  responses: {
    '200': {
      description: 'Danh sách người dùng',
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

// Phục vụ sân chơi (và form Try-It) từ mọi runtime kiểu fetch:
const handler = playground.createHandler();
app.use(handler);
```

`PlaygroundConfig`: `title`, `description`, `version`, `baseUrl`, `theme`, `logo`, `favicon`, `customCss`, `defaultHeaders`, `persistAuth`.

Phương thức `ApiPlayground`: `addEndpoint(endpoint)`, `addEndpoints(endpoints)`, `addTag(name, description)`, `generateHtml()`, `createHandler()`.

Cấu trúc endpoint: `EndpointDoc` (`method`, `path`, `summary`, `description`, `tags`, `parameters`, `requestBody`, `responses`, `security`, `deprecated`), cùng các kiểu `ParameterDoc`, `RequestBodyDoc`, `ResponseDoc`, `SchemaDoc`, `SecurityRequirement`.

## Tạo SDK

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
  // Ghi từng file vào dự án SDK đã tạo.
  console.log(filePath, contents.length);
}
```

`generate()` trả về `GeneratedSdk` với map `files` gồm `src/client.ts`, `src/types.ts`, `src/index.ts`, `package.json`, `tsconfig.json`, và `README.md`.

`TypeScriptSdkGenerator` / `createSdkGenerator(options)`:

- `addEndpoint(endpoint)`, `addEndpoints(endpoints)`
- `generate(): GeneratedSdk`
- `SdkGeneratorOptions`: `name` (bắt buộc), `version`, `baseUrl`, `description`, `author`

## Sử dụng SDK đã tạo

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

Tên phương thức được sinh từ đường dẫn và HTTP method (ví dụ `GET /users` → `getUsers`, `POST /users` → `createUsers`, `GET /users/:id` → `getUsersById`).

## Xuất khẩu

```typescript
export {
  ApiPlayground,
  createPlayground,
  TypeScriptSdkGenerator,
  createSdkGenerator,
};
```
