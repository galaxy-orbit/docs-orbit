# @galaxy-stack/orbit-validation

Xác thực dữ liệu đầu vào bằng schema Zod kèm decorator chuyển đổi.

**Phiên bản Zod:** hỗ trợ Zod 4 (hiện tại, `^4.6.6`) và Zod 3 (`^3.x`); peer tùy chọn là `^3.0.0 || ^4.6.6`. Cả `ValidationPipe` và `ZodValidationPipe` đọc `error.issues` (Zod 4) và fallback `error.errors` cũ, chỉ dựa vào `schema.safeParse`.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-validation
```

## ValidationPipe

`ValidationPipe` xác thực một giá trị theo schema Zod — lấy từ `options.schema` hoặc `metadata.metatype.schema` (do `createZodDto()` đặt). Gắn bằng `@UsePipes(...)` (controller/method) hoặc inline trên tham số; dùng `scope` khi dùng `@UsePipes` để chỉ xác thực đúng loại tham số:

```typescript
import { Controller, Post, UsePipes } from '@galaxy-stack/orbit-core';
import { ValidationPipe, createZodDto } from '@galaxy-stack/orbit-validation';
import { z } from 'zod';

const createUserSchema = z.object({
  name: z.string().min(2).max(50),
  email: z.string().email(),
});

export class CreateUserDto extends createZodDto(createUserSchema) {}

@Controller('users')
@UsePipes(new ValidationPipe({ scope: 'body' }))
export class UsersController {
  @Post()
  create(@Body() data: CreateUserDto) {
    return { data };
  }
}
```

`ValidationPipeOptions`: `schema?`, `scope?: ValidationScope | ValidationScope[]` (`'body' | 'query' | 'param' | 'custom'`), `transform?` (default `true`, returns `result.data`), `whitelist?`, `forbidNonWhitelisted?`, `disableErrorMessages?`, `errorHttpStatusCode?`, `exceptionFactory?` (`(errors: string[]) => any`). Lỗi xác thực ném `BadRequestException` (400). `ValidationPipe` trả nguyên mọi giá trị falsy (`undefined`, `null`, `''`, `0`) mà không xác thực, kể cả khi có schema; `ZodValidationPipe` chỉ bỏ qua `undefined` (nên `null`, `''`, `0` vẫn được xác thực và bị từ chối nếu schema không cho phép).

### Scope

Pipe gắn ở controller/method chạy cho mọi tham số; `scope` lọc theo loại tham số:

```typescript
// chỉ xác thực body, giữ nguyên @Param / @Query
@UsePipes(new ValidationPipe({ schema: createUserSchema, scope: 'body' }))
@Post()
create(@Body() body: any, @Query('dryRun') dryRun?: string) {}

// xác thực body và query
@UsePipes(new ZodValidationPipe(schema, ['body', 'query']))
```

### Zod DTOs

`createZodDto(schema)` trả về lớp có thuộc tính tĩnh `schema` mà `ValidationPipe` dùng; constructor của lớp cũng parse dữ liệu truyền vào. Khai báo kiểu tham số bằng lớp DTO (`@Body() dto: CreateUserDto`) để router core truyền `metatype` cho pipe — nhờ đó `{ scope: 'body' }` chọn được schema mà không cần `options.schema`.

```typescript
const createUserSchema = z.object({
  name: z.string().min(2).max(50),
  email: z.string().email(),
  age: z.number().int().positive().optional(),
});

export class CreateUserDto extends createZodDto(createUserSchema) {}
```

## ZodValidationPipe

Xác thực trực tiếp một tham số với schema — inline trên tham số hoặc qua `@UsePipes`:

```typescript
import { Body, Controller, Post, UsePipes } from '@galaxy-stack/orbit-core';
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';

const createUserSchema = z.object({ name: z.string().min(2) });
type CreateUserDto = z.infer<typeof createUserSchema>;

@Controller('users')
export class UsersController {
  @Post()
  @UsePipes(new ZodValidationPipe(createUserSchema, 'body'))
  create(@Body() data: CreateUserDto) {
    return this.usersService.create(data);
  }
}
```

`ZodValidationPipe(schema, scope?)` gọi `schema.safeParse(value)`, ném `BadRequestException` với các mục `path: message` khi lỗi, và trả `result.data`. Khi dùng `@UsePipes`, hãy truyền scope (`new ZodValidationPipe(schema, 'body')`) để bỏ qua tham số không phải body; muốn xác thực một trường inline dùng `@Body('field', new ZodValidationPipe(fieldSchema))`. Decorator tham số cũng hỗ trợ dạng viết tắt NestJS v12: `@Body(new ZodValidationPipe(schema))` (pipe đầu tiên, không cần tên trường), `@Body(pipe, ...pipes)` và `@Body({ pipes, schema })` — tùy chọn `schema` được lưu vào metadata tham số và được pipe xác thực đọc. Giá trị `undefined` đi qua nguyên vẹn.

## Decorator chuyển đổi

Gắn trên thuộc tính DTO; chạy bằng `applyTransforms(instance)`:

```typescript
import { Trim, ToLowerCase, ToInt, Transform, applyTransforms } from '@galaxy-stack/orbit-validation';

class SearchDto {
  @Trim()
  @ToLowerCase()
  query!: string;

  @ToInt()
  page!: number;

  @ToInt()
  limit!: number;

  @Transform((value) => String(value).split(','))
  tags!: string[];
}

const dto = applyTransforms(Object.assign(new SearchDto(), rawQuery));
```

Decorator có sẵn: `ToInt`, `ToFloat`, `ToBoolean`, `ToDate`, `ToLowerCase`, `ToUpperCase`, `Trim`, `ToArray`, `DefaultValue(value)`. `Transform(fn, options?)` nhận hàm `(value, obj) => any` theo vị trí, không phải object `{ value }`. (`ToNumber` được export từ `@galaxy-stack/orbit-core` / `@galaxy-stack/orbit-common`, không phải `orbit-validation`.)

## Pipe tích hợp

Các pipe parse kiểu Nest nằm trong `@galaxy-stack/orbit-core` (re-export từ `@galaxy-stack/orbit-common`). Dùng theo tham số (cần router core hỗ trợ `ParamMetadata.pipes`) hoặc qua `@UsePipes`; dạng `@UsePipes` với một tham số `@Query`/`@Param` duy nhất là dạng portable:

```typescript
import { ParseIntPipe, ParseBoolPipe, DefaultValuePipe } from '@galaxy-stack/orbit-core';

@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {
  return this.service.findById(id);
}

@Get()
findAll(
  @Query('active', new DefaultValuePipe(true), ParseBoolPipe) active: boolean,
) {
  return this.service.findAll({ active });
}
```

Pipe tích hợp khác: `ParseFloatPipe`, `ParseArrayPipe(separator?)`, `TrimPipe`, `ParseUUIDPipe(version?)`, `ParseEnumPipe(enum)`. Chúng ném `BadRequestException` (400) khi dữ liệu không hợp lệ. Khi dùng với `@UsePipes`, chúng chạy cho mọi tham số — nên dùng pipe cấp tham số cho việc parse từng trường, và dùng `@UsePipes` kèm `scope` với validation pipe khi handler có nhiều loại tham số.

## Thông báo lỗi tùy chỉnh

Thông báo đến từ chính schema Zod:

```typescript
const schema = z.object({
  email: z.string().email({ message: 'Please provide a valid email' }),
  password: z.string().min(8, { message: 'Password must be at least 8 characters' }),
});
```

## Xuất khẩu

```typescript
export {
  ValidationPipe,
  ZodValidationPipe,
  createZodDto,
  Transform,
  ToInt,
  ToFloat,
  ToBoolean,
  ToDate,
  ToLowerCase,
  ToUpperCase,
  Trim,
  ToArray,
  DefaultValue,
  applyTransforms,
  TRANSFORM_METADATA,
  type ValidationScope,
  type ValidationPipeOptions,
  type ZodSchema,
};
```
