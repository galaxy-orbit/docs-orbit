# Route Decorators

HTTP method decorators for defining routes, plus response-shaping decorators. All are exported from `@galaxy-stack/orbit-core` and `@galaxy-stack/orbit-common`.

## HTTP Methods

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

### Path and Host Options

Every HTTP method decorator accepts a string path **or** an options object `{ path?, host? }`. `host` restricts that route to matching `Host` headers (exact, `:param` or `*` wildcard patterns, port ignored; `:param` matches exactly one label, so use `*` for multi-label matches); it overrides a controller-level `@Controller({ host })` for that route:

```typescript
@Controller('tenants')
export class TenantController {
  @Get({ path: 'stats', host: ':sub.example.com' })
  stats(@HostParam('sub') sub: string) {
    return { tenant: sub };
  }
}
```

See [Host-based routing](/guide/controllers#host-based-routing) for the matching rules and precedence.

## Route Parameters and Wildcards

Path parameters use `:name` per segment. A wildcard `*` is supported as the **last** segment only (`/files/*`); mid-segment wildcards such as `ab*cd` are not matched.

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

Set the success status code. Error responses (`status >= 400`) are never overwritten by `@HttpCode`.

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

Add response headers. Multiple `@Header` decorators accumulate.

```typescript
import { Header } from '@galaxy-stack/orbit-core';

@Get()
@Header('Cache-Control', 'max-age=3600')
@Header('X-Custom-Header', 'value')
findAll() {}
```

## @Redirect

Redirect to another URL. Implemented by the request handler (not just metadata):

- `@Redirect(url, status = 302)` with a non-empty `url`: responds with that status and a `Location` header; the handler body is ignored; `@Header()` values are preserved.
- `@Redirect()` (empty url): dynamic redirect — the handler returns a URL string or `{ url, statusCode }` (also accepts `location`). If no URL is produced the response is `500`.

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

Render a view template through the `render` hook supplied to `OrbitFactory.create(AppModule, { render })`.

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

The hook signature is `(template: string, data: any, request: Request) => string | Response | Promise<string | Response>` and its result is served as `text/html; charset=utf-8` (or the returned `Response` as-is). Without a `render` hook, `@Render` routes answer `501` with `{ statusCode: 501, message: 'Render is not configured: ...', template }`. `@Header()` is preserved; `@HttpCode` is not applied to rendered responses.
