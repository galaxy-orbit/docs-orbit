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

`@Controller(path | { path?, host?, version? })` and `@Get/@Post/@Put/@Patch/@Delete/@Head/@Options/@All(path | { path?, host? })` are exported from `@galaxy-stack/orbit-core` (and `@galaxy-stack/orbit-common`). Host patterns restrict a route to matching `Host` headers; see [Host-based Routing](#host-based-routing).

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
> An `OrbitResponse` is allocated for routes with enhancers (global, controller or method guards/pipes/interceptors/filters — inline parameter pipes do not count by themselves) even without `@Res()`, and for handlers that declare `@Res()`; guards, interceptors and exception filters can write headers through `context.getResponse().setHeader(name, value)` and those headers reach the final response (including error responses). Static enhancer-free routes skip both the context and the response controller.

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

## Host-based Routing {#host-based-routing}

Controllers and individual routes can be restricted to a host pattern. The router matches the request `Host` header (case-insensitive, port ignored) before dispatching, and non-matching routes fall through to the next candidate path — or `404` when nothing matches.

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
  // Method-level host overrides/adds to the controller host for this route only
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

Host patterns (a pattern string, or an array of patterns — an array matches when **any** pattern matches):

| Pattern | Matches |
|---|---|
| `admin.example.com` | Exact host only |
| `:sub.example.com` | Exactly one label before the suffix — `acme.example.com` matches with `sub = 'acme'`; `a.b.example.com` does **not** match |
| `*.example.com` | Any sub-domain of `example.com`, including multi-label hosts (`a.b.example.com`) |

- **`@Controller({ host })`** applies to every route of the controller; **`@Get({ path, host })`** (and `@Post`/`@Put`/`@Patch`/`@Delete`/`@Head`/`@Options`/`@All`) applies to that route only and **replaces** the controller host for it (a route with a method-level host is not reachable through the controller host).
- The `Host` header is compared case-insensitively and **without the port**; a request without a `Host` header falls back to the request URL hostname.
- **`@HostParam()`** exposes matched host parameters: `@HostParam('sub')` returns the captured `:sub` label (for example `acme` from `acme.example.com`), `@HostParam('host')` / `@HostParam()` returns the full hostname, and `@HostParam('hostname')` returns the raw `Host` header. Without a host pattern, the existing fallbacks still apply (`host` = hostname, `hostname` = raw `Host` header, any other name = first label).
- Host filtering composes with [API versioning](/guide/versioning) and [global prefixes](/guide/versioning#global-prefix): a request must satisfy host, path, method and version before a handler runs.
- **NestJS difference:** Orbit's `:param` matches exactly one host label (`[^.]+`), whereas Nest's path-to-regexp allows dots inside `:param` (so `:sub.example.com` could capture `a.b` there). Use `*.example.com` for multi-label matches.

See [@HostParam](/api/param-decorators#hostparam) and [Controller Decorators](/api/controller-decorators#controller).
