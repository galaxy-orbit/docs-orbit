# Controller

Controller xử lý các yêu cầu đến và trả về phản hồi cho client.

## Controller cơ bản

```typescript
import { Controller, Get, Post, Put, Delete, Param, Body, Query } from '@galaxy-stack/orbit-core';

@Controller('users')
export class UserController {
  @Get()
  findAll() {
    return { users: [] };
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return { id };
  }

  @Post()
  create(@Body() body: CreateUserDto) {
    return { created: body };
  }

  @Put(':id')
  update(@Param('id') id: string, @Body() body: UpdateUserDto) {
    return { updated: id, data: body };
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return { deleted: id };
  }
}
```

`@Controller(path | { path?, host? })` và `@Get/@Post/@Put/@Patch/@Delete/@Head/@Options/@All(path?)` được export từ `@galaxy-stack/orbit-core` (và `@galaxy-stack/orbit-common`).

## Tham số Route

### Tham số đường dẫn

```typescript
@Get(':id')
findOne(@Param('id') id: string) {
  return { id };
}

@Get(':category/:id')
findByCategory(
  @Param('category') category: string,
  @Param('id') id: string
) {
  return { category, id };
}
```

### Tham số truy vấn

`@Query('page')` trả chuỗi, hoặc `undefined` khi không có trên URL. Giá trị mặc định của tham số TS **không** được áp dụng vì router luôn truyền `undefined` — hãy dùng `new DefaultValuePipe('1')` hoặc `?? '1'`:

```typescript
import { DefaultValuePipe, ParseIntPipe, UsePipes } from '@galaxy-stack/orbit-core';

@Get()
@UsePipes(new DefaultValuePipe('1'), ParseIntPipe)
findAll(@Query('page') page: number) {
  return { page };
}

@Get('all')
listAll(@Query() allQueries: Record<string, string>) {
  return allQueries;
}
```

`@Query()` / `@Headers()` không có tên trả về toàn bộ object; `@Body()` không tên trả về body đã parse JSON (hoặc form/text).

### Nội dung yêu cầu

```typescript
@Post()
create(@Body() body: CreateUserDto) {
  return body;
}

@Post('partial')
createPartial(@Body('name') name: string) {
  return { name };
}
```

## Yêu cầu & Phản hồi

`@Req()` / `@Request()` nhận `Request` Web gốc; `@Ip()` trả địa chỉ đầu tiên trong `x-forwarded-for` (hoặc `'unknown'`). `@Res()` inject controller `OrbitResponse` (`status()`, `header()`, `json()`, `send()`, `redirect()`) — không phải `ServerResponse` của Node. Handler trả `Response` trực tiếp sẽ thắng; trả giá trị sẽ serialize bình thường; trả `undefined` sẽ gửi `OrbitResponse` đã buffer (hoặc `204` nếu chưa gửi gì).

```typescript
import { Controller, Get, Res, type OrbitResponse } from '@galaxy-stack/orbit-core';

@Controller('users')
export class UsersController {
  @Get('custom')
  custom(@Req() request: Request) {
    return new Response(JSON.stringify({ url: request.url }), {
      status: 200,
      headers: { 'Content-Type': 'application/json' },
    });
  }

  @Get('via-res')
  viaRes(@Res() res: OrbitResponse) {
    res.status(201).header('x-custom', 'yes').json({ created: true });
  }
}
```

> Lưu ý: handler chỉ có tham số `@Param`/`@Req`/`@Res` đi theo fast-path đồng bộ, nhưng vẫn nhận `OrbitResponse` hoạt động bình thường (status/header/body đã buffer được gửi khi handler trả `undefined`).
>
> Một `OrbitResponse` theo từng request được tạo kể cả khi không có `@Res()`; guard, interceptor và exception filter có thể ghi header qua `context.getResponse().setHeader(name, value)` và các header đó tới được response cuối (kể cả response lỗi).

## Header

`@Headers('authorization')` tra theo tên header không phân biệt hoa thường; `@Header(name, value)` thêm header vào response:

```typescript
@Get()
getWithHeaders(@Headers('authorization') auth: string) {
  return { auth };
}

@Get('cached')
@Header('Cache-Control', 'max-age=3600')
cachedResponse() {
  return { data: 'cached' };
}
```

## Mã trạng thái

`@HttpCode(201)` ghi đè status thành công; không bao giờ ghi đè phản hồi lỗi (`status >= 400`):

```typescript
@Post()
@HttpCode(201)
create(@Body() body: CreateUserDto) {
  return body;
}
```

## Chuyển hướng

`@Redirect(url, statusCode?)` được request handler thực thi:

- `@Redirect('/new-path', 301)` → trả `301` kèm `Location: /new-path`; body handler bị bỏ qua và `@Header()` được giữ.
- `@Redirect()` (không URL) → handler trả chuỗi URL hoặc `{ url, statusCode }` (cũng chấp nhận `location`); thiếu URL trả `500`.

```typescript
@Get('old-path')
@Redirect('/new-path', 301)
redirectToNew() {
  return {}; // body bị bỏ qua
}

@Get('dynamic')
@Redirect()
dynamicRedirect() {
  return { url: '/target', statusCode: 302 };
}
```

`@Render(template)` render qua tùy chọn `render` của `OrbitFactory.create(AppModule, { render })`; không có hook sẽ trả `501` JSON. Xem [Decorator Route](/vi/api/route-decorators#render).

## Ký tự đại diện

Orbit chỉ hỗ trợ wildcard ở cuối đường dẫn (segment `*`) và tham số `:name` theo từng segment; wildcard giữa chuỗi như `ab*cd` không khớp:

```typescript
@Get('files/*')
listFiles(@Param() params: Record<string, string>) {
  return { params };
}
```

## Định tuyến sub-domain

`@Controller({ host: 'admin.example.com' })` lưu metadata host (`Reflector.getControllerHost`), nhưng `OrbitFactory`/router hiện chưa lọc route theo header `Host` — mọi route vẫn được phục vụ trên mọi host. Hãy dùng `@HostParam()` để đọc host, hoặc kiểm tra `request.headers.get('host')` trong guard/middleware nếu cần giới hạn.
