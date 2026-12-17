# Controllers

Controllers handle incoming requests and return responses to the client.

## Basic Controller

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

`@Controller(path | { path?, host? })` and `@Get/@Post/@Put/@Patch/@Delete/@Head/@Options/@All(path?)` are exported from `@galaxy-stack/orbit-core` (and `@galaxy-stack/orbit-common`).

## Route Parameters

### Path Parameters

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

### Query Parameters

`@Query('page')` returns a string, or `undefined` when the parameter is absent on the URL. JavaScript default parameter values do **not** apply because the router always passes `undefined` — use `new DefaultValuePipe('1')` or `?? '1'`:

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

`@Query()` / `@Headers()` without a name return the whole object; `@Body()` without a name returns the parsed JSON (or form/text) body.

### Request Body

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

## Request & Response

`@Req()` / `@Request()` receive the raw Web `Request`; `@Ip()` returns the first `x-forwarded-for` address (or `'unknown'`). `@Res()` injects an `OrbitResponse` controller (`status()`, `header()`, `json()`, `send()`, `redirect()`) — not a Node `ServerResponse`. Returning a `Response` from the handler wins; returning a value serializes normally; returning `undefined` sends the buffered `OrbitResponse` (or `204` if nothing was sent).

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

> Note: handlers whose only parameters are `@Param`/`@Req`/`@Res` take the synchronous fast path, which still receives a working `OrbitResponse` (buffered status/headers/body are sent when the handler returns `undefined`).
>
> A per-request `OrbitResponse` is created even without `@Res()`; guards, interceptors and exception filters can write headers through `context.getResponse().setHeader(name, value)` and those headers reach the final response (including error responses).

## Headers

`@Headers('authorization')` looks up a header case-insensitively; `@Header(name, value)` adds a response header:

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

## Status Codes

`@HttpCode(201)` overrides the success status; it never overwrites an error response (`status >= 400`):

```typescript
@Post()
@HttpCode(201)
create(@Body() body: CreateUserDto) {
  return body;
}
```

## Redirects

`@Redirect(url, statusCode?)` is handled by the request handler:

- `@Redirect('/new-path', 301)` → responds `301` with `Location: /new-path`; the handler body is ignored and `@Header()` values are kept.
- `@Redirect()` (no URL) → the handler returns the URL string or `{ url, statusCode }` (`location` is also accepted); a missing URL yields `500`.

```typescript
@Get('old-path')
@Redirect('/new-path', 301)
redirectToNew() {
  return {}; // body ignored
}

@Get('dynamic')
@Redirect()
dynamicRedirect() {
  return { url: '/target', statusCode: 302 };
}
```

`@Render(template)` renders through the `render` option of `OrbitFactory.create(AppModule, { render })`; without a hook it answers `501` JSON. See [Route Decorators](/api/route-decorators#render).

## Wildcards

Orbit supports a trailing wildcard segment (`*`) and per-segment `:name` parameters; mid-segment wildcards such as `ab*cd` are not matched:

```typescript
@Get('files/*')
listFiles(@Param() params: Record<string, string>) {
  return { params };
}
```

## Sub-domain Routing

`@Controller({ host: 'admin.example.com' })` stores host metadata (`Reflector.getControllerHost`), but `OrbitFactory`/the router does not filter routes by the `Host` header yet — every route is served on every host. Use `@HostParam()` to read the host, or check `request.headers.get('host')` in a guard/middleware when you need to restrict access.
