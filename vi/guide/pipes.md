# Pipe

Pipe chuyển đổi và xác thực dữ liệu đầu vào trước khi đến bộ xử lý route.

## Cách Orbit chạy pipe

`@UsePipes(...pipes)` gắn pipe vào controller hoặc phương thức. Với mọi tham số của handler khớp, Orbit chạy pipe theo thứ tự:

1. Pipe toàn cục: provider `APP_PIPE`, rồi instance `app.useGlobalPipes(...)`
2. Pipe controller (`@UsePipes` trên lớp)
3. Pipe phương thức (`@UsePipes` trên handler)
4. Pipe inline trên tham số (`@Param('id', ParseIntPipe)`, `@Query('page', new DefaultValuePipe('1'), ParseIntPipe)`)

Mỗi pipe nhận `(value, { type, data, metatype? })`; `transform` async được await. Vì `@UsePipes` chạy cho **mọi** tham số, hãy giới hạn scope (`scope: 'body' | 'query' | 'param' | 'custom'` hoặc mảng) với pipe xác thực khi handler trộn loại tham số.

```typescript
import { Controller, Get, Post, Param, Query, Body, UsePipes, ParseIntPipe, DefaultValuePipe } from '@galaxy-stack/orbit-core';
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';

@Controller('users')
export class UserController {
  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return { id };
  }

  @Get()
  @UsePipes(new DefaultValuePipe('1'), ParseIntPipe)
  findAll(@Query('page') page: number) {
    return { page };
  }

  @Post()
  @UsePipes(new ZodValidationPipe(CreateUserSchema, 'body'))
  create(@Body() body: CreateUserDto) {
    return this.usersService.create(body);
  }
}
```

## Pipe tích hợp

`ParseIntPipe`, `ParseFloatPipe`, `ParseBoolPipe`, `ParseArrayPipe`, `DefaultValuePipe`, `TrimPipe`, `ParseUUIDPipe` và `ParseEnumPipe` được export từ `@galaxy-stack/orbit-core` và `@galaxy-stack/orbit-common`. Giá trị không hợp lệ ném `BadRequestException` (400).

```typescript
@Get()
findAll(
  @Query('page', new DefaultValuePipe('1'), ParseIntPipe) page: number,
  @Query('active', ParseBoolPipe) active: boolean,
  @Query('ids', ParseArrayPipe) ids: string[],
) {
  return { page, active, ids };
}
```

- `DefaultValuePipe(defaultValue)` thay `undefined`/`null` bằng giá trị mặc định
- `ParseArrayPipe(separator = ',')` tách chuỗi thành mảng đã trim
- `ParseEnumPipe(enumObject)` kiểm tra giá trị thuộc enum
- `ParseUUIDPipe(version?)` kiểm tra UUID (tùy chọn phiên bản cụ thể)
- `ParseBoolPipe` chấp nhận `'true' | 'false'` (và giá trị boolean)
- `TrimPipe` cắt khoảng trắng

Pipe inline nhận class hoặc instance: `@Param('id', ParseIntPipe)`, `@Query('page', new DefaultValuePipe('1'), ParseIntPipe)`. Dạng viết tắt NestJS v12 cũng được hỗ trợ: `@Query(ParseIntPipe)` (không cần tên trường), `@Body(new ZodValidationPipe(schema))`, và `@Body({ pipes: [...], schema })` — xem [Dạng viết tắt decorator](/vi/guide/validation#dang-viet-tat-cua-decorator-nestjs-v12) và [Decorator Tham số](/vi/api/param-decorators#pipe-inline).

## Pipe xác thực với Zod

```typescript
import { z } from 'zod';
import { Controller, Post, Body, UsePipes } from '@galaxy-stack/orbit-core';
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';

const CreateUserSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email(),
  age: z.number().min(18).optional(),
});

type CreateUserDto = z.infer<typeof CreateUserSchema>;

@Controller('users')
export class UserController {
  @Post()
  @UsePipes(new ZodValidationPipe(CreateUserSchema, 'body'))
  create(@Body() dto: CreateUserDto) {
    return dto;
  }
}
```

`ZodValidationPipe(schema, scope?)` parse một giá trị bằng `schema.safeParse` và ném `BadRequestException` với các mục `path: message` khi lỗi. `ValidationPipe({ schema, scope, transform, ... })` là biến thể nhận object tùy chọn (xem [Xác thực](/vi/guide/validation)). Schema cũng có thể đặt static `schema` trên lớp `createZodDto()` — dạng lớp này phụ thuộc việc router truyền `metatype` của tham số cho pipe, nên cho đến khi được nối, hãy truyền `options.schema` tường minh.

## Pipe tùy chỉnh

```typescript
import { Injectable, BadRequestException, type PipeTransform, type ArgumentMetadata } from '@galaxy-stack/orbit-core';

@Injectable()
export class CustomUuidPipe implements PipeTransform<string, string> {
  transform(value: string, metadata: ArgumentMetadata): string {
    if (metadata.type !== 'param') return value;
    const uuidRegex = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;

    if (!uuidRegex.test(value)) {
      throw new BadRequestException('Định dạng UUID không hợp lệ');
    }

    return value;
  }
}

// Sử dụng
@Get(':id')
findOne(@Param('id', CustomUuidPipe) id: string) {
  return { id };
}
```

## Pipe bất đồng bộ

`transform` có thể trả Promise; pipeline await từng pipe:

```typescript
@Injectable()
export class UserExistsPipe implements PipeTransform {
  constructor(private userService: UserService) {}

  async transform(value: string, metadata: ArgumentMetadata): Promise<User> {
    if (metadata.type !== 'param') return value as any;
    const user = await this.userService.findOne(value);

    if (!user) {
      throw new NotFoundException(`Người dùng ${value} không tồn tại`);
    }

    return user;
  }
}

@Get(':id')
findOne(@Param('id', UserExistsPipe) user: User) {
  return user;
}
```

## Pipe toàn cục

Hai cách tương thích NestJS:

```typescript
// 1. Provider APP_PIPE (thu thập từ mọi module; class/useValue/useFactory/useExisting)
import { Module, APP_PIPE } from '@galaxy-stack/orbit-core';

@Module({
  providers: [
    { provide: APP_PIPE, useValue: new ValidationPipe({ scope: 'body' }) },
  ],
})
export class AppModule {}

// 2. Gọi trực tiếp trên ứng dụng
const app = await BunFactory.create(AppModule);
app.useGlobalPipes(new ValidationPipe({ scope: 'body' }));
await app.listen(3000);
```

Pipe toàn cục chạy trước pipe controller/phương thức/inline và được resolve qua DI mỗi yêu cầu. `app.getGlobalEnhancers()` trả các token/instance đã đăng ký.

## Ngữ cảnh Pipe

`ArgumentMetadata`: `{ type: 'body' | 'query' | 'param' | 'custom', data?: string, metatype?: Type }`. Router cung cấp `type`, `data` và `metatype` (bắt từ `design:paramtypes` lúc gắn decorator), nhờ đó `ValidationPipe` tìm được `schema` tĩnh của lớp DTO.

```typescript
@Injectable()
export class ContextAwarePipe implements PipeTransform {
  transform(value: any, metadata: ArgumentMetadata): any {
    console.log('Loại:', metadata.type); // 'body' | 'query' | 'param' | 'custom'
    console.log('Dữ liệu:', metadata.data); // tên trường
    return value;
  }
}
```

## Kết hợp Pipe

Pipe chạy theo thứ tự khai báo; đầu ra pipe trước là đầu vào pipe sau:

```typescript
@Get()
findAll(
  @Query('page', new DefaultValuePipe('1'), ParseIntPipe) page: number,
) {
  // DefaultValuePipe đặt '1' nếu thiếu; ParseIntPipe chuyển thành số
  return { page };
}
```

```typescript
@Get()
@UsePipes(new DefaultValuePipe('1'), ParseIntPipe)
findAll(@Query('page') page: number) {
  return { page };
}
```
