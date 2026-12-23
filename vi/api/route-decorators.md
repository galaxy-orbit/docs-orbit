# Decorator Route

Decorator phương thức HTTP để định nghĩa route, cùng các decorator định dạng phản hồi. Tất cả được export từ `@galaxy-stack/orbit-core` và `@galaxy-stack/orbit-common`.

## Phương thức HTTP

```typescript
import { Controller, Get, Post, Put, Patch, Delete, Head, Options, All } from '@galaxy-stack/orbit-core';

@Controller('users')
export class UsersController {
  @Get()
  findAll() {}

  @Get(':id')
  findOne(@Param('id') id: string) {}

  @Post()
  create(@Body() data: CreateUserDto) {}

  @Put(':id')
  update(@Param('id') id: string, @Body() data: UpdateUserDto) {}

  @Patch(':id')
  partialUpdate(@Param('id') id: string, @Body() data: Partial<UpdateUserDto>) {}

  @Delete(':id')
  remove(@Param('id') id: string) {}

  @Head(':id')
  checkExists(@Param('id') id: string) {}

  @Options()
  options() {}

  @All('*')
  handleAll() {}
}
```

### Tùy chọn Path và Host

Mọi decorator phương thức HTTP nhận chuỗi path **hoặc** object tùy chọn `{ path?, host? }`. `host` giới hạn route đó theo header `Host` khớp (mẫu chính xác, `:param` hoặc wildcard `*`, bỏ port; `:param` khớp đúng một nhãn, nên dùng `*` để khớp nhiều nhãn); nó ghi đè `@Controller({ host })` cấp controller cho riêng route đó:

```typescript
@Controller('tenants')
export class TenantController {
  @Get({ path: 'stats', host: ':sub.example.com' })
  stats(@HostParam('sub') sub: string) {
    return { tenant: sub };
  }
}
```

Xem [Định tuyến theo Host](/vi/guide/controllers#host-based-routing) cho luật khớp và thứ tự ưu tiên.

## Tham số Route và Wildcard

Tham số đường dẫn dùng `:name` theo từng segment. Wildcard `*` chỉ được hỗ trợ ở **segment cuối** (`/files/*`); wildcard giữa chuỗi như `ab*cd` không khớp.

```typescript
@Get('users/:userId/posts/:postId')
getPost(
  @Param('userId') userId: string,
  @Param('postId') postId: string,
) {}

@Get('files/*')
getFile(@Param() params: Record<string, string>) {}
```

## @HttpCode

Đặt mã trạng thái thành công. Phản hồi lỗi (`status >= 400`) không bao giờ bị `@HttpCode` ghi đè.

```typescript
import { HttpCode } from '@galaxy-stack/orbit-core';

@Post()
@HttpCode(201)
create() {}

@Delete(':id')
@HttpCode(204)
remove() {}
```

## @Header

Thêm header phản hồi. Nhiều `@Header` cộng dồn.

```typescript
import { Header } from '@galaxy-stack/orbit-core';

@Get()
@Header('Cache-Control', 'max-age=3600')
@Header('X-Custom-Header', 'value')
findAll() {}
```

## @Redirect

Chuyển hướng đến URL khác. Được request handler thực thi (không chỉ ghi metadata):

- `@Redirect(url, status = 302)` với `url` khác rỗng: trả về status đó kèm header `Location`; body của handler bị bỏ qua; `@Header()` được giữ nguyên.
- `@Redirect()` (url rỗng): chuyển hướng động — handler trả chuỗi URL hoặc `{ url, statusCode }` (cũng chấp nhận `location`). Nếu không có URL, phản hồi là `500`.

```typescript
import { Redirect } from '@galaxy-stack/orbit-core';

@Get('old-path')
@Redirect('/new-path', 301)
redirect() {
  return { ignored: true };
}

@Get('dynamic')
@Redirect()
dynamicRedirect() {
  return { url: '/target', statusCode: 302 };
}
```

## @Render

Render template view qua hook `render` truyền vào `OrbitFactory.create(AppModule, { render })`.

```typescript
import { Render } from '@galaxy-stack/orbit-core';

const app = await BunFactory.create(AppModule, {
  render: async (template, data, request) => `<h1>${template}: ${data.title}</h1>`,
});

@Get()
@Render('index')
root() {
  return { title: 'Home' };
}
```

Chữ ký hook: `(template: string, data: any, request: Request) => string | Response | Promise<string | Response>`; kết quả được trả với `text/html; charset=utf-8` (hoặc `Response` trả về nguyên trạng). Không có hook `render`, route `@Render` trả `501` với `{ statusCode: 501, message: 'Render is not configured: ...', template }`. `@Header()` được giữ; `@HttpCode` không áp dụng cho phản hồi render.
