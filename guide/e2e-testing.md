# E2E Testing

End-to-end testing with `@galaxy-stack/orbit-testing`.

## Setup

`createE2EModule(AppModule, options?)` creates an `E2ETestingModule` that starts the real Orbit application on a port (`start()`, `stop()`). There is no `E2ETestingModule.create()` or `getHttpAgent()`: use `request(app)`/`SupertestAgent` or the `get/post/...` methods on the module:

```typescript
import {
  createE2EModule,
  e2eTest,
  request,
  type E2ETestingModule,
  type SupertestAgent,
} from '@galaxy-stack/orbit-testing';
import { AppModule } from '../src/app.module';

describe('Users API (e2e)', () => {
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

`e2eTest(AppModule, { port?, timeout? })` returns `{ app, beforeAll, afterAll }` for direct use in test runner hooks.

## HTTP Testing

`E2ETestingModule` has `get`, `post`, `put`, `patch`, `delete`, `request(method, path, options?)` returning `E2EResponse` with `status`, `ok`, `headers`, `json()`, `text()`, `expect(status)`, `expectJson(expected)`, `expectHeader(name, value)`.

`request(app)` returns a `SupertestAgent` with `.get/.post/...`, `.set(name, value)`, `.send(body)`, `.expect(status, body?)`:

```typescript
describe('POST /users', () => {
  it('should create a user', async () => {
    const response = await agent
      .post('/users')
      .send({ name: 'John', email: 'john@example.com' })
      .expect(201);

    expect(response.body.name).toBe('John');
    expect(response.body.id).toBeDefined();
  });

  it('should validate input', async () => {
    await agent
      .post('/users')
      .send({ name: '' })
      .expect(400);
  });
});
```

## Authentication

```typescript
describe('Protected Routes', () => {
  let authToken: string;

  beforeAll(async () => {
    const response = await agent
      .post('/auth/login')
      .send({ email: 'admin@example.com', password: 'password' });

    authToken = response.body.accessToken;
  });

  it('should access protected route', async () => {
    await agent
      .get('/admin/dashboard')
      .set('Authorization', `Bearer ${authToken}`)
      .expect(200);
  });

  it('should reject without token', async () => {
    await agent
      .get('/admin/dashboard')
      .expect(401);
  });
});
```

## Database Seeding

`E2ETestingModule.getService(token)` resolves a provider from the running app (via `getContainer().resolve`) and rejects if called before `start()` — on a bare `OrbitApplication`, use `app.get(token)` / `app.resolve(token)` (or `app.getContainer().resolve(token)`):

```typescript
beforeAll(async () => {
  await app.start();
  const seeder = await app.getService(SeederService);
  await seeder.seed();
});
```

`OrbitApplication` itself has `get(token)` / `resolve(token)` / `getContainer()` (no `getService()`); `E2ETestingModule.getService` falls back to `getContainer().resolve(token)`.

## Scenario Testing

`runScenario(app, { name, steps })` takes the `E2ETestingModule` as `app` and a scenario object:

```typescript
import { e2eTest, runScenario } from '@galaxy-stack/orbit-testing';

const { app, beforeAll, afterAll } = e2eTest(AppModule, { port: 3334 });

beforeAll();
afterAll();

it('User Registration Flow', async () => {
  await runScenario(app, {
    name: 'User Registration Flow',
    steps: [
      {
        name: 'Register',
        request: {
          method: 'POST',
          path: '/auth/register',
          body: { name: 'Test User', email: 'test@example.com', password: 'password123' },
        },
        expect: { status: 201 },
      },
      {
        name: 'Login',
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

`runScenario` does not pass an agent/context to a callback; each step has `request: { method, path, body?, headers? }` and `expect: { status, body?, headers? }` (`body` matches key by key).

## Notes

- `E2ETestingModule` uses `BunFactory.create(module)` by default; replace it with `createE2EModuleWithFactory(module, factory, options?)` or `app.setFactory(factory)`.
- Each `start()` boots `Bun.serve` on the configured port; remember `stop()` in `afterAll`.
