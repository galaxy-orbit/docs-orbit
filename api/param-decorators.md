# Parameter Decorators

Extract data from requests using parameter decorators. All are exported from `@galaxy-stack/orbit-common` and re-exported from `@galaxy-stack/orbit-core`.

## Request Data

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

`@Req()` and `@Request()` receive the raw Web `Request`. `@Ip()` returns the first `x-forwarded-for` address, or `'unknown'`. `@Query()` / `@Headers()` without a name return the whole object (`@Headers('name')` does a case-insensitive lookup); `@Query('key')` is `undefined` when absent — JavaScript default parameter values do not apply because the router always passes `undefined`. Use `new DefaultValuePipe(...)` or `??`.

## Inline Pipes

Parameter decorators accept pipe classes or instances — either after the field name or as the first argument (NestJS v12 shorthand). Pipes run left-to-right before the handler, after controller/method pipes:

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

**First-argument rules (NestJS v12):** an object `{ pipes?, schema? }` is an options bag; a string (or `undefined`/`null`) is the field name/data; a pipe class or instance is a pipe. Supported on `@Body`, `@Query`, `@Param`, `@Headers`, `@UploadedFile`, `@UploadedFiles` and `createParamDecorator` — e.g. `@Body('address', new ZodValidationPipe(addressSchema))` (field + pipe), `@Body(pipe, ...pipes)`, or `@Body({ pipes: [...], schema })` (schema stored in parameter metadata for validation pipes). A failing pipe throws `BadRequestException` (400).

## @Body

Extract the request body. JSON bodies are parsed when `Content-Type` contains `application/json`; `application/x-www-form-urlencoded` is parsed into an object; other content types are returned as text. `@Body('name')` extracts one property.

```typescript
@Post()
create(@Body() data: CreateUserDto) {}

@Patch()
update(@Body('name') name: string) {}
```

## @Param

Extract route parameters. `@Param()` returns every path parameter as a string map.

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

Extract request headers (case-insensitive names).

```typescript
@Get()
withAuth(@Headers('authorization') token: string) {}

@Get()
allHeaders(@Headers() headers: Record<string, string>) {}
```

## @HostParam

Resolve the request host or a host label (NestJS-style sub-domain routing). Uses the Web `Request` URL hostname (or the `Host` header):

```typescript
@Controller('admin')
export class AdminController {
  @Get()
  index(@HostParam('host') host: string, @HostParam('hostname') hostname: string, @HostParam() all: string) {
    return { host, hostname, all };
  }
}
```

- `@HostParam()` or `@HostParam('host')` → full hostname (for example `admin.example.com`)
- `@HostParam('hostname')` → raw `Host` header value (port included)
- `@HostParam('sub')` → matched host parameter when a host pattern is in effect (for example `acme` from `@Controller({ host: ':sub.example.com' })`); otherwise the first label of a multi-label host (`admin` from `admin.example.com`), or `undefined`
- `:param` host patterns capture exactly one label (`[^.]+`); `*.example.com` matches multi-label hosts. A request with no `Host` header falls back to the request URL hostname

With `@Controller({ host })` / `@Get({ path, host })`, the router enforces the host pattern and populates matched parameters for `@HostParam()` — see [Host-based routing](/guide/controllers#host-based-routing).

## @UploadedFile / @UploadedFiles

Multipart/form-data parsing is lazy — it only happens when a handler declares `@UploadedFile()` / `@UploadedFiles()` (or `@Body()` on a multipart request). Files are standard Web `File` objects.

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

`@UploadedFile(field?)` defaults to the `file` field; `@UploadedFiles(field?)` returns every uploaded file, or only those for the named field. Without a multipart body both resolve to `undefined` / `[]` without throwing. `FileInterceptor(field)` exists for NestJS parity and records the expected field name on the request.

## @Session

`@Session()` returns a per-request mutable object. If session middleware attached `request.session`, that object is used; otherwise Orbit keeps a per-`Request` session object in a `WeakMap`, so multiple `@Session()` parameters in one request share state and different requests get fresh state.

```typescript
@Get('cart')
cart(@Session() session: Record<string, any>) {
  session.items = session.items ?? [];
  return { items: session.items };
}
```

## @Res() / @Response()

`@Res()` injects an `OrbitResponse` controller (a lightweight Response-like helper), not a Node `ServerResponse`; `@Res({ passthrough: true })` is accepted for NestJS parity:

- `status(code)`, `header(name, value)` / `setHeader(name, value)`, `getHeader(name)`, `removeHeader(name)`
- `json(body)`, `send(body?)`, `end(body?)`, `redirect(url, status = 302)`

Returning a `Response` from the handler wins. If the handler returns a value, it is serialized as usual and buffered headers are merged into that response — a `res.status(...)` set inside the handler is **not** applied to a returned value (use `@HttpCode(...)` for a custom status, or return `res.json(...)`/`undefined` to send the buffered response with its status). If the handler returns `undefined`, the buffered `OrbitResponse` is sent (status, headers and body as set); if nothing was sent, the response is `204`. `@Res({ passthrough: true })` behaves the same way in Orbit — the flag is kept for NestJS compatibility (`res.status(201)` + `return undefined` sends 201; `res.status(201)` + `return data` sends 200 with the merged headers).

```typescript
import { Get, Res } from '@galaxy-stack/orbit-core';

@Get('custom')
custom(@Res() res: OrbitResponse) {
  res.status(201).header('x-custom', 'yes').json({ created: true });
}

@Get('empty')
empty(@Res() res: OrbitResponse) {
  // returns undefined without sending → 204
}
```

Import the type: `import type { OrbitResponse } from '@galaxy-stack/orbit-core';`.

## Custom Decorators

`createParamDecorator(factory)` creates a parameter decorator. The factory receives the data passed to the decorator (`@User()` → `undefined`, `@User('id')` → `'id'`) and an `ExecutionContext`, and may be async. Inline pipes are supported: `@User('id', ParseIntPipe)`.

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

`@CurrentUser()` from `@galaxy-stack/orbit-auth` is built with `createParamDecorator` and works the same way.

## Parameter Type Summary

| Decorator | Resolves to |
|---|---|
| `@Param(name?)` | path parameter(s) as strings |
| `@Query(name?)` | query parameter(s) as strings |
| `@Body(name?)` | parsed JSON / form object / text |
| `@Headers(name?)` | header value or all headers (lower-cased keys) |
| `@Req()` / `@Request()` | Web `Request` |
| `@Res()` / `@Response()` | `OrbitResponse` controller |
| `@Ip()` | client IP (first `x-forwarded-for`) or `'unknown'` |
| `@Session()` | per-request mutable session object |
| `@HostParam(name?)` | host / hostname / sub-domain label |
| `@UploadedFile(field?)` | `File` or `undefined` |
| `@UploadedFiles(field?)` | `File[]` |
| `createParamDecorator(fn)` | custom factory result |
