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

### Dạng viết tắt của decorator (NestJS v12)

Decorator tham số nhận pipe trực tiếp, với cùng các dạng như NestJS v12:

```typescript
@Post()
create(
  @Body(new ZodValidationPipe(createUserSchema)) body: CreateUserDto,
  @Body('address', new ZodValidationPipe(addressSchema)) address: Address,
  @Query('page', new DefaultValuePipe('1'), ParseIntPipe) page: number,
) {}

// Object tùy chọn: pipes + schema mang trong metadata tham số
@Post('typed')
createTyped(@Body({ pipes: [], schema: createUserSchema }) body: CreateUserDto) {}
```

Đối số đầu được chuẩn hóa như NestJS: **object tùy chọn** (`{ pipes?, schema? }`) được coi là options; **chuỗi** (hoặc `undefined`/`null`) là tên trường/dữ liệu; **pipe class hoặc instance** được coi là pipe. `@Body(pipe, ...pipes)`, `@Query(pipe)`, `@Param(pipe)`, `@Headers(pipe)`, `@UploadedFile(pipe)` / `@UploadedFiles(pipe)` và `createParamDecorator` theo cùng luật. Tùy chọn `schema` (Standard Schema / object kiểu Zod có `safeParse`) được lưu thành `ParamMetadata.schema`: khi tham số không gắn pipe tường minh, Orbit tự chạy `ValidationPipe` cho nó (dữ liệu sai → 400); khi có pipe gắn kèm, pipe đó nhận `metadata.schema` và tự xác thực (không xác thực hai lần), và `options.schema` tường minh trên pipe vẫn thắng schema của decorator. `@Res({ passthrough: true })` vẫn được hỗ trợ song song với `@Res()` — cả hai đều inject `OrbitResponse`; trả giá trị sẽ serialize và gộp header đã buffer, còn trả `undefined` sẽ gửi response đã buffer (xem [@Res()](/vi/api/param-decorators#res-response)).

Bạn vẫn có thể viết dạng tường minh `(data, ...pipes)` (`@Body(undefined, pipe)` hoặc `@Body('address', pipe)`), và `@UsePipes` vẫn là cách xác thực mọi tham số của handler.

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
  "message": "email: Định dạng email không hợp lệ; age: Phải ít nhất 18 tuổi"
}
```

Pipeline mặc định serialize `HttpException` thành `{ statusCode, message }` — `exception.getResponse()`/`toJSON()` còn có thêm `error` (vd. `"Bad Request"`), exception filter tùy chỉnh có thể đưa vào; không có filter thì response chỉ gồm `statusCode` và `message`.

**Zod 4 và Zod 3:** `ValidationPipe` và `ZodValidationPipe` hoạt động với cả Zod 4 (hiện tại, `^4.6.6`) và Zod 3 (`^3.x`). Trích lỗi đọc `error.issues` và fallback về `error.errors` cũ; API schema duy nhất được dùng là `schema.safeParse`, nên schema Zod 4 (`z.object`, transform, refine và kiểu `z.infer`) xác thực không cần sửa. `@galaxy-stack/orbit-validation` khai báo `zod` là peer tùy chọn hỗ trợ `^3.0.0 || ^4.6.6` — cài major nào tùy dự án. Tùy biến lỗi qua `exceptionFactory: (errors: string[]) => new MyException(errors)` trên `ValidationPipe`.

## Pipe tích hợp khác

Core/common cung cấp `ParseIntPipe`, `ParseFloatPipe`, `ParseBoolPipe`, `ParseArrayPipe`, `ParseUUIDPipe`, `ParseEnumPipe`, `DefaultValuePipe`, `TrimPipe` — import từ `@galaxy-stack/orbit-core` hoặc `@galaxy-stack/orbit-common`. `ValidationPipe`, `ZodValidationPipe`, `createZodDto` được export từ `@galaxy-stack/orbit-validation` và re-export từ `@galaxy-stack/orbit-core`.

Xem [Pipe](/vi/guide/pipes) cho thứ tự thực thi pipe và [@galaxy-stack/orbit-validation](/vi/packages/validation).
