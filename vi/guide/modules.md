# Module

Module là các khối xây dựng cơ bản của ứng dụng Orbit. Chúng giúp tổ chức mã nguồn thành các khối chức năng gắn kết.

## Tổng quan

Module là một lớp được trang trí bằng `@Module()` cung cấp metadata về cách cấu trúc ứng dụng.

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { UserController } from './user.controller';
import { UserService } from './user.service';

@Module({
  controllers: [UserController],
  providers: [UserService],
})
export class UserModule {}
```

## Tùy chọn Decorator Module

| Thuộc tính | Mô tả |
|----------|-------------|
| `imports` | Danh sách module để nhập (class module, `DynamicModule`, `forwardRef()`, hoặc factory lười `() => Module`) |
| `controllers` | Controller cần khởi tạo |
| `providers` | Provider cần khởi tạo bởi container DI |
| `exports` | Provider chia sẻ cho module khác (metadata — xem giới hạn bên dưới) |
| `global` | Đánh dấu module toàn cục; tương đương `@Global()` |

## Module tính năng

Tổ chức ứng dụng theo tính năng:

```typescript
// users/user.module.ts
@Module({
  controllers: [UserController],
  providers: [UserService, UserRepository],
  exports: [UserService],
})
export class UserModule {}

// posts/post.module.ts
@Module({
  imports: [UserModule], // Nhập UserModule để sử dụng UserService
  controllers: [PostController],
  providers: [PostService],
})
export class PostModule {}
```

`ModuleScanner` đăng ký tất cả provider/controller của mọi module vào cùng một container và **không** cô lập provider theo module — `exports` đánh dấu provider công khai (và phục vụ module toàn cục, kiểm tra ranh giới strict và đồ thị devtools). Một module cũng có thể nằm trong `exports` để **re-export** mọi thứ nó export; xem [Re-export Module](#re-export-module).

## Module gốc

Mỗi ứng dụng có một module gốc:

```typescript
@Module({
  imports: [
    ConfigModule.forRoot(),
    DatabaseModule.forRoot(),
    UserModule,
    PostModule,
  ],
})
export class AppModule {}
```

## Module toàn cục

Module là toàn cục khi được trang trí `@Global()`, khai báo `@Module({ global: true })`, hoặc trả về `DynamicModule` có `global: true`. Provider của module toàn cục được đăng ký cho toàn ứng dụng (ngay trong lúc compile):

```typescript
import { Global, Module } from '@galaxy-stack/orbit-core';

@Global()
@Module({
  providers: [ConfigService],
  exports: [ConfigService],
})
export class ConfigModule {}
```

Hoặc với module động:

```typescript
@Module({})
export class ConfigModule {
  static forRoot(options: ConfigOptions = {}): DynamicModule {
    return {
      module: ConfigModule,
      global: true,
      providers: [ConfigService, { provide: CONFIG_OPTIONS, useValue: options }],
      exports: [ConfigService],
    };
  }
}
```

## Module động

Tạo module có thể cấu hình:

```typescript
import { Module, type DynamicModule } from '@galaxy-stack/orbit-core';

@Module({})
export class DatabaseModule {
  static forRoot(options: DatabaseOptions): DynamicModule {
    return {
      module: DatabaseModule,
      providers: [
        {
          provide: 'DATABASE_OPTIONS',
          useValue: options,
        },
        DatabaseService,
      ],
      exports: [DatabaseService],
      global: true,
    };
  }
}
```

### Nhiều module động cùng một class

Mỗi **instance module động** được biên dịch độc lập, nên một class module có thể cung cấp nhiều factory trong cùng mảng `imports`:

```typescript
@Module({
  imports: [
    DatabaseModule.forRoot({ type: 'sqlite', database: ':memory:' }),
    DatabaseModule.forFeature([User], new Map([[User, users]])),
  ],
})
export class AppModule {}
```

`forRoot()` và `forFeature()` đều trả `DynamicModule` với `module` là `DatabaseModule`; cả hai đều được quét, đều đóng góp provider/export và provider của chúng không ghi đè lên nhau. Quy tắc:

- **Module động dedupe theo danh tính object.** Hai object khác nhau từ `forRoot()` / `forFeature()` (hoặc hai lần gọi `forFeature` cho entity khác nhau) đều được biên dịch. Cùng một object `DynamicModule` được tham chiếu hai lần chỉ biên dịch một lần.
- **Module tĩnh dedupe theo class.** Module class được import qua nhiều đường (diamond import) chỉ biên dịch một lần và dùng chung provider.
- `getAllModules()` / devtools liệt kê mọi instance module đã biên dịch (một entry cho mỗi module động khác nhau cộng một entry cho mỗi class tĩnh).
- Provider toàn cục `APP_GUARD` / `APP_PIPE` / `APP_INTERCEPTOR` / `APP_FILTER` được thu theo từng instance đã biên dịch: hai instance động khác nhau đóng góp riêng, instance dùng chung chỉ tính một lần.
- Middleware `configure()` vẫn chạy một lần cho mỗi class module dù có nhiều instance động cùng chia sẻ class đó.

## Re-export Module

Phần tử trong `exports` có thể là **class module** chứ không chỉ token provider. Liệt kê một module đã import sẽ re-export các provider được export của nó một cách bắc cầu (transitive), nên module dùng `CoreModule` có thể inject mọi thứ `CommonModule` export mà không cần tự import `CommonModule`:

```typescript
@Module({
  providers: [CommonService],
  exports: [CommonService],
})
export class CommonModule {}

@Module({
  imports: [CommonModule],
  exports: [CommonModule], // re-export CommonService bắc cầu
})
export class CoreModule {}

@Module({
  imports: [CoreModule],
  controllers: [UsersController], // giờ có thể inject CommonService
})
export class UsersModule {}
```

- Re-export được resolve qua chuỗi import, nên `A exports B`, `B exports C` làm provider được export của `C` hiển thị với module import `A`.
- Với `strictModuleBoundaries: true`, provider được phép inject token được export bởi module re-export giống như export từ `imports` trực tiếp; provider riêng tư (không export) của module được re-export vẫn là riêng tư.
- Re-export không đổi container runtime dùng chung: `exports` vẫn là metadata hiển thị (dùng cho kiểm tra ranh giới và global module), và mỗi token vẫn giữ một instance dùng chung.

## Tham chiếu xuôi

Xử lý các phụ thuộc vòng tròn giữa các module trong `imports`:

```typescript
import { forwardRef } from '@galaxy-stack/orbit-core';

@Module({
  imports: [forwardRef(() => PostModule)],
})
export class UserModule {}
```

`forwardRef()` được `ModuleScanner` xử lý trong `imports` và được container DI xử lý cho **phụ thuộc vòng tròn giữa provider** — trang trí tham số constructor bằng `@Inject(forwardRef(() => OtherService))` (xem [Phụ thuộc vòng tròn](/vi/guide/dependency-injection#phu-thuoc-vong-tron)). Vòng lặp thực sự không thể giải quyết vẫn ném `Circular dependency detected: A -> B -> A`.

## Ranh giới Module

Mặc định Orbit dùng **một container dùng chung**: `ModuleScanner` đăng ký provider của mọi module vào cùng một container, nên provider vẫn resolve chéo module dù không có `exports`. `exports` được giữ như metadata công khai (dùng cho global module và đồ thị devtools), và một token vẫn resolve thành **một instance dùng chung** cho mọi module inject nó (cùng lưu ý shared-instance như NestJS).

Bạn có thể bật **kiểm tra ranh giới lúc compile** mà không đổi mô hình runtime đó:

```typescript
import { OrbitFactory, ModuleBoundaryError } from '@galaxy-stack/orbit-core';

// Fail-fast lúc bootstrap nếu provider/controller inject token không thấy được
const app = await OrbitFactory.create(AppModule, { strictModuleBoundaries: true });
```

Với `strictModuleBoundaries: true` (mặc định `false`), compiler kiểm tra mọi module đã biên dịch trước khi đăng ký bất cứ thứ gì. Provider, controller hoặc class module chỉ được inject token khi:

- **khai báo trong cùng module** (`providers` / `controllers` của chính nó);
- **được export bởi module nó import** trực tiếp, hoặc re-export gián tiếp qua chuỗi import;
- **do module toàn cục cung cấp** — `@Global()`, `@Module({ global: true })`, hoặc `DynamicModule` có `global: true`;
- là **token framework**: `Container`, `REQUEST`, `APP_GUARD`, `APP_PIPE`, `APP_INTERCEPTOR`, `APP_FILTER`, hoặc bất kỳ class module nào.

Phụ thuộc tùy chọn (`@Optional()`) được miễn kiểm tra — được phép resolve thành `undefined`. Khi kiểm tra thất bại, bootstrap reject bằng **`ModuleBoundaryError`** gom mọi vi phạm thay vì dừng ở lỗi đầu tiên:

```typescript
try {
  await OrbitFactory.create(AppModule, { strictModuleBoundaries: true });
} catch (error) {
  if (error instanceof ModuleBoundaryError) {
    for (const violation of error.violations) {
      console.error(violation.module.name, violation.consumerKind, violation.consumer, '->', violation.dependency);
      console.error(violation.message);
    }
  }
}
```

Mỗi vi phạm mang `{ module, consumerKind: 'provider' | 'controller' | 'module', consumer, dependency, message }`; `error.message` liệt kê sẵn mọi offender và cách sửa (khai báo provider trong module, import module export nó, hoặc đánh dấu module `@Global()`). `ModuleBoundaryError`, `validateModuleBoundaries` và kiểu `ModuleBoundaryViolation` được export từ `@galaxy-stack/orbit-core`, và `new ModuleCompiler(container, scanner, { strictModuleBoundaries: true })` cho công cụ tùy chỉnh dùng cùng kiểm tra.

Lưu ý thiết kế:

- **Mặc định vẫn phẳng.** Không bật option thì inject chéo module vẫn hoạt động y như trước — không phá ứng dụng hay thư viện hiện có dựa vào provider dùng chung mà không khai báo `exports`.
- **Kiểm tra là bước lúc bootstrap, không phải sandbox runtime.** Container vẫn resolve mọi token đã đăng ký; chế độ strict bắt phụ thuộc chéo module ngoài ý muốn ngay khi compile module graph.
- Phần tử `exports` là **module** sẽ re-export các provider được export của module đó (bắc cầu); provider riêng tư (không export) không bao giờ trở nên hiển thị qua re-export.
- Provider của module toàn cục được đăng ký toàn ứng dụng, trước các module thường.
