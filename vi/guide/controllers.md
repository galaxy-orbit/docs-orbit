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

`@Controller(path | { path?, host?, version? })` và `@Get/@Post/@Put/@Patch/@Delete/@Head/@Options/@All(path | { path?, host? })` được export từ `@galaxy-stack/orbit-core` (và `@galaxy-stack/orbit-common`). Mẫu host giới hạn route theo header `Host` khớp; xem [Định tuyến theo Host](#host-based-routing).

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
> `OrbitResponse` được cấp cho route có enhancer (guard/pipe/interceptor/filter khai toàn cục, ở class hoặc method — inline pipe ở tham số tự nó không tính) kể cả khi không có `@Res()`, và cho handler khai `@Res()`; guard, interceptor và exception filter có thể ghi header qua `context.getResponse().setHeader(name, value)` và các header đó tới được response cuối (kể cả response lỗi). Route tĩnh không enhancer bỏ qua cả context lẫn response controller.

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

## Định tuyến theo Host {#host-based-routing}

Controller và từng route có thể được giới hạn theo mẫu host. Router khớp header `Host` (không phân biệt hoa thường, bỏ qua port) trước khi dispatch, và route không khớp sẽ rơi xuống candidate path kế tiếp — hoặc `404` khi không còn gì khớp.

```typescript
import { Controller, Get, HostParam } from '@galaxy-stack/orbit-core';

@Controller({ path: 'admin', host: 'admin.example.com' })
export class AdminController {
  @Get()
  dashboard() {
    return { area: 'admin' };
  }
}

@Controller('tenants')
export class TenantController {
  // Host cấp method thay thế host của controller cho riêng route này
  @Get({ path: 'stats', host: ':sub.example.com' })
  stats(@HostParam('sub') sub: string) {
    return { tenant: sub };
  }

  @Get({ path: 'public', host: '*.example.com' })
  publicInfo() {
    return { ok: true };
  }
}
```

Mẫu host (một chuỗi mẫu, hoặc mảng mẫu — mảng khớp khi **bất kỳ** mẫu nào khớp):

| Mẫu | Khớp |
|---|---|
| `admin.example.com` | Chỉ host chính xác |
| `:sub.example.com` | Đúng một nhãn trước hậu tố — `acme.example.com` khớp với `sub = 'acme'`; `a.b.example.com` **không** khớp |
| `*.example.com` | Mọi sub-domain của `example.com`, kể cả host nhiều nhãn (`a.b.example.com`) |

- **`@Controller({ host })`** áp cho mọi route của controller; **`@Get({ path, host })`** (và `@Post`/`@Put`/`@Patch`/`@Delete`/`@Head`/`@Options`/`@All`) chỉ áp cho route đó và **thay thế** host của controller cho route đó (route có host cấp method không truy cập được qua host của controller).
- Header `Host` được so không phân biệt hoa thường và **bỏ port**; request không có header `Host` sẽ fallback về hostname của URL.
- **`@HostParam()`** expose tham số host đã khớp: `@HostParam('sub')` trả nhãn `:sub` bắt được (vd. `acme` từ `acme.example.com`), `@HostParam('host')` / `@HostParam()` trả hostname đầy đủ, và `@HostParam('hostname')` trả giá trị header `Host` thô. Không có mẫu host thì fallback cũ vẫn áp dụng (`host` = hostname, `hostname` = header `Host` thô, tên khác = nhãn đầu tiên).
- Lọc host kết hợp với [API versioning](/vi/guide/versioning) và [global prefix](/vi/guide/versioning#global-prefix): request phải thỏa host, path, method và version trước khi handler chạy.
- **Khác biệt NestJS:** `:param` của Orbit khớp đúng một nhãn host (`[^.]+`), còn path-to-regexp của Nest cho phép dấu chấm trong `:param` (nên `:sub.example.com` ở Nest có thể bắt `a.b`). Dùng `*.example.com` cho khớp nhiều nhãn.

Xem [@HostParam](/vi/api/param-decorators#hostparam) và [Decorator Controller](/vi/api/controller-decorators#controller).
