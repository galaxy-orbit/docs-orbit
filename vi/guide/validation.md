# Xác thực

Xác thực yêu cầu với `@galaxy-stack/orbit-validation` sử dụng schema Zod (các pipe xác thực cũng được re-export từ `@galaxy-stack/orbit-core`).

## ValidationPipe

`ValidationPipe` và `ZodValidationPipe` chạy qua `@UsePipes(...)` trên controller/phương thức, inline trên tham số (`@Query('page', new DefaultValuePipe('1'), ParseIntPipe)`), hoặc toàn cục qua `APP_PIPE` / `app.useGlobalPipes(...)`:

```typescript
import { Controller, Post, Body, UsePipes } from '@galaxy-stack/orbit-core';
import { ValidationPipe, createZodDto } from '@galaxy-stack/orbit-validation';
import { z } from 'zod';

const createUserSchema = z.object({
  name: z.string().min(2).max(50),
  email: z.string().email(),
  age: z.number().int().min(18).optional(),
});

export class CreateUserDto extends createZodDto(createUserSchema) {}

@Controller('users')
@UsePipes(new ValidationPipe({ schema: createUserSchema, transform: true, scope: 'body' }))
export class UsersController {
  @Post()
  createUser(@Body() data: CreateUserDto) {
    return this.usersService.create(data);
  }
}
```

`@UsePipes()` chạy pipe cho **mọi** tham số của phương thức; `ValidationPipe`/`ZodValidationPipe` nhận `scope` (`'body' | 'query' | 'param' | 'custom'` hoặc mảng) để giới hạn loại tham số được xác thực — hữu ích khi handler có cả `@Param('id')` và `@Body()`. `ValidationPipeOptions`: `schema?`, `scope?`, `transform?` (mặc định `true`, trả dữ liệu đã parse), `disableErrorMessages?`, `exceptionFactory?: (errors: string[]) => any`. `whitelist`, `forbidNonWhitelisted` và `errorHttpStatusCode` được chấp nhận để tương thích NestJS nhưng chưa được thực thi; lỗi luôn ném `BadRequestException` (400) trừ khi `exceptionFactory` trả lỗi khác.

> **Dạng lớp DTO:** `ValidationPipe` dùng `metadata.metatype.schema` khi không có `options.schema`. Router điền `metatype` từ `design:paramtypes`, nên khai báo tham số với lớp `createZodDto()` (`@Body() data: CreateUserDto`) sẽ được xác thực mà không cần `options.schema`. Hãy bật `emitDecoratorMetadata` và import lớp DTO dạng value (không dùng `import type`), nếu không `metatype` là `Object` và không có xác thực nào chạy.

## Xác thực Schema Zod

`ZodValidationPipe(schema, scope?)` xác thực đúng một giá trị:

```typescript
import { z } from 'zod';
import { Controller, Post, Body, UsePipes } from '@galaxy-stack/orbit-core';
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';

const createUserSchema = z.object({
  name: z.string().min(2).max(50),
  email: z.string().email(),
  age: z.number().int().min(18).optional(),
  role: z.enum(['user', 'admin']).default('user'),
});

type CreateUserDto = z.infer<typeof createUserSchema>;

@Controller('users')
export class UsersController {
  @Post()
  @UsePipes(new ZodValidationPipe(createUserSchema, 'body'))
  createUser(@Body() data: CreateUserDto) {
    return this.usersService.create(data);
  }
}
```

`ZodValidationPipe` bỏ qua `value === undefined` và với giá trị khác chạy `schema.safeParse(value)`, trả `result.data`. Dùng inline khi chỉ muốn xác thực một tham số:

```typescript
@Post()
createUser(@Body('address', new ZodValidationPipe(addressSchema)) address: Address) {
  return address;
}
```

Decorator tham số nhận `(data?, ...pipes)` — đối số đầu là tên trường (hoặc dữ liệu tùy chỉnh), nên không hỗ trợ chỉ truyền pipe; luôn truyền tên trường trước (`@Body('address', pipe)`) hoặc dùng `@UsePipes`.

## Xác thực toàn cục

```typescript
import { Module, APP_PIPE } from '@galaxy-stack/orbit-core';
import { ValidationPipe } from '@galaxy-stack/orbit-validation';

@Module({
  providers: [
    { provide: APP_PIPE, useValue: new ValidationPipe({ scope: 'body' }) },
  ],
})
export class AppModule {}

// Hoặc gọi trực tiếp:
const app = await BunFactory.create(AppModule);
app.useGlobalPipes(new ValidationPipe({ scope: 'body' }));
```

Pipe toàn cục chạy trước pipe controller, phương thức và inline cho mọi handler.

## Decorator biến đổi

`Transform(fn, options?)` nhận hàm biến đổi **theo vị trí** (không phải object `({ value })`), và các decorator tiện ích `Trim`, `ToLowerCase`, `ToUpperCase`, `ToInt`, `ToFloat`, `ToBoolean`, `ToDate`, `ToArray`, `DefaultValue` (`ToNumber` nằm ở `orbit-core`/`orbit-common`, không phải `orbit-validation`):

```typescript
import { Transform, Trim, ToLowerCase, ToInt } from '@galaxy-stack/orbit-validation';

class SearchDto {
  @Trim()
  @ToLowerCase()
  query: string;

  @ToInt()
  page: number;

  @Transform((value) => String(value).split(','))
  tags: string[];
}
```

Các decorator chỉ ghi metadata `TRANSFORM_METADATA`; gọi `applyTransforms(instance)` (hoặc pipe/hook của bạn) để chạy chúng trên instance. `ValidationPipe` không tự áp dụng các biến đổi thuộc tính này.

## Trình xác thực tùy chỉnh

```typescript
const passwordSchema = z.string()
  .min(8)
  .regex(/[A-Z]/, 'Phải chứa chữ hoa')
  .regex(/[a-z]/, 'Phải chứa chữ thường')
  .regex(/[0-9]/, 'Phải chứa số');

const registrationSchema = z.object({
  email: z.string().email(),
  password: passwordSchema,
  confirmPassword: z.string(),
}).refine(data => data.password === data.confirmPassword, {
  message: 'Mật khẩu phải khớp',
  path: ['confirmPassword'],
});

@UsePipes(new ZodValidationPipe(registrationSchema, 'body'))
@Post('register')
register(@Body() data: z.infer<typeof registrationSchema>) {
  return this.usersService.register(data);
}
```

## Phản hồi lỗi

Khi xác thực thất bại, `ValidationPipe` ném `BadRequestException` (400) với message gộp các lỗi dạng `path: message` (`ZodValidationPipe` thêm tiền tố `Validation failed: `):

```json
{
  "statusCode": 400,
  "message": "email: Định dạng email không hợp lệ; age: Phải ít nhất 18 tuổi",
  "error": "BadRequest"
}
```

Hỗ trợ cả Zod v4 (`error.issues`) và Zod v3 (`error.errors`). Có thể tùy biến bằng `exceptionFactory: (errors: string[]) => new MyException(errors)` trong `ValidationPipe`.

## Pipe tích hợp khác

Core/common cung cấp `ParseIntPipe`, `ParseFloatPipe`, `ParseBoolPipe`, `ParseArrayPipe`, `ParseUUIDPipe`, `ParseEnumPipe`, `DefaultValuePipe`, `TrimPipe` — import từ `@galaxy-stack/orbit-core` hoặc `@galaxy-stack/orbit-common`. `ValidationPipe`, `ZodValidationPipe`, `createZodDto` được export từ `@galaxy-stack/orbit-validation` và re-export từ `@galaxy-stack/orbit-core`.

Xem [Pipe](/vi/guide/pipes) cho thứ tự thực thi pipe và [@galaxy-stack/orbit-validation](/vi/packages/validation).
