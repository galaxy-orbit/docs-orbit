# Kiểm thử

Orbit cung cấp các tiện ích kiểm thử toàn diện cho kiểm thử đơn vị và tích hợp.

## Cài đặt

```bash
bun add -d @galaxy-stack/orbit-testing
```

## Kiểm thử đơn vị

`Test.createTestingModule({ providers, controllers, imports? })` trả về builder với `compile()` async và các phương thức `overrideProvider/overrideGuard/overrideInterceptor/overridePipe` (mỗi phương thức trả về `OverrideProvider` với `useValue`, `useClass`, `useFactory`). `TestingModule.get()`/`getService()` đều async.

### Kiểm thử Services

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

  it('nên trả về tất cả người dùng', async () => {
    const users = [{ id: 1, name: 'John' }];
    userRepository.findAll = async () => users;

    const result = await userService.findAll();

    expect(result).toEqual(users);
  });
});
```

### Kiểm thử Controllers

Controller được resolve qua container; có thể gọi trực tiếp phương thức hoặc dùng `createHttpServer()` (xem phần HTTP Testing):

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

  it('nên trả về tất cả người dùng', async () => {
    const result = await controller.findAll();
    expect(result).toHaveLength(1);
  });
});
```

## Mocking

### Sử dụng createMock

`createMock(partial)` trả về object có kiểu `T` (bản thay thế một phần, không tự sinh mock kiểu jest):

```typescript
import { createMock } from '@galaxy-stack/orbit-testing';

const mockUserService = createMock<UserService>({
  findAll: async () => [{ id: 1, name: 'John' }],
});
```

### Sử dụng createSpyOn

`createSpyOn(obj, method)` trả về `{ calls, mockReturnValue, mockImplementation }`:

```typescript
import { createSpyOn } from '@galaxy-stack/orbit-testing';

const spy = createSpyOn(userService, 'findAll');
spy.mockReturnValue([{ id: 1, name: 'John' }]);

await userService.findAll();

expect(spy.calls).toHaveLength(1);
```

## Kiểm thử Guards

`createMockExecutionContext(options?)` tạo `ExecutionContext` kiểu Nest/Orbit cho guard, interceptor, pipe:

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

  it('nên cho phép với token hợp lệ', async () => {
    const context = createMockExecutionContext({
      headers: { authorization: 'Bearer valid-token' },
    });

    const result = await guard.canActivate(context);

    expect(result).toBe(true);
  });

  it('nên từ chối khi không có token', async () => {
    const context = createMockExecutionContext({
      headers: {},
    });

    await expect(guard.canActivate(context)).rejects.toThrow();
  });
});
```

Ngữ cảnh giả có `getRequest()`, `getResponse()`, `getHandler()`, `getClass()`, `getArgs()`, `switchToHttp()`; header vừa truy cập được bằng object thường (có alias chữ thường) vừa có `get(name)` không phân biệt hoa thường.

## Kiểm thử Pipes

```typescript
import { Test } from '@galaxy-stack/orbit-testing';
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';
import { z } from 'zod';

describe('ZodValidationPipe', () => {
  const schema = z.object({ name: z.string().min(1), email: z.string().email() });
  const pipe = new ZodValidationPipe(schema);

  it('nên cho phép dữ liệu hợp lệ', () => {
    const validData = { name: 'John', email: 'john@example.com' };
    const result = pipe.transform(validData, { type: 'body' });
    expect(result).toEqual(validData);
  });

  it('nên từ chối dữ liệu không hợp lệ', () => {
    const invalidData = { name: '' };
    expect(() => pipe.transform(invalidData, { type: 'body' })).toThrow();
  });
});
```

## Ghi đè Providers

Mỗi lời gọi `override*` trả về builder, nên cần gọi `overrideProvider`/`overrideGuard` riêng lẻ trước `compile()`:

```typescript
const builder = Test.createTestingModule({ imports: [UserModule] });
builder.overrideProvider(UserRepository).useValue(mockUserRepository);
builder.overrideGuard(AuthGuard).useValue({ canActivate: () => true });
const module = await builder.compile();
```

## Kiểm thử HTTP không cần socket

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

`TestHttpServer` gọi handler trực tiếp (`handler.call(controller, body, params, request)`), không chạy guard/pipe pipeline đầy đủ — dùng E2E thật cho luồng HTTP đầy đủ.

## Kiểm thử với Cơ sở dữ liệu

```typescript
describe('UserService (Tích hợp)', () => {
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

  it('nên tạo và truy xuất người dùng', async () => {
    const created = await userService.create({
      name: 'John',
      email: 'john@example.com',
    });

    const found = await userService.findOne(created.id);

    expect(found).toEqual(created);
  });
});
```

Không có `DatabaseService.runMigrations()`/`clearTables()` — hãy chuẩn bị dữ liệu qua repository hoặc `DATA_SOURCE` (`query()`) trực tiếp. Xem [Kiểm thử E2E](/vi/guide/e2e-testing) cho `createE2EModule`/`e2eTest`/`runScenario`.

## Chạy Kiểm thử

```bash
# Chạy tất cả kiểm thử
bun test

# Chạy file cụ thể
bun test src/users/user.service.spec.ts

# Chế độ theo dõi
bun test --watch

# Báo cáo phủ
bun test --coverage
```
