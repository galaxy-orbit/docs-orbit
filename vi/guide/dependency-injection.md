# Tiêm phụ thuộc

Hệ thống Tiêm phụ thuộc (DI) của Orbit quản lý việc tạo và vòng đời của các thành phần trong ứng dụng của bạn.

## Cách hoạt động

Khi bạn sử dụng decorator `@Injectable()`, Orbit đăng ký lớp với container DI. Các tham số constructor được giải quyết tự động qua `design:paramtypes` (cần `experimentalDecorators` + `emitDecoratorMetadata`):

```typescript
@Injectable()
export class UserService {
  constructor(
    private databaseService: DatabaseService,
    private loggerService: LoggerService
  ) {}
}
```

Container:
1. Đọc kiểu tham số constructor qua phản chiếu
2. Giải quyết từng phụ thuộc một cách đệ quy
3. Tạo và lưu trữ instance dựa trên phạm vi
4. Tiêm các phụ thuộc đã giải quyết

## Luồng giải quyết của Container

```text
container.resolve(UserController)
        |
        v
  Đọc tham số constructor (design:paramtypes + @Inject ghi đè)
        |
        v
  Giải quyết từng phụ thuộc (đệ quy)
        |
        v
  new UserController(userService, authService)  [cache theo phạm vi]
```

`container.resolve(token)` (async) và `container.get(token)` (đồng bộ, trả instance đã resolve hoặc `undefined`) đều có; `container.has(token)` kiểm tra đăng ký; `container.getAllInstances()` resolve mọi provider. `container.runWithRequestScope(fn)` chạy `fn` trong một request scope `AsyncLocalStorage`; `container.setRequestValue(REQUEST, request)` gắn request hiện tại vào đó và `container.isInRequestScope()` cho biết scope có đang hoạt động không.

## Phương pháp đăng ký

### Sử dụng @Injectable()

```typescript
import { Injectable, Module } from '@galaxy-stack/orbit-core';

@Injectable()
export class UserService {}

@Module({
  providers: [UserService],
})
export class UserModule {}
```

### Sử dụng đối tượng Provider

```typescript
@Module({
  providers: [
    { provide: UserService, useClass: UserService },
    { provide: 'API_KEY', useValue: 'secret-key' },
    {
      provide: 'CONNECTION',
      useFactory: (config: ConfigService) => createConnection(config),
      inject: [ConfigService],
    },
    { provide: 'ALIAS', useExisting: UserService },
  ],
})
export class AppModule {}
```

## Token tiêm

### Token lớp

```typescript
@Injectable()
export class UserService {}

// Tiêm bằng tham chiếu lớp
constructor(private userService: UserService) {}
```

### Token chuỗi

```typescript
{ provide: 'DATABASE_URL', useValue: 'postgres://...' }

// Tiêm với @Inject
constructor(@Inject('DATABASE_URL') private dbUrl: string) {}
```

### Token biểu tượng

```typescript
import { Inject } from '@galaxy-stack/orbit-core';

const DATABASE = Symbol('DATABASE');

{ provide: DATABASE, useFactory: createDb }

constructor(@Inject(DATABASE) private db: Database) {}
```

### Phụ thuộc tùy chọn

```typescript
import { Injectable, Optional } from '@galaxy-stack/orbit-core';

@Injectable()
export class UserService {
  constructor(@Optional() private logger?: LoggerService) {}
}
```

## Phạm vi

### Singleton (Mặc định)

```typescript
@Injectable() // hoặc @Injectable({ scope: Scope.DEFAULT })
export class ConfigService {}
```

- Được tạo một lần khi yêu cầu đầu tiên
- Cùng một instance được chia sẻ ở mọi nơi
- Tồn tại trong suốt vòng đời ứng dụng

### Yêu cầu

```typescript
import { Injectable, Inject, Scope, REQUEST } from '@galaxy-stack/orbit-core';

@Injectable({ scope: Scope.REQUEST })
export class RequestLogger {
  constructor(@Inject(REQUEST) private request: Request) {}
}
```

- Mỗi yêu cầu HTTP chạy trong scope `AsyncLocalStorage` riêng (`container.runWithRequestScope`), với token `REQUEST` gắn vào Web `Request` hiện tại
- Một instance mỗi request scope; được giải phóng cùng scope
- Ngoài request scope, mỗi lần `resolve()` tạo instance mới; resolve token `REQUEST` ngoài request scope ném lỗi mô tả rõ
- Inject `REQUEST` **không** cần khai báo `@Injectable({ scope: Scope.REQUEST })`: từ `@galaxy-stack/orbit-core 0.3.1`, provider (hoặc controller) inject token `REQUEST` tự động thành request-scoped, nên không thể rò rỉ instance của request đầu sang các request sau

### Tạm thời

```typescript
@Injectable({ scope: Scope.TRANSIENT })
export class TemporaryService {}
```

- Instance mới mỗi lần resolve/tiêm (trong request scope nó được tạo lại mỗi lần resolve, không cache trong store)
- Không bao giờ được chia sẻ
- Hữu ích cho các dịch vụ có trạng thái

## Bong bóng phạm vi

Provider hoặc controller `DEFAULT` phụ thuộc (trực tiếp hoặc gián tiếp) vào provider `REQUEST` sẽ tự động chuyển sang phạm vi yêu cầu — container tính phạm vi hiệu lực từ phụ thuộc constructor (hoặc danh sách `inject` của factory) và cache lại:

```typescript
@Injectable({ scope: Scope.REQUEST })
export class RequestContext {}

@Injectable() // phạm vi hiệu lực: REQUEST vì phụ thuộc
export class UserService {
  constructor(private ctx: RequestContext) {}
}
```

Controller cũng bong bóng tương tự: controller có constructor phụ thuộc provider phạm vi yêu cầu được resolve theo từng yêu cầu và nhận đúng instance gắn với request. Alias `useExisting` thừa hưởng phạm vi hiệu lực của target, nên alias một provider request-scoped (vd. `{ provide: APP_GUARD, useExisting: RequestScopedGuard }`) resolve theo từng request thay vì cache instance của request đầu. `container.getEffectiveScope(token)` (công khai từ 0.3.1) trả về `Scope.REQUEST` / `DEFAULT` / `TRANSIENT` đã tính, hoặc `undefined` với token không tồn tại.

## Provider bất đồng bộ

`useFactory` hỗ trợ async; container await factory trước khi tiêm:

```typescript
{
  provide: 'DATABASE',
  useFactory: async () => {
    const connection = await createConnection();
    await connection.runMigrations();
    return connection;
  },
}
```

## Phụ thuộc vòng tròn

`forwardRef()` được module scanner xử lý cho **imports của module**. Container **không** resolve `forwardRef(() => Service)` trong constructor injector — inject forward reference làm phụ thuộc provider sẽ lỗi hoặc nhận chính wrapper. Phụ thuộc vòng tròn giữa provider được báo `Circular dependency detected: A -> B -> A`. Hãy phá vòng bằng factory provider, phụ thuộc `@Optional()`, hoặc service trung gian:

```typescript
import { forwardRef } from '@galaxy-stack/orbit-core';

@Module({
  imports: [forwardRef(() => PostModule)],
})
export class UserModule {}
```

## Ranh giới Module

Mặc định `ModuleScanner` đăng ký provider của mọi module vào **một container dùng chung**, nên provider có thể resolve chéo module dù không có `exports`; một token resolve thành một instance dùng chung cho mọi module import. `exports` là metadata công khai (và nuôi global module, đồ thị devtools). Vẫn nên liệt kê provider muốn chia sẻ trong `exports`:

```typescript
@Module({
  providers: [UserService],
  exports: [UserService],
})
export class UserModule {}
```

Để thực thi các ranh giới đó lúc compile, bật kiểm tra strict:

```typescript
const app = await OrbitFactory.create(AppModule, { strictModuleBoundaries: true });
```

Khi đó bootstrap ném `ModuleBoundaryError` (liệt kê mọi vi phạm) nếu provider/controller inject token không khai báo trong module của nó, không được import export (trực tiếp hoặc qua re-export), không do module toàn cục cung cấp, không phải token framework (`Container`, `REQUEST`, `APP_*`), và không phải phụ thuộc `@Optional()`. Container không đổi: chế độ mặc định vẫn phẳng và dùng chung. Xem [Ranh giới Module](/vi/guide/modules#ranh-gioi-module) cho đầy đủ quy tắc và dạng lỗi.

Xem thêm [Module](/vi/guide/modules) và [Provider](/vi/guide/providers).
