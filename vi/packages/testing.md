# @galaxy-stack/orbit-testing

Tiện ích kiểm thử và trình xây dựng module giả lập.

## Cài đặt

```bash
bun add -d @galaxy-stack/orbit-testing
```

## Trình xây dựng Module kiểm thử

### Tạo Module kiểm thử

```typescript
import { Test, TestingModule } from '@galaxy-stack/orbit-testing';

describe('UserService', () => {
  let module: TestingModule;
  let userService: UserService;

  beforeEach(async () => {
    module = await Test.createTestingModule({
      providers: [UserService, UserRepository],
    }).compile();

    userService = await module.get(UserService);
  });

  afterEach(() => module.close());

  it('nên được định nghĩa', () => {
    expect(userService).toBeDefined();
  });
});
```

Phương thức `TestingModule`: `get<T>(token)` (async), `getService<T>(token)` (alias của `get`), `getRoutes()`, `createHttpServer()`, `close()`. `compile()` trả về Promise.

### Ghi đè Provider

```typescript
const module = await Test.createTestingModule({
  providers: [UserService],
})
  .overrideProvider(UserRepository)
  .useValue({
    findAll: async () => [],
    findOne: async () => null,
  })
  .compile();
```

`OverrideProvider` hỗ trợ `useValue(value)`, `useClass(type)` và `useFactory(factory, inject?)`. `overrideProvider`, `overrideGuard`, `overrideInterceptor` và `overridePipe` đều trả về cùng interface builder (chúng đăng ký bản ghi đè thành provider cho token đó).

### Ghi đè Guard / Pipe / Interceptor

```typescript
const module = await Test.createTestingModule({
  controllers: [UserController],
})
  .overrideGuard(AuthGuard)
  .useValue({ canActivate: () => true })
  .compile();

const module2 = await Test.createTestingModule({
  controllers: [UserController],
})
  .overridePipe(ValidationPipe)
  .useValue({ transform: (v) => v })
  .compile();

const module3 = await Test.createTestingModule({
  controllers: [UserController],
})
  .overrideInterceptor(LoggingInterceptor)
  .useValue({ intercept: (_, next) => next.handle() })
  .compile();
```

## Tiện ích giả lập

### createMock

```typescript
import { createMock } from '@galaxy-stack/orbit-testing';

const mockUserService = createMock<UserService>({
  findAll: async () => [{ id: 1, name: 'John' }],
  findOne: async (id) => ({ id, name: 'John' }),
});
```

`createMock(partial)` trả về object có kiểu `T` (bản thay thế một phần có kiểu; không tự sinh mock kiểu jest).

### createSpyOn

```typescript
import { createSpyOn } from '@galaxy-stack/orbit-testing';

const spy = createSpyOn(userService, 'findAll');
spy.mockReturnValue([{ id: 1, name: 'John' }]); // hoặc spy.mockImplementation(fn)

await userService.findAll();

expect(spy.calls).toHaveLength(1);
expect(spy.calls[0]).toEqual([]);
```

`createSpyOn(obj, method)` trả về `{ calls, mockReturnValue, mockImplementation }` với `calls` là mảng các mảng đối số (không phụ thuộc `jest`).

## Kiểm thử HTTP

### TestHttpServer

Tạo server từ `TestingModule` đã compile và gọi trực tiếp các phương thức route — không mở socket mạng:

```typescript
import { Test, TestHttpServer } from '@galaxy-stack/orbit-testing';

describe('UserController (e2e)', () => {
  let httpServer: TestHttpServer;

  beforeAll(async () => {
    const module = await Test.createTestingModule({
      providers: [UserService],
      controllers: [UserController],
    }).compile();

    httpServer = module.createHttpServer();
  });

  it('GET /users', async () => {
    const response = await httpServer.get('/users');

    expect(response.status).toBe(200);
    expect(await response.json()).toEqual([]);
    response.expect(200); // ném lỗi nếu status khác
  });

  it('POST /users', async () => {
    const response = await httpServer.post('/users', {
      name: 'John',
      email: 'john@example.com',
    });

    response.expect(200);
    expect(await response.json()).toMatchObject({ name: 'John' });
  });

  it('GET /users/:id', async () => {
    const response = await httpServer.get('/users/1');
    expect(response.status).toBe(200);
  });
});
```

Phương thức request: `get(path)`, `post(path, body?)`, `put(path, body?)`, `patch(path, body?)`, `delete(path)`, và `request(method, path, options?)` tổng quát. Chúng trả về `TestResponse` với `status`, `ok`, `headers` (`Headers`), `json<T>()`, `text()` và `expect(status)`.

`TestHttpServer` gọi handler theo dạng `handler.call(controllerInstance, body, params, request)` và resolve controller qua container. Để có đầy đủ ngữ nghĩa HTTP (header, parse query, pipeline guard/pipe), dùng harness E2E bên dưới hoặc ứng dụng `OrbitFactory` thật.

## Kiểm thử E2E

`E2ETestingModule` khởi động ứng dụng Orbit thật trên một port và gửi request `fetch` tới đó:

```typescript
import {
  createE2EModule,
  e2eTest,
  runScenario,
  E2ETestingModule,
} from '@galaxy-stack/orbit-testing';

describe('App E2E', () => {
  const app = createE2EModule(AppModule, { port: 3333 });

  beforeAll(() => app.start());
  afterAll(() => app.stop());

  it('GET /users', async () => {
    const res = await app.get('/users');
    expect(res.status).toBe(200);
    expect(await res.json()).toEqual([]);
  });

  it('POST /users', async () => {
    const res = await app.post('/users', { name: 'John' }, { Authorization: 'Bearer token' });
    res.expect(200);
    await res.expectJson({ name: 'John' });
  });
});
```

- `createE2EModule(AppModule, { port?, timeout? })` → `E2ETestingModule` (`start()`, `stop()`, `getBaseUrl()`, `request(method, path, options?)`, `get`, `post`, `put`, `patch`, `delete`, `setFactory(factory)`, `getService<T>(token)`). `getService(token)` resolve provider từ app đang chạy (`OrbitApplication.getService` hoặc `getContainer().resolve`) và reject nếu chưa `start()`.
- `createE2EModuleWithFactory(AppModule, factory, options?)` cho phép truyền factory ứng dụng tùy chỉnh.
- `e2eTest(AppModule, options?)` trả về `{ app, beforeAll, afterAll }` để gắn vào test runner.
- `E2EResponse`: `status`, `ok`, `headers`, `json()`, `text()`, `expect(status)`, `expectJson(expected)`, `expectHeader(name, value)`.

### Trình chạy kịch bản

```typescript
import { e2eTest, runScenario } from '@galaxy-stack/orbit-testing';

const { app, beforeAll, afterAll } = e2eTest(AppModule, { port: 3334 });

beforeAll();
afterAll();

it('xử lý luồng người dùng', async () => {
  await runScenario(app, {
    name: 'luồng người dùng',
    steps: [
      {
        name: 'Tạo người dùng',
        request: {
          method: 'POST',
          path: '/users',
          body: { name: 'John', email: 'john@test.com' },
        },
        expect: { status: 201, body: { name: 'John' } },
      },
      {
        name: 'Lấy người dùng',
        request: { method: 'GET', path: '/users/1' },
        expect: { status: 200 },
      },
    ],
  });
});
```

### Agent kiểu Supertest

```typescript
import { request } from '@galaxy-stack/orbit-testing';

const res = await request(app)
  .post('/users')
  .set('Authorization', 'Bearer token')
  .send({ name: 'John' })
  .expect(201, { id: 1, name: 'John' });
```

`request(appOrBaseUrl)` trả về `SupertestAgent` với `get`, `post`, `put`, `patch`, `delete`, `head`, `options`; request có `set(name, value)`, `send(body)` và `expect(status, body?)` trả về `{ status, body, headers, text }`.

### Helper snapshot, contract và load

- Snapshot: `SnapshotManager`, `createSnapshotMatcher(testFile, options?)`, `withSnapshots(...)`, `ApiSnapshotTester`.
- Contract: `defineContract(...)`, `endpoint(...)`, `ContractRegistry`, `ContractValidator`, `ContractTestRunner`, `contractRegistry`, `contractValidator`. Phân tích contract hỗ trợ schema **Zod 4** (phụ thuộc hiện tại `zod ^4.6.6`) và vẫn giữ fallback Zod 3, nên `defineContract`/`ContractValidator` suy ra shape từ cả hai major. `validateContract` so cấu trúc, loại và wrapper (không so ràng buộc giá trị); `generateMockFromContract` xử lý string (`'mock-string'`), number (`42`), boolean (`true`), array, đệ quy object và bóc optional/nullable/default — union, literal, enum, record, tuple và kiểu unknown sinh `null`.
- Load: `loadTest(config)`, `LoadTester`, `LoadTestScenario`, `formatLoadTestResult(result)`, `assertLatency(result, metric, maxMs)`, `assertErrorRate(result, maxRate)`, `assertThroughput(result, minRps)`.

## Ngữ cảnh thực thi giả lập

`createMockExecutionContext(options?)` tạo `ExecutionContext` kiểu Nest/Orbit cho unit test guard, interceptor và pipe:

```typescript
import { createMockExecutionContext } from '@galaxy-stack/orbit-testing';

const context = createMockExecutionContext({
  method: 'GET',
  url: '/users/1',
  headers: {
    authorization: 'Bearer token',
  },
  body: {},
  params: { id: '1' },
  query: { page: '1' },
  user: { id: 1, email: 'test@example.com' },
  handler: myHandler,
  class: MyController,
});

// Guard nhận ExecutionContext của core với switchToHttp():
await guard.canActivate(context);

const request = context.switchToHttp().getRequest();
// request.headers.get('authorization') và request.headers.authorization đều hoạt động
```

Tùy chọn: `headers` (`Record<string, string>` hoặc `Headers`), `params`, `query`, `user`, `body`, `url` (mặc định `'/'`), `method` (mặc định `'GET'`), `handler`, `class`, `request` (trường request bổ sung), `response` (object response tùy chỉnh).

Ngữ cảnh trả về có `getRequest()`, `getResponse()`, `getHandler()`, `getClass()`, `getArgs()`, `getArgByIndex(i)`, `getType()`, `switchToHttp()`, `switchToRpc()` và `switchToWs()`. Request giả có object headers thường (kèm alias chữ thường) và phương thức `get(name)` không phân biệt hoa thường, nên guard viết cho `Request` Web hoạt động nguyên vẹn. Response mặc định là `{ statusCode: 200, headers: new Headers(), setHeader(name, value), getHeader(name) }`.

## Xuất khẩu

```typescript
export {
  Test,
  TestingModule,
  TestingModuleBuilder,
  TestHttpServer,
  TestResponse,
  E2ETestingModule,
  E2EResponse,
  createE2EModule,
  createE2EModuleWithFactory,
  e2eTest,
  runScenario,
  SupertestAgent,
  request,
  createMock,
  createSpyOn,
  createMockExecutionContext,
  SnapshotManager,
  createSnapshotMatcher,
  withSnapshots,
  ApiSnapshotTester,
  defineContract,
  endpoint,
  ContractRegistry,
  ContractValidator,
  ContractTestRunner,
  contractRegistry,
  contractValidator,
  loadTest,
  LoadTester,
  formatLoadTestResult,
  assertLatency,
  assertErrorRate,
  assertThroughput,
};
```
