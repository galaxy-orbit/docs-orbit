# Kiểm thử E2E

Kiểm thử đầu cuối với `@galaxy-stack/orbit-testing`.

## Thiết lập

`createE2EModule(AppModule, options?)` tạo `E2ETestingModule` khởi động ứng dụng Orbit thật trên một cổng (`start()`, `stop()`). Không có `E2ETestingModule.create()` hay `getHttpAgent()`: dùng `request(app)`/`SupertestAgent` hoặc các phương thức `get/post/...` trên module:

```typescript
import {
  createE2EModule,
  e2eTest,
  request,
  type E2ETestingModule,
  type SupertestAgent,
} from '@galaxy-stack/orbit-testing';
import { AppModule } from '../src/app.module';

describe('API Người dùng (e2e)', () => {
  const app = createE2EModule(AppModule, { port: 3333 });
  let agent: SupertestAgent;

  beforeAll(async () => {
    await app.start();
    agent = request(app);
  });

  afterAll(async () => {
    await app.stop();
  });

  it('GET /users', async () => {
    const res = await app.get('/users');
    res.expect(200);
    const body = await res.json();
    expect(Array.isArray(body)).toBe(true);
  });
});
```

`e2eTest(AppModule, { port?, timeout? })` trả về `{ app, beforeAll, afterAll }` để dùng trực tiếp trong hook của test runner.

## Kiểm thử HTTP

`E2ETestingModule` có `get`, `post`, `put`, `patch`, `delete`, `request(method, path, options?)` trả về `E2EResponse` với `status`, `ok`, `headers`, `json()`, `text()`, `expect(status)`, `expectJson(expected)`, `expectHeader(name, value)`.

`request(app)` trả về `SupertestAgent` với `.get/.post/...`, `.set(name, value)`, `.send(body)`, `.expect(status, body?)`:

```typescript
describe('POST /users', () => {
  it('nên tạo một người dùng', async () => {
    const response = await agent
      .post('/users')
      .send({ name: 'John', email: 'john@example.com' })
      .expect(201);

    expect(response.body.name).toBe('John');
    expect(response.body.id).toBeDefined();
  });

  it('nên xác thực đầu vào', async () => {
    await agent
      .post('/users')
      .send({ name: '' })
      .expect(400);
  });
});
```

## Xác thực

```typescript
describe('Route được bảo vệ', () => {
  let authToken: string;

  beforeAll(async () => {
    const response = await agent
      .post('/auth/login')
      .send({ email: 'admin@example.com', password: 'password' });
    
    authToken = response.body.accessToken;
  });

  it('nên truy cập route được bảo vệ', async () => {
    await agent
      .get('/admin/dashboard')
      .set('Authorization', `Bearer ${authToken}`)
      .expect(200);
  });

  it('nên từ chối khi không có token', async () => {
    await agent
      .get('/admin/dashboard')
      .expect(401);
  });
});
```

## Gieo dữ liệu cơ sở dữ liệu

`E2ETestingModule.getService(token)` resolve provider từ app đang chạy (`getContainer().resolve`) và reject nếu gọi trước `start()` — trên `OrbitApplication` thuần, dùng `app.get(token)` / `app.resolve(token)` (hoặc `app.getContainer().resolve(token)`):

```typescript
beforeAll(async () => {
  await app.start();
  const seeder = await app.getService(SeederService);
  await seeder.seed();
});
```

`OrbitApplication` có `get(token)` / `resolve(token)` / `getContainer()` (không có `getService()`); `E2ETestingModule.getService` fallback về `getContainer().resolve(token)`.

## Kiểm thử kịch bản

`runScenario(app, { name, steps })` nhận `app` là `E2ETestingModule` và object kịch bản:

```typescript
import { e2eTest, runScenario } from '@galaxy-stack/orbit-testing';

const { app, beforeAll, afterAll } = e2eTest(AppModule, { port: 3334 });

beforeAll();
afterAll();

it('Luồng đăng ký người dùng', async () => {
  await runScenario(app, {
    name: 'Luồng đăng ký người dùng',
    steps: [
      {
        name: 'Đăng ký',
        request: {
          method: 'POST',
          path: '/auth/register',
          body: { name: 'Người dùng kiểm thử', email: 'test@example.com', password: 'password123' },
        },
        expect: { status: 201 },
      },
      {
        name: 'Đăng nhập',
        request: {
          method: 'POST',
          path: '/auth/login',
          body: { email: 'test@example.com', password: 'password123' },
        },
        expect: { status: 200 },
      },
    ],
  });
});
```

`runScenario` không truyền agent/context vào callback; mỗi bước có `request: { method, path, body?, headers? }` và `expect: { status, body?, headers? }` (`body` so khớp từng khoá).

## Ghi chú

- `E2ETestingModule` dùng `BunFactory.create(module)` mặc định; có thể thay bằng `createE2EModuleWithFactory(module, factory, options?)` hoặc `app.setFactory(factory)`.
- Mỗi lần `start()` khởi động `Bun.serve` trên cổng đã cấu hình; nhớ `stop()` trong `afterAll`.
