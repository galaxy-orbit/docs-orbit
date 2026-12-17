# @galaxy-stack/orbit-runtime

Tiện ích runtime cho Orbit: response streaming/SSE, file server tĩnh có cache, worker pool, nén gzip/deflate + WebSocket, và hash/ETag dùng API gốc của Bun. Đây là package tiện ích mức thấp (bề mặt 0.x có thể thay đổi), được framework dùng nội bộ.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-runtime
```

## Streaming & SSE

`StreamingResponse` bọc `ReadableStream<Uint8Array>`:

```typescript
import { StreamingResponse, SSEStream, streamBody } from '@galaxy-stack/orbit-runtime';

// Stream text/JSON dạng chunk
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
- `streamBody(request)` — async generator trên body request; `collectStream(stream)`, `pipeStream(...)`, `transformStream(...)`, `createLineStream(...)`, `createJSONStream(...)`

## File tĩnh

`BunFileServer` phục vụ thư mục với kiểm tra an toàn đường dẫn, chính sách dotfile, ETag/Last-Modified, range request, cache và gzip tùy chọn:

```typescript
import { BunFileServer, serveStatic, sendFile } from '@galaxy-stack/orbit-runtime';

const files = new BunFileServer({
  root: 'public',
  index: ['index.html'],
  maxAge: 3600,
  etag: true,
  lastModified: true,
  dotfiles: 'ignore',
  fallback: 'index.html',   // fallback SPA
  compress: true,           // gzip khi client chấp nhận
  headers: { 'X-Content-Type-Options': 'nosniff' },
});

app.use(async (request, next) => (await files.serve(request)) ?? next());

// Hoặc dùng như fetch middleware:
app.use(async (request, next) => (await serveStatic({ root: 'public' })(request)) ?? next());

// Tải một file:
return sendFile('reports/q4.pdf', { download: 'q4-report.pdf' });
```

`StaticFileOptions`: `root`, `index?`, `maxAge?`, `immutable?`, `dotfiles? ('allow'|'deny'|'ignore')`, `etag?`, `lastModified?`, `fallback?`, `headers?`, `compress?`. `app.useStaticAssets(...)` trong core là lựa chọn ở tầng framework.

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

`BunWorkerPool(workerScript, options)` và `InlineWorkerPool(handlers, options)` có `exec(type, data)` (Promise), `run(type, data)`, `getStats()`, `resize(size)`, `shutdown()`. `WorkerPoolOptions`: `{ size?, maxQueueSize?, taskTimeout?, workerScript? }`.

## Nén

```typescript
import {
  compressGzip, decompressGzip, compressDeflate, decompressDeflate,
  compressGzipAsync, decompressGzipAsync,
  MessageCompressor, PerMessageDeflate, createBunWebSocketOptions,
} from '@galaxy-stack/orbit-runtime';

const gz = compressGzip('payload', 6);
const raw = decompressGzip(gz);

// Tùy chọn per-message deflate cho Bun.serve
const wsOptions = createBunWebSocketOptions({ enabled: true, threshold: 1024 });
```

Đây chỉ là primitive mức thấp. Với middleware nén phản hồi HTTP, hãy dùng [`@galaxy-stack/orbit-compression`](/vi/packages/compression) (`createCompressionMiddleware()`), package thương lượng br/gzip/deflate và xử lý ngưỡng; core Orbit không bật nén mặc định.

## Hash

```typescript
import {
  hashString, hashToHex, hashFile, hashFileSync, contentHash,
  ContentHasher, createETag, createFileETag, compareETag, hashingHelpers,
} from '@galaxy-stack/orbit-runtime';

hashString('hello');                       // mặc định wyhash
hashToHex('hello', 'crc32');
contentHash('hello', { algorithm: 'wyhash', prefix: 'v1-', length: 8 });
createETag('payload');                    // ETag mạnh
createETag('payload', true);              // ETag yếu W/"..."
createFileETag(size, mtime);              // ETag file yếu
compareETag(etagA, etagB);                // so sánh có tính weak/strong
```

`HashAlgorithm`: `'wyhash' | 'adler32' | 'crc32' | 'cityHash32' | 'cityHash64' | 'murmur32v3' | 'murmur32v2' | 'murmur64v2'`. `ContentHasher` cache hash nội dung/file (`hash`, `hashFile`, `clear`).

## Xuất khẩu

```typescript
export { StreamingResponse, SSEStream, streamBody, collectStream, pipeStream, transformStream, createLineStream, createJSONStream };
export { BunFileServer, serveStatic, sendFile, type StaticFileOptions };
export { BunWorkerPool, InlineWorkerPool, createWorkerScript, type WorkerPoolOptions, type WorkerTask, type WorkerMessage };
export { compressGzip, decompressGzip, compressDeflate, decompressDeflate, compressGzipAsync, decompressGzipAsync, MessageCompressor, PerMessageDeflate, createBunWebSocketOptions, type CompressionOptions, type WebSocketCompressionOptions };
export { hash, hashString, hashToHex, hashFile, hashFileSync, contentHash, ContentHasher, createETag, createFileETag, compareETag, hashingHelpers, type HashAlgorithm, type ContentHashOptions, type HashingHelpers };
```