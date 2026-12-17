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

`ModuleScanner` đăng ký tất cả provider/controller của mọi module vào cùng một container và **không** cô lập provider theo module — `exports` chủ yếu đánh dấu provider công khai (và phục vụ module toàn cục). Re-export cả module (`exports: [CommonModule]`) **không** được hỗ trợ; hãy export từng provider (`exports: [CommonService]`).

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

## Re-export Module

Scanner không hỗ trợ re-export module đã import; hãy export provider của nó:

```typescript
@Module({
  imports: [CommonModule],
  exports: [CommonService], // không phải exports: [CommonModule]
})
export class CoreModule {}
```

## Tham chiếu xuôi

Xử lý các phụ thuộc vòng tròn giữa các module trong `imports`:

```typescript
import { forwardRef } from '@galaxy-stack/orbit-core';

@Module({
  imports: [forwardRef(() => PostModule)],
})
export class UserModule {}
```

`forwardRef()` chỉ được `ModuleScanner` xử lý trong `imports`. Với phụ thuộc vòng tròn giữa các provider (constructor), container không hỗ trợ `forwardRef` — hãy tách logic hoặc dùng factory/setter để phá vòng.

## Toàn cục vs. Exports (giới hạn hiện tại)

- Đóng gói module (chỉ thấy provider qua exports) chưa được thực thi; mọi provider nằm chung một container phẳng.
- Phần tử `exports` là module bị bỏ qua (chỉ token provider mới có ý nghĩa).
- Provider của module toàn cục được đăng ký toàn ứng dụng, trước các module thường.
