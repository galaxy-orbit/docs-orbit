# @galaxy-stack/orbit-runtime

Runtime helpers for Orbit: streaming/SSE responses, a cached static file server, worker pools, gzip/deflate + WebSocket compression, and Bun-native hashing/ETag utilities. It is a low-level utility package (0.x surface may change) and is used by the framework internally.

## Installation

```bash
bun add @galaxy-stack/orbit-runtime
```

## Streaming & SSE

`StreamingResponse` wraps a `ReadableStream<Uint8Array>`:

```typescript
import { StreamingResponse, SSEStream, streamBody } from '@galaxy-stack/orbit-runtime';

// Chunked text/JSON stream
const stream = new StreamingResponse();
stream.write('hello ');
stream.writeLine('world');
stream.writeJSON({ ok: true });
stream.end();
return stream.toResponse({ status: 200 });

// Server-Sent Events
const sse = new SSEStream();
sse.sendEvent('update', { id: 1 });
sse.sendData({ ping: true });
sse.sendComment('note');
sse.keepAlive();
return sse.toResponse(); // Content-Type: text/event-stream
```

- `StreamingResponse`: `write`, `writeLine`, `writeJSON`, `end`, `error(err)`, `getReadableStream()`, `toResponse(init?)`
- `SSEStream extends StreamingResponse`: `sendEvent(event, data, id?)`, `sendData(data)`, `sendComment(comment)`, `keepAlive()`, `toResponse(init?)`
- `streamBody(request)` — async generator over a request body; `collectStream(stream)`, `pipeStream(...)`, `transformStream(...)`, `createLineStream(...)`, `createJSONStream(...)`

## Static files

`BunFileServer` serves a directory with path-safety checks, dotfile policy, ETag/Last-Modified, range requests, caching and optional gzip:

```typescript
import { BunFileServer, serveStatic, sendFile } from '@galaxy-stack/orbit-runtime';

const files = new BunFileServer({
  root: 'public',
  index: ['index.html'],
  maxAge: 3600,
  etag: true,
  lastModified: true,
  dotfiles: 'ignore',
  fallback: 'index.html',   // SPA fallback
  compress: true,           // gzip when the client accepts it
  headers: { 'X-Content-Type-Options': 'nosniff' },
});

app.use(async (request, next) => (await files.serve(request)) ?? next());

// Or as a fetch middleware helper:
app.use(async (request, next) => (await serveStatic({ root: 'public' })(request)) ?? next());

// Single file download:
return sendFile('reports/q4.pdf', { download: 'q4-report.pdf' });
```

`StaticFileOptions`: `root`, `index?`, `maxAge?`, `immutable?`, `dotfiles? ('allow'|'deny'|'ignore')`, `etag?`, `lastModified?`, `fallback?`, `headers?`, `compress?`. `app.useStaticAssets(...)` in core is the framework-level alternative.

## Worker pool

```typescript
import { BunWorkerPool, InlineWorkerPool, createWorkerScript } from '@galaxy-stack/orbit-runtime';

const pool = new InlineWorkerPool({
  fibonacci: (n: number) => {
    let a = 0, b = 1;
    for (let i = 0; i < n; i++) [a, b] = [b, a + b];
    return a;
  },
}, { size: 4, maxQueueSize: 100, taskTimeout: 5000 });

const result = await pool.exec<number, number>('fibonacci', 40);
pool.resize(8);
const stats = pool.getStats();
await pool.shutdown();
```

`BunWorkerPool(workerScript, options)` and `InlineWorkerPool(handlers, options)` offer `exec(type, data)` (Promise), `run(type, data)`, `getStats()`, `resize(size)`, `shutdown()`. `WorkerPoolOptions`: `{ size?, maxQueueSize?, taskTimeout?, workerScript? }`.

## Compression

```typescript
import {
  compressGzip, decompressGzip, compressDeflate, decompressDeflate,
  compressGzipAsync, decompressGzipAsync,
  MessageCompressor, PerMessageDeflate, createBunWebSocketOptions,
} from '@galaxy-stack/orbit-runtime';

const gz = compressGzip('payload', 6);
const raw = decompressGzip(gz);

// WebSocket per-message deflate options for Bun.serve
const wsOptions = createBunWebSocketOptions({ enabled: true, threshold: 1024 });
```

These are low-level primitives only. For HTTP response compression middleware use [`@galaxy-stack/orbit-compression`](/packages/compression) (`createCompressionMiddleware()`), which negotiates br/gzip/deflate and handles thresholds; Orbit core does not enable compression by default.

## Hashing

```typescript
import {
  hashString, hashToHex, hashFile, hashFileSync, contentHash,
  ContentHasher, createETag, createFileETag, compareETag, hashingHelpers,
} from '@galaxy-stack/orbit-runtime';

hashString('hello');                       // wyhash by default
hashToHex('hello', 'crc32');
contentHash('hello', { algorithm: 'wyhash', prefix: 'v1-', length: 8 });
createETag('payload');                    // strong ETag
createETag('payload', true);              // weak ETag W/"..."
createFileETag(size, mtime);              // weak file ETag
compareETag(etagA, etagB);                // weak/strong aware comparison
```

`HashAlgorithm`: `'wyhash' | 'adler32' | 'crc32' | 'cityHash32' | 'cityHash64' | 'murmur32v3' | 'murmur32v2' | 'murmur64v2'`. `ContentHasher` caches content/file hashes (`hash`, `hashFile`, `clear`).

## Exports

```typescript
export { StreamingResponse, SSEStream, streamBody, collectStream, pipeStream, transformStream, createLineStream, createJSONStream };
export { BunFileServer, serveStatic, sendFile, type StaticFileOptions };
export { BunWorkerPool, InlineWorkerPool, createWorkerScript, type WorkerPoolOptions, type WorkerTask, type WorkerMessage };
export { compressGzip, decompressGzip, compressDeflate, decompressDeflate, compressGzipAsync, decompressGzipAsync, MessageCompressor, PerMessageDeflate, createBunWebSocketOptions, type CompressionOptions, type WebSocketCompressionOptions };
export { hash, hashString, hashToHex, hashFile, hashFileSync, contentHash, ContentHasher, createETag, createFileETag, compareETag, hashingHelpers, type HashAlgorithm, type ContentHashOptions, type HashingHelpers };
```