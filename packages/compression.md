# @galaxy-stack/orbit-compression

HTTP response compression middleware for Orbit. Negotiates `br`, `gzip` and `deflate` from the client's `Accept-Encoding` header, respects a size threshold, skips non-compressible responses, and sets `Content-Encoding`, `Content-Length` and `Vary: Accept-Encoding`. Built on Bun's native `node:zlib` (no userland JS dependency).

## Installation

```bash
bun add @galaxy-stack/orbit-compression
```

## Usage

Register it as fetch-style middleware with `app.use()` after the app is created and before `listen()`:

```typescript
import { OrbitFactory, Module, Controller, Get } from '@galaxy-stack/orbit-core';
import { createCompressionMiddleware } from '@galaxy-stack/orbit-compression';

@Controller()
class AppController {
  @Get('/json')
  getJson() {
    return { data: 'x'.repeat(10_000) };
  }
}

@Module({ controllers: [AppController] })
class AppModule {}

const app = await OrbitFactory.create(AppModule);
app.use(createCompressionMiddleware({ threshold: 1024 }));
await app.listen(3000);
```

The class form implements the fetch middleware signature and works with `app.use()` as well as `MiddlewareConsumer` / `NestModule`:

```typescript
import { CompressionMiddleware } from '@galaxy-stack/orbit-compression';

app.use(new CompressionMiddleware({ threshold: 1024 }));
```

```bash
# Verify
curl -H 'Accept-Encoding: br' -sI http://localhost:3000/json
# content-encoding: br
# vary: Accept-Encoding
```

Verified in a real Orbit app: `/json` (10KB) with `Accept-Encoding: br` returns `content-encoding: br`, `vary: Accept-Encoding`, and a compressed `content-length`; with `gzip;q=0, deflate` it falls back to `deflate`; a body below `threshold` and `Accept-Encoding: identity` pass through untouched.

## Options

`CompressionOptions`:

| Option | Type | Default | Description |
|---|---|---|---|
| `threshold` | `number` | `1024` | Minimum body size in bytes before compressing. Responses smaller than this are sent untouched. |
| `encodings` | `('br' \| 'gzip' \| 'deflate')[]` | `['br', 'gzip', 'deflate']` | Server preference order. Client `q` values override order only when they differ; server order breaks ties. `q=0` explicitly rejects an encoding. |
| `gzipLevel` | `number` | `6` | zlib level (0–9) for gzip and deflate. |
| `brotliQuality` | `number` | `4` | Brotli quality (0–11). |
| `filter` | `(request: Request, response: Response) => boolean` | content-type + status + cache-control check | Return `false` to skip compression. |
| `compress` | `(body: Uint8Array, encoding: CompressionEncoding) => Uint8Array \| Promise<Uint8Array>` | zlib | Custom compressor (e.g. to tune or test). |

## What gets compressed

- `text/*` (`text/html`, `text/plain`, `text/css`, …)
- `application/json`, `application/javascript`, `application/x-javascript`, `application/xml`, `application/xhtml+xml`, `application/rss+xml`, `application/atom+xml`, `application/wasm`, `application/graphql-response+json`
- `image/svg+xml`, `font/ttf`, `font/otf`

Skipped automatically:

- responses that already have a `Content-Encoding` header
- `Cache-Control: no-transform`
- status `204` and `304`
- `HEAD` requests
- empty bodies
- non-compressible content types (images, video, `application/octet-stream`, …)
- responses without a matching `Accept-Encoding` (e.g. `identity` or a missing header)
- bodies below `threshold`

The default filter is content-type/status/cache-control based; pass `filter` to add path- or header-based rules.

## API

```typescript
import {
  createCompressionMiddleware,
  compression,
  CompressionMiddleware,
  parseAcceptEncoding,
  selectEncoding,
  isCompressibleContentType,
  type CompressionEncoding,
  type CompressionOptions,
} from '@galaxy-stack/orbit-compression';

// Factory — returns (request, next) => Promise<Response>
const mw = createCompressionMiddleware({ threshold: 1024 });

// Shorthand alias: compression === createCompressionMiddleware
const mw2 = compression({ encodings: ['gzip'] });

// Class middleware with use(request, next)
const cls = new CompressionMiddleware({ gzipLevel: 9 });

// Helpers
parseAcceptEncoding('gzip;q=0, br;q=0.5, gzip;q=0.9'); // Map { 'gzip' => 0, 'br' => 0.5 }
selectEncoding('gzip;q=0, br;q=0.5, gzip;q=0.9');      // 'br'
selectEncoding('*');                                  // 'br' (first server encoding)
isCompressibleContentType('application/json; charset=utf-8'); // true
```

```typescript
export function createCompressionMiddleware(options?: CompressionOptions): (request: Request, next: () => Promise<Response>) => Promise<Response>;
export const compression: typeof createCompressionMiddleware;
export class CompressionMiddleware {
  constructor(options?: CompressionOptions);
  use(request: Request, next: () => Promise<Response>): Promise<Response>;
}
export function parseAcceptEncoding(header: string | null): Map<string, number>;
export function selectEncoding(acceptEncoding: string | null, encodings?: CompressionEncoding[]): CompressionEncoding | undefined;
export function isCompressibleContentType(contentType: string | null): boolean;
export type { CompressionEncoding, CompressionOptions };
```

## Notes

- Compression runs after the route handler (and after any other middleware you registered before it), so it composes with CORS, security headers and static file middleware. Register it last if you want every response covered.
- `CompressionMiddleware.use` and the factory are both fetch-style `(request, next)` middleware — unlike the Node-style `HelmetMiddleware`/`CsrfMiddleware` from `orbit-security`, they plug straight into `app.use()`.
- Uses `node:zlib` (native in Bun, no userland JS dependency) and async zlib calls.
- For high-throughput servers where CPU is the bottleneck, prefer `gzip` only or raise `threshold` — Brotli quality 4 is a good balance; quality 11 is slow.
- Compression is whole-body (not streaming): the middleware buffers the response, compresses it, and sets `Content-Length`. For streaming compression of very large responses, use `CompressionStream` or `Bun.gzipSync` in a custom middleware instead.
- The package depends on `@galaxy-stack/orbit-common` and optionally peers on `@galaxy-stack/orbit-core >= 0.2.0`.

See also: [CORS & Security Headers](/guide/security-headers) and [@galaxy-stack/orbit-core](/packages/core).
