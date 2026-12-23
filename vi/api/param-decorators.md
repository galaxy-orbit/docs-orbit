# Decorator Tham số

Trích xuất dữ liệu từ yêu cầu bằng decorator tham số. Tất cả được export từ `@galaxy-stack/orbit-common` và re-export từ `@galaxy-stack/orbit-core`.

## Dữ liệu Yêu cầu

```typescript
import {
  Body, Query, Param, Headers, Req, Res,
  Ip, Session, HostParam, UploadedFile, UploadedFiles,
} from '@galaxy-stack/orbit-core';

@Controller('users')
export class UsersController {
  @Get(':id')
  findOne(
    @Param('id') id: string,
    @Param() params: { id: string },
  ) {}

  @Get()
  findAll(
    @Query('page') page: string,
    @Query() query: { page: string; limit: string },
  ) {}

  @Post()
  create(
    @Body() body: CreateUserDto,
    @Body('name') name: string,
  ) {}

  @Get()
  withHeaders(
    @Headers('authorization') auth: string,
    @Headers() headers: Record<string, string>,
  ) {}

  @Get()
  withRequest(@Req() request: Request) {}

  @Get()
  withIp(@Ip() ip: string) {}
}
```

`@Req()` và `@Request()` nhận Web `Request` gốc. `@Ip()` trả địa chỉ đầu tiên trong `x-forwarded-for`, hoặc `'unknown'`. `@Query()` / `@Headers()` không tên trả toàn bộ object (`@Headers('name')` tra không phân biệt hoa thường); `@Query('key')` là `undefined` khi thiếu — giá trị mặc định của tham số JS không được áp dụng vì router luôn truyền `undefined`. Hãy dùng `new DefaultValuePipe(...)` hoặc `??`.

## Pipe inline

Decorator tham số nhận pipe class/instance — sau tên trường hoặc ngay đối số đầu (viết tắt NestJS v12). Pipe chạy từ trái sang phải trước handler, sau pipe của controller/phương thức:

```typescript
import { Get, Post, Query, Param, Body, ParseIntPipe, DefaultValuePipe } from '@galaxy-stack/orbit-core';

@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {}

@Get()
paginate(
  @Query('page', new DefaultValuePipe('1'), ParseIntPipe) page: number,
  @Query('limit', new DefaultValuePipe('10'), ParseIntPipe) limit: number,
) {}

@Post()
create(@Body(new ZodValidationPipe(createUserSchema)) body: CreateUserDto) {}
```

**Luật đối số đầu (NestJS v12):** object `{ pipes?, schema? }` là túi options; chuỗi (hoặc `undefined`/`null`) là tên trường/dữ liệu; pipe class hoặc instance là pipe. Hỗ trợ trên `@Body`, `@Query`, `@Param`, `@Headers`, `@UploadedFile`, `@UploadedFiles` và `createParamDecorator` — vd. `@Body('address', new ZodValidationPipe(addressSchema))` (trường + pipe), `@Body(pipe, ...pipes)`, hoặc `@Body({ pipes: [...], schema })` (schema lưu vào metadata tham số cho pipe xác thực). Pipe thất bại ném `BadRequestException` (400).

## @Body

Trích nội dung yêu cầu. Body JSON được parse khi `Content-Type` chứa `application/json`; `application/x-www-form-urlencoded` được parse thành object; kiểu nội dung khác trả về text. `@Body('name')` trích một thuộc tính.

```typescript
@Post()
create(@Body() data: CreateUserDto) {}

@Patch()
update(@Body('name') name: string) {}
```

## @Param

Trích tham số route. `@Param()` trả toàn bộ tham số đường dẫn dạng map chuỗi.

```typescript
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {}

@Get(':userId/posts/:postId')
getPost(
  @Param('userId') userId: string,
  @Param('postId') postId: string,
) {}
```

## @Headers

Trích header yêu cầu (tên không phân biệt hoa thường).

```typescript
@Get()
withAuth(@Headers('authorization') token: string) {}

@Get()
allHeaders(@Headers() headers: Record<string, string>) {}
```

## @HostParam

Lấy host của yêu cầu hoặc nhãn sub-domain (định tuyến theo sub-domain kiểu NestJS). Dùng hostname của URL Web `Request` (hoặc header `Host`):

```typescript
@Controller('admin')
export class AdminController {
  @Get()
  index(@HostParam('host') host: string, @HostParam('hostname') hostname: string, @HostParam() all: string) {
    return { host, hostname, all };
  }
}
```

- `@HostParam()` hoặc `@HostParam('host')` → hostname đầy đủ (ví dụ `admin.example.com`)
- `@HostParam('hostname')` → giá trị header `Host` thô (gồm cả port)
- `@HostParam('sub')` → tham số host đã khớp khi có mẫu host (ví dụ `acme` từ `@Controller({ host: ':sub.example.com' })`); nếu không, nhãn đầu tiên của host nhiều nhãn (`admin` từ `admin.example.com`), hoặc `undefined`
- Mẫu host `:param` bắt đúng một nhãn (`[^.]+`); `*.example.com` khớp host nhiều nhãn. Request không có header `Host` fallback về hostname của URL

Với `@Controller({ host })` / `@Get({ path, host })`, router thực thi mẫu host và điền tham số đã khớp cho `@HostParam()` — xem [Định tuyến theo Host](/vi/guide/controllers#host-based-routing).

## @UploadedFile / @UploadedFiles

Parse multipart/form-data một cách lười — chỉ xảy ra khi handler khai báo `@UploadedFile()` / `@UploadedFiles()` (hoặc `@Body()` trên yêu cầu multipart). File là đối tượng `File` chuẩn của Web.

```typescript
import { Post, UploadedFile, UploadedFiles, FileInterceptor, UseInterceptors } from '@galaxy-stack/orbit-core';

@Post('upload')
@UseInterceptors(FileInterceptor('avatar'))
upload(@UploadedFile('avatar') avatar: File) {
  return { name: avatar.name, size: avatar.size };
}

@Post('uploads')
uploadMany(@UploadedFiles('docs') docs: File[], @UploadedFiles() all: File[]) {
  return { docs: docs.map((f) => f.name), total: all.length };
}
```

`@UploadedFile(field?)` mặc định trường `file`; `@UploadedFiles(field?)` trả mọi file đã tải lên, hoặc chỉ file của trường được chỉ định. Không có body multipart, cả hai trả `undefined` / `[]` mà không ném lỗi. `FileInterceptor(field)` tồn tại để tương thích API NestJS và ghi lại tên trường mong đợi trên request.

## @Session

`@Session()` trả một object có thể thay đổi theo từng yêu cầu. Nếu middleware session đã gắn `request.session`, object đó được dùng; ngược lại Orbit giữ session theo từng `Request` trong `WeakMap`, nên nhiều tham số `@Session()` trong một yêu cầu chia sẻ trạng thái và yêu cầu khác nhận trạng thái mới.

```typescript
@Get('cart')
cart(@Session() session: Record<string, any>) {
  session.items = session.items ?? [];
  return { items: session.items };
}
```

## @Res() / @Response()

`@Res()` inject controller `OrbitResponse` (trợ giúp nhẹ giống Response, không phải `ServerResponse` của Node); `@Res({ passthrough: true })` được chấp nhận để tương thích NestJS:

- `status(code)`, `header(name, value)` / `setHeader(name, value)`, `getHeader(name)`, `removeHeader(name)`
- `json(body)`, `send(body?)`, `end(body?)`, `redirect(url, status = 302)`

Handler trả `Response` trực tiếp sẽ thắng. Nếu handler trả một giá trị, giá trị đó được serialize như bình thường và header đã buffer được gộp vào response đó — `res.status(...)` đặt trong handler **không** được áp cho giá trị trả về (dùng `@HttpCode(...)` cho status tùy chỉnh, hoặc trả `res.json(...)`/`undefined` để gửi response đã buffer kèm status). Nếu handler trả `undefined`, `OrbitResponse` đã buffer được gửi đi (status, header và body như đã đặt); nếu chưa gửi gì, phản hồi là `204`. `@Res({ passthrough: true })` hành xử y hệt trong Orbit — cờ này được giữ để tương thích NestJS (`res.status(201)` + `return undefined` gửi 201; `res.status(201)` + `return data` gửi 200 với header đã gộp).

```typescript
import { Get, Res } from '@galaxy-stack/orbit-core';

@Get('custom')
custom(@Res() res: OrbitResponse) {
  res.status(201).header('x-custom', 'yes').json({ created: true });
}

@Get('empty')
empty(@Res() res: OrbitResponse) {
  // trả undefined mà không gửi gì → 204
}
```

Import kiểu: `import type { OrbitResponse } from '@galaxy-stack/orbit-core';`.

## Decorator Tùy chỉnh

`createParamDecorator(factory)` tạo decorator tham số. Factory nhận dữ liệu truyền cho decorator (`@User()` → `undefined`, `@User('id')` → `'id'`) và `ExecutionContext`, có thể là async. Pipe inline được hỗ trợ: `@User('id', ParseIntPipe)`.

```typescript
import { createParamDecorator, type ExecutionContext } from '@galaxy-stack/orbit-core';

export const User = createParamDecorator(
  (data: string | undefined, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest<{ user?: Record<string, any> }>();
    const user = request.user;
    return data ? user?.[data] : user;
  },
);

@Get('profile')
getProfile(@User() user: UserEntity) {}

@Get('profile/id')
getUserId(@User('id', ParseIntPipe) userId: number) {}
```

`@CurrentUser()` của `@galaxy-stack/orbit-auth` được dựng bằng `createParamDecorator` và hoạt động tương tự.

## Tóm tắt kiểu tham số

| Decorator | Kết quả |
|---|---|
| `@Param(name?)` | tham số đường dẫn dạng chuỗi |
| `@Query(name?)` | tham số truy vấn dạng chuỗi |
| `@Body(name?)` | object JSON / form đã parse hoặc text |
| `@Headers(name?)` | giá trị header hoặc toàn bộ header (khoá chữ thường) |
| `@Req()` / `@Request()` | Web `Request` |
| `@Res()` / `@Response()` | controller `OrbitResponse` |
| `@Ip()` | IP client (đầu tiên trong `x-forwarded-for`) hoặc `'unknown'` |
| `@Session()` | object session thay đổi được theo yêu cầu |
| `@HostParam(name?)` | host / hostname / nhãn sub-domain |
| `@UploadedFile(field?)` | `File` hoặc `undefined` |
| `@UploadedFiles(field?)` | `File[]` |
| `createParamDecorator(fn)` | kết quả factory tùy chỉnh |
