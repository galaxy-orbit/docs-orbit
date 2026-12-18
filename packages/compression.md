# @galaxy-stack/orbit-compression

HTTP response compression middleware for Orbit. Negotiates `br`, `gzip` and `deflate` from the client's `Accept-Encoding` header, respects a size threshold, skips non-compressible responses, and sets `Content-Encoding`, `Content-Length` and `Vary: Accept-Encoding`. Built on Bun's native `node:zlib` (no userland JS dependency).

Both **buffered compression** (default) and **streaming compression** (`stream: true`, piping the response body through native zlib transforms) are supported.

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

### Streaming mode

For large or unknown-length responses, opt into streaming compression:

```typescript
app.use(createCompressionMiddleware({ stream: true }));
// or
app.use(new CompressionMiddleware({ stream: true }));
// or
app.use(compression({ stream: true }));
```

In streaming mode the response body is piped through `createGzip()` / `createDeflate()` / `createBrotliCompress()` instead of being buffered in memory:

- `Content-Length` is removed from the response because the compressed size is unknown until the stream ends (the server sends a chunked response; brotli output small enough to fit one chunk may get a server-assigned length equal to the compressed byte count).
- The `threshold` is only applied when the upstream response declares a known `Content-Length`. Unknown-length streams are always compressed. Use the `filter` option for size/path decisions on unknown-length streams.
- Empty streams/bodies are left untouched (no `Content-Encoding`).
- Upstream stream errors propagate to the consumer when the response body is read; client cancellation tears down the zlib pipeline and cancels the upstream stream. Neither produces unhandled rejections.
- A custom `compress` function cannot operate incrementally, so when `compress` is provided the middleware falls back to the buffered path (honouring the custom compressor and restoring `Content-Length`).
- `filter`, encoding negotiation (including `q=0`), `gzipLevel`, `brotliQuality` and `Vary` merging behave exactly as in buffered mode.

## Options

`CompressionOptions`:

| Option | Type | Default | Description |
|---|---|---|---|
| `threshold` | `number` | `1024` | Minimum body size in bytes before compressing. Responses smaller than this are sent untouched. |
| `encodings` | `('br' \| 'gzip' \| 'deflate')[]` | `['br', 'gzip', 'deflate']` | Server preference order. Client `q` values override order only when they differ; server order breaks ties. `q=0` explicitly rejects an encoding. |
| `gzipLevel` | `number` | `6` | zlib level (0–9) for gzip and deflate. |
| `brotliQuality` | `number` | `4` | Brotli quality (0–11). |
| `filter` | `(request: Request, response: Response) => boolean` | content-type + status + cache-control check | Return `false` to skip compression. |
| `stream` | `boolean` | `false` | Stream the body through native zlib transforms instead of buffering. See [Streaming mode](#streaming-mode). |
| `compress` | `(body: Uint8Array, encoding: CompressionEncoding) => Uint8Array \| Promise<Uint8Array>` | zlib | Custom compressor (e.g. to tune or test). When set, uses the buffered path. |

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

In streaming mode: responses without a body, empty streams, and streams whose declared `Content-Length` is below `threshold` are skipped. In buffered mode the threshold is applied to the buffered body length.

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
- `stream: true` works with Web `ReadableStream` response bodies, Node `Readable` bodies wrapped with `Readable.toWeb`, and Orbit controller responses (which are buffered into a `Response` before middleware runs).
- Streaming mode is not a replacement for backpressure-aware pipelines when the upstream is already streaming: the middleware primes the first chunk to detect empty bodies, then pipes through zlib with normal Node stream backpressure.
- A custom `compress` function always uses the buffered path; there is no partial streaming for custom compressors.
- The package depends on `@galaxy-stack/orbit-common` and optionally peers on `@galaxy-stack/orbit-core >= 0.3.0`.

See also: [CORS & Security Headers](/guide/security-headers) and [@galaxy-stack/orbit-core](/packages/core).
