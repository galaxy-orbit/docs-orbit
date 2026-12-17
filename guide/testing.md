# Testing

Orbit provides comprehensive testing utilities for unit and integration testing.

## Installation

```bash
bun add -d @galaxy-stack/orbit-testing
```

## Unit Testing

`Test.createTestingModule({ providers, controllers, imports? })` returns a builder with async `compile()` and `overrideProvider/overrideGuard/overrideInterceptor/overridePipe` methods (each returns an `OverrideProvider` with `useValue`, `useClass`, `useFactory`). `TestingModule.get()`/`getService()` are both async.

### Testing Services

```typescript
import { Test } from '@galaxy-stack/orbit-testing';
import { UserService } from './user.service';
import { UserRepository } from './user.repository';

describe('UserService', () => {
  let userService: UserService;
  let userRepository: { findAll: any; findOne: any; create: any };

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        UserService,
        {
          provide: UserRepository,
          useValue: {
            findAll: async () => [],
            findOne: async () => null,
            create: async (data: any) => ({ id: 1, ...data }),
          },
        },
      ],
    }).compile();

    userService = await module.get(UserService);
    userRepository = await module.get(UserRepository);
  });

  it('should return all users', async () => {
    const users = [{ id: 1, name: 'John' }];
    userRepository.findAll = async () => users;

    const result = await userService.findAll();

    expect(result).toEqual(users);
  });
});
```

### Testing Controllers

Controllers are resolved through the container; you can call methods directly or use `createHttpServer()` (see HTTP Testing below):

```typescript
import { Test } from '@galaxy-stack/orbit-testing';
import { UserController } from './user.controller';
import { UserService } from './user.service';

describe('UserController', () => {
  let controller: UserController;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      controllers: [UserController],
      providers: [
        {
          provide: UserService,
          useValue: {
            findAll: async () => [{ id: 1, name: 'John' }],
            findOne: async (id: string) => ({ id, name: 'John' }),
            create: async (data: any) => ({ id: 1, ...data }),
          },
        },
      ],
    }).compile();

    controller = await module.get(UserController);
  });

  it('should return all users', async () => {
    const result = await controller.findAll();
    expect(result).toHaveLength(1);
  });
});
```

## Mocking

### Using createMock

`createMock(partial)` returns an object typed `T` (a partial replacement, not a jest-style auto-mock):

```typescript
import { createMock } from '@galaxy-stack/orbit-testing';

const mockUserService = createMock<UserService>({
  findAll: async () => [{ id: 1, name: 'John' }],
});
```

### Using createSpyOn

`createSpyOn(obj, method)` returns `{ calls, mockReturnValue, mockImplementation }`:

```typescript
import { createSpyOn } from '@galaxy-stack/orbit-testing';

const spy = createSpyOn(userService, 'findAll');
spy.mockReturnValue([{ id: 1, name: 'John' }]);

await userService.findAll();

expect(spy.calls).toHaveLength(1);
```

## Testing Guards

`createMockExecutionContext(options?)` creates a Nest/Orbit-style `ExecutionContext` for guards, interceptors and pipes:

```typescript
import { Test, createMockExecutionContext } from '@galaxy-stack/orbit-testing';
import { AuthGuard } from './auth.guard';

describe('AuthGuard', () => {
  let guard: AuthGuard;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [AuthGuard],
    }).compile();

    guard = await module.get(AuthGuard);
  });

  it('should allow with a valid token', async () => {
    const context = createMockExecutionContext({
      headers: { authorization: 'Bearer valid-token' },
    });

    const result = await guard.canActivate(context);

    expect(result).toBe(true);
  });

  it('should reject without a token', async () => {
    const context = createMockExecutionContext({
      headers: {},
    });

    await expect(guard.canActivate(context)).rejects.toThrow();
  });
});
```

The mock context has `getRequest()`, `getResponse()`, `getHandler()`, `getClass()`, `getArgs()`, `switchToHttp()`; headers are accessible both as a plain object (with lower-case aliases) and via a case-insensitive `get(name)`.

## Testing Pipes

```typescript
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';
import { z } from 'zod';

describe('ZodValidationPipe', () => {
  const schema = z.object({ name: z.string().min(1), email: z.string().email() });
  const pipe = new ZodValidationPipe(schema);

  it('should accept valid data', () => {
    const validData = { name: 'John', email: 'john@example.com' };
    const result = pipe.transform(validData, { type: 'body' });
    expect(result).toEqual(validData);
  });

  it('should reject invalid data', () => {
    const invalidData = { name: '' };
    expect(() => pipe.transform(invalidData, { type: 'body' })).toThrow();
  });
});
```

## Overriding Providers

Each `override*` call returns the builder, so call `overrideProvider`/`overrideGuard` individually before `compile()`:

```typescript
const builder = Test.createTestingModule({ imports: [UserModule] });
builder.overrideProvider(UserRepository).useValue(mockUserRepository);
builder.overrideGuard(AuthGuard).useValue({ canActivate: () => true });
const module = await builder.compile();
```

## HTTP Testing without a socket

```typescript
import { Test } from '@galaxy-stack/orbit-testing';

const module = await Test.createTestingModule({
  controllers: [UserController],
  providers: [UserService],
}).compile();

const http = module.createHttpServer();
const res = await http.get('/users');
expect(res.status).toBe(200);
expect(await res.json()).toEqual([]);
```

`TestHttpServer` calls the handler directly (`handler.call(controller, body, params, request)`) and does not run the full guard/pipe pipeline — use real E2E for full HTTP flows.

## Testing with a Database

```typescript
describe('UserService (integration)', () => {
  let userService: UserService;
  let module: TestingModule;

  beforeAll(async () => {
    module = await Test.createTestingModule({
      imports: [
        DatabaseModule.forRoot({
          type: 'sqlite',
          database: ':memory:',
        }),
        UserModule,
      ],
    }).compile();

    userService = await module.get(UserService);
  });

  afterAll(async () => {
    await module.close();
  });

  it('should create and retrieve a user', async () => {
    const created = await userService.create({
      name: 'John',
      email: 'john@example.com',
    });

    const found = await userService.findOne(created.id);

    expect(found).toEqual(created);
  });
});
```

There is no `DatabaseService.runMigrations()` / `clearTables()` — prepare data through repositories or `DATA_SOURCE` (`query()`) directly. See [E2E Testing](/guide/e2e-testing) for `createE2EModule`/`e2eTest`/`runScenario`.

## Running Tests

```bash
# Run all tests
bun test

# Run a specific file
bun test src/users/user.service.spec.ts

# Watch mode
bun test --watch

# Coverage
bun test --coverage
```

See [@galaxy-stack/orbit-testing](/packages/testing) for snapshot, contract and load helpers.
