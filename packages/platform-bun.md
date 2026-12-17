# @galaxy-stack/orbit-platform-bun

HTTP adapter using Bun.serve() for maximum performance.

## Installation

```bash
bun add @galaxy-stack/orbit-platform-bun
```

## Overview

This package provides `BunHttpAdapter`, a standalone HTTP adapter built directly on Bun's native `Bun.serve()` API. Applications created with `BunFactory` (or `OrbitFactory`) use Orbit's own `Bun.serve()` pipeline; `BunHttpAdapter` is useful when you need a minimal route table or want to embed orbit handlers behind a manual adapter.

## Features

- Native `Bun.serve()` integration
- Zero external HTTP dependencies
- Route registration with `:param` and wildcard matching
- Middleware chain (`use(middleware)`)
- `reusePort` and `maxRequestBodySize` options

## Usage

```typescript
import { BunHttpAdapter } from '@galaxy-stack/orbit-platform-bun';

const adapter = new BunHttpAdapter({
  port: 3000,
  hostname: '0.0.0.0',
  development: process.env.NODE_ENV !== 'production',
});

adapter.use(async (request, next) => {
  const response = await next();
  response.headers.set('x-powered-by', 'orbit');
  return response;
});

adapter.addRoute('GET', '/health', () => Response.json({ status: 'ok' }));
adapter.addRoute('GET', '/users/:id', (request, params) =>
  Response.json({ id: params.id }),
);

const server = await adapter.listen();
await adapter.close();
```

## Configuration Options

```typescript
import type { BunAdapterOptions } from '@galaxy-stack/orbit-platform-bun';

const options: BunAdapterOptions = {
  port: 3000,
  hostname: '0.0.0.0',
  development: false,
  reusePort: true,
  maxRequestBodySize: 10 * 1024 * 1024, // 10 MB
};
```

`BunHttpAdapter` methods: `addRoute(method, path, handler)`, `use(middleware)`, `listen()` (returns the Bun `Server`), `close()`, `getServer()`. Native TLS is not configured through `BunHttpAdapter`; pass `tls` to `Bun.serve()` directly (or terminate TLS at a proxy) when needed.

## Static Files

Static file serving is part of core using the core `StaticMiddleware` (or `app.useStaticAssets()` on an Orbit application):

```typescript
import { StaticMiddleware } from '@galaxy-stack/orbit-core';

const app = await OrbitFactory.create(AppModule); // BunFactory is an alias
app.useStaticAssets({
  root: './public',
  prefix: '/static',
  maxAge: 86400,
});

// Or use the middleware directly:
app.use(new StaticMiddleware({ root: './public', prefix: '/static', maxAge: 86400 }));
```

## WebSocket Support

With an Orbit application, register gateways through `WebSocketsModule` and obtain the Bun WebSocket handlers:

```typescript
import { WebSocketsModule } from '@galaxy-stack/orbit-websockets';

const handlers = WebSocketsModule.getBunWebSocketHandlers();
// pass handlers to Bun.serve({ fetch, websocket: handlers })
```

`BunHttpAdapter` does not install a WebSocket handler itself; use `server.upgrade(request)` from a custom handler if you own the Bun server.

## Performance

`BunHttpAdapter` leverages Bun's optimized HTTP implementation:

- Direct memory access
- No Node.js compatibility layer
- Efficient request parsing
