# @galaxy-stack/orbit-testing

Testing utilities and mock module builder.

## Installation

```bash
bun add -d @galaxy-stack/orbit-testing
```

## Test Module Builder

### Create Testing Module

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

  it('should be defined', () => {
    expect(userService).toBeDefined();
  });
});
```

`TestingModule` methods: `get<T>(token)` (async), `getService<T>(token)` (alias of `get`), `getRoutes()`, `createHttpServer()`, `close()`. `compile()` returns a Promise.

### Override Providers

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

`OverrideProvider` supports `useValue(value)`, `useClass(type)`, and `useFactory(factory, inject?)`. `overrideProvider`, `overrideGuard`, `overrideInterceptor` and `overridePipe` all return the same builder interface (they register the override as a provider for that token).

### Override Guards / Pipes / Interceptors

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

## Mock Utilities

### createMock

```typescript
import { createMock } from '@galaxy-stack/orbit-testing';

const mockUserService = createMock<UserService>({
  findAll: async () => [{ id: 1, name: 'John' }],
  findOne: async (id) => ({ id, name: 'John' }),
});
```

`createMock(partial)` returns the object typed as `T` (a typed partial stand-in; it does not auto-generate jest mocks).

### createSpyOn

```typescript
import { createSpyOn } from '@galaxy-stack/orbit-testing';

const spy = createSpyOn(userService, 'findAll');
spy.mockReturnValue([{ id: 1, name: 'John' }]); // or spy.mockImplementation(fn)

await userService.findAll();

expect(spy.calls).toHaveLength(1);
expect(spy.calls[0]).toEqual([]);
```

`createSpyOn(obj, method)` returns `{ calls, mockReturnValue, mockImplementation }` where `calls` is an array of argument arrays (it does not depend on `jest`).

## HTTP Testing

### TestHttpServer

Build a server from a compiled `TestingModule` and call the route methods directly — no network socket is opened:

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
    response.expect(200); // throws when status differs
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

Request methods: `get(path)`, `post(path, body?)`, `put(path, body?)`, `patch(path, body?)`, `delete(path)`, and the generic `request(method, path, options?)`. They resolve to a `TestResponse` with `status`, `ok`, `headers` (`Headers`), `json<T>()`, `text()`, and `expect(status)`.

`TestHttpServer` invokes each handler as `handler.call(controllerInstance, body, params, request)` and resolves the controller through the container. For full HTTP semantics (headers, query parsing, guards/pipes pipeline) use the E2E harness below or a real `OrbitFactory` app.

## E2E Testing

`E2ETestingModule` boots a real Orbit application on a port and issues `fetch` requests against it:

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

- `createE2EModule(AppModule, { port?, timeout? })` → `E2ETestingModule` (`start()`, `stop()`, `getBaseUrl()`, `request(method, path, options?)`, `get`, `post`, `put`, `patch`, `delete`, `setFactory(factory)`, `getService<T>(token)`). `getService(token)` resolves a provider from the running app (`OrbitApplication.getService` or `getContainer().resolve`) and rejects before `start()`.
- `createE2EModuleWithFactory(AppModule, factory, options?)` lets you inject a custom app factory.
- `e2eTest(AppModule, options?)` returns `{ app, beforeAll, afterAll }` to plug into your test runner.
- `E2EResponse`: `status`, `ok`, `headers`, `json()`, `text()`, `expect(status)`, `expectJson(expected)`, `expectHeader(name, value)`.

### Scenario runner

```typescript
import { e2eTest, runScenario } from '@galaxy-stack/orbit-testing';

const { app, beforeAll, afterAll } = e2eTest(AppModule, { port: 3334 });

beforeAll();
afterAll();

it('handles the user flow', async () => {
  await runScenario(app, {
    name: 'user flow',
    steps: [
      {
        name: 'Create user',
        request: {
          method: 'POST',
          path: '/users',
          body: { name: 'John', email: 'john@test.com' },
        },
        expect: { status: 201, body: { name: 'John' } },
      },
      {
        name: 'Get user',
        request: { method: 'GET', path: '/users/1' },
        expect: { status: 200 },
      },
    ],
  });
});
```

### Supertest-style agent

```typescript
import { request } from '@galaxy-stack/orbit-testing';

const res = await request(app)
  .post('/users')
  .set('Authorization', 'Bearer token')
  .send({ name: 'John' })
  .expect(201, { id: 1, name: 'John' });
```

`request(appOrBaseUrl)` returns a `SupertestAgent` with `get`, `post`, `put`, `patch`, `delete`, `head`, `options`; requests expose `set(name, value)`, `send(body)`, and `expect(status, body?)` resolving to `{ status, body, headers, text }`.

### Snapshot, contract and load helpers

- Snapshots: `SnapshotManager`, `createSnapshotMatcher(testFile, options?)`, `withSnapshots(...)`, `ApiSnapshotTester`.
- Contracts: `defineContract(...)`, `endpoint(...)`, `ContractRegistry`, `ContractValidator`, `ContractTestRunner`, `contractRegistry`, `contractValidator`. Contract introspection supports **Zod 4** schemas (current dependency `zod ^4.6.6`) and keeps a Zod 3 fallback, so `defineContract`/`ContractValidator` can derive shapes from either major. `validateContract` compares structure, kinds and wrappers (not value constraints); `generateMockFromContract` handles string (`'mock-string'`), number (`42`), boolean (`true`), array, object recursion and optional/nullable/default unwrapping — unions, literals, enums, records, tuples and unknown types generate `null`.
- Load: `loadTest(config)`, `LoadTester`, `LoadTestScenario`, `formatLoadTestResult(result)`, `assertLatency(result, metric, maxMs)`, `assertErrorRate(result, maxRate)`, `assertThroughput(result, minRps)`.

## Execution Context Mock

`createMockExecutionContext(options?)` builds a Nest/Orbit-style `ExecutionContext` for guard, interceptor and pipe unit tests:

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

// Guard receives a core ExecutionContext with switchToHttp():
await guard.canActivate(context);

const request = context.switchToHttp().getRequest();
// request.headers.get('authorization') and request.headers.authorization both work
```

Options: `headers` (`Record<string, string>` or `Headers`), `params`, `query`, `user`, `body`, `url` (default `'/'`), `method` (default `'GET'`), `handler`, `class`, `request` (extra request fields), `response` (custom response object).

The returned context exposes `getRequest()`, `getResponse()`, `getHandler()`, `getClass()`, `getArgs()`, `getArgByIndex(i)`, `getType()`, `switchToHttp()`, `switchToRpc()` and `switchToWs()`. The mock request has a plain headers object (with lower-cased aliases) plus a case-insensitive `get(name)` method, so guards written for Web `Request` work unchanged. The default response is `{ statusCode: 200, headers: new Headers(), setHeader(name, value), getHeader(name) }`.

## Exports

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
