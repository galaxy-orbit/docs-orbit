# @galaxy-stack/orbit-compression

Middleware nén phản hồi HTTP cho Orbit. Thương lượng `br`, `gzip` và `deflate` từ header `Accept-Encoding` của client, tôn trọng ngưỡng kích thước, bỏ qua phản hồi không nén được, và đặt `Content-Encoding`, `Content-Length` cùng `Vary: Accept-Encoding`. Xây trên `node:zlib` gốc của Bun (không phụ thuộc JS userland).

Hỗ trợ cả **nén đệm** (mặc định) và **nén streaming** (`stream: true`, pipe body qua transform zlib gốc).

## Cài đặt

```bash
bun add @galaxy-stack/orbit-compression
```

## Cách dùng

Đăng ký làm middleware kiểu fetch bằng `app.use()` sau khi tạo app và trước `listen()`:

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

Dạng class cũng cài đúng chữ ký middleware fetch, dùng được với `app.use()` cũng như `MiddlewareConsumer` / `NestModule`:

```typescript
import { CompressionMiddleware } from '@galaxy-stack/orbit-compression';

app.use(new CompressionMiddleware({ threshold: 1024 }));
```

```bash
# Kiểm tra
curl -H 'Accept-Encoding: br' -sI http://localhost:3000/json
# content-encoding: br
# vary: Accept-Encoding
```

Đã kiểm chứng trong app Orbit thật: `/json` (10KB) với `Accept-Encoding: br` trả `content-encoding: br`, `vary: Accept-Encoding` và `content-length` đã nén; với `gzip;q=0, deflate` nó chuyển sang `deflate`; body dưới `threshold` và `Accept-Encoding: identity` đi qua nguyên vẹn.

### Chế độ streaming {#streaming-mode}

Với phản hồi lớn hoặc không biết trước độ dài, bật nén streaming:

```typescript
app.use(createCompressionMiddleware({ stream: true }));
// hoặc
app.use(new CompressionMiddleware({ stream: true }));
// hoặc
app.use(compression({ stream: true }));
```

Ở chế độ streaming, body phản hồi được pipe qua `createGzip()` / `createDeflate()` / `createBrotliCompress()` thay vì đệm trong bộ nhớ:

- `Content-Length` bị xoá khỏi phản hồi vì kích thước nén chỉ biết khi stream kết thúc (server gửi phản hồi chunked; output brotli đủ nhỏ để vừa một chunk có thể được server gán độ dài bằng số byte đã nén).
- `threshold` chỉ được áp dụng khi phản hồi upstream khai báo `Content-Length` đã biết. Stream không rõ độ dài luôn được nén. Dùng `filter` cho quyết định kích thước/đường dẫn với stream không rõ độ dài.
- Stream/body rỗng được giữ nguyên (không có `Content-Encoding`).
- Lỗi stream upstream lan tới consumer khi body phản hồi được đọc; client huỷ sẽ dọn pipeline zlib và huỷ stream upstream. Cả hai đều không sinh unhandled rejection.
- Hàm `compress` tùy chỉnh không thể chạy tăng dần, nên khi có `compress` middleware quay về đường đệm (tôn trọng compressor tùy chỉnh và khôi phục `Content-Length`).
- `filter`, thương lượng encoding (kể cả `q=0`), `gzipLevel`, `brotliQuality` và gộp `Vary` hoạt động y hệt chế độ đệm.

## Tùy chọn

`CompressionOptions`:

| Tùy chọn | Kiểu | Mặc định | Mô tả |
|---|---|---|---|
| `threshold` | `number` | `1024` | Kích thước body tối thiểu (byte) mới nén. Phản hồi nhỏ hơn được gửi nguyên vẹn. |
| `encodings` | `('br' \| 'gzip' \| 'deflate')[]` | `['br', 'gzip', 'deflate']` | Thứ tự ưu tiên phía server. Giá trị `q` của client chỉ ghi đè khi khác nhau; thứ tự server phá thế hòa. `q=0` từ chối rõ ràng một encoding. |
| `gzipLevel` | `number` | `6` | Mức zlib (0–9) cho gzip và deflate. |
| `brotliQuality` | `number` | `4` | Chất lượng Brotli (0–11). |
| `filter` | `(request: Request, response: Response) => boolean` | kiểm content-type + status + cache-control | Trả `false` để bỏ qua nén. |
| `stream` | `boolean` | `false` | Pipe body qua transform zlib gốc thay vì đệm. Xem [Chế độ streaming](#streaming-mode). |
| `compress` | `(body: Uint8Array, encoding: CompressionEncoding) => Uint8Array \| Promise<Uint8Array>` | zlib | Hàm nén tùy chỉnh (vd. để tinh chỉnh hoặc test). Khi đặt, dùng đường đệm. |

## Những gì được nén

- `text/*` (`text/html`, `text/plain`, `text/css`, …)
- `application/json`, `application/javascript`, `application/x-javascript`, `application/xml`, `application/xhtml+xml`, `application/rss+xml`, `application/atom+xml`, `application/wasm`, `application/graphql-response+json`
- `image/svg+xml`, `font/ttf`, `font/otf`

Tự động bỏ qua:

- phản hồi đã có header `Content-Encoding`
- `Cache-Control: no-transform`
- status `204` và `304`
- request `HEAD`
- body rỗng
- content type không nén được (ảnh, video, `application/octet-stream`, …)
- phản hồi không có `Accept-Encoding` khớp (vd. `identity` hoặc thiếu header)
- body nhỏ hơn `threshold`

Filter mặc định dựa trên content-type/status/cache-control; truyền `filter` để thêm luật theo path hoặc header.

Ở chế độ streaming: phản hồi không có body, stream rỗng, và stream có `Content-Length` khai báo dưới `threshold` được bỏ qua. Ở chế độ đệm, threshold áp trên độ dài body đã đệm.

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

// Factory — trả (request, next) => Promise<Response>
const mw = createCompressionMiddleware({ threshold: 1024 });

// Alias ngắn: compression === createCompressionMiddleware
const mw2 = compression({ encodings: ['gzip'] });

// Middleware dạng class với use(request, next)
const cls = new CompressionMiddleware({ gzipLevel: 9 });

// Helper
parseAcceptEncoding('gzip;q=0, br;q=0.5, gzip;q=0.9'); // Map { 'gzip' => 0, 'br' => 0.5 }
selectEncoding('gzip;q=0, br;q=0.5, gzip;q=0.9');      // 'br'
selectEncoding('*');                                  // 'br' (encoding đầu tiên của server)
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

## Lưu ý

- Nén chạy sau route handler (và sau middleware bạn đăng ký trước nó), nên nó kết hợp được với CORS, security headers và middleware static file. Đăng ký nó cuối cùng nếu muốn phủ mọi phản hồi.
- `CompressionMiddleware.use` và factory đều là middleware kiểu fetch `(request, next)` — khác với `HelmetMiddleware`/`CsrfMiddleware` kiểu Node từ `orbit-security`, chúng cắm thẳng vào `app.use()`.
- Dùng `node:zlib` (native trong Bun, không phụ thuộc JS userland) và gọi zlib bất đồng bộ.
- Với server throughput cao mà CPU là điểm nghẽn, hãy chỉ dùng `gzip` hoặc nâng `threshold` — Brotli quality 4 là cân bằng tốt; quality 11 chậm.
- `stream: true` hoạt động với body phản hồi Web `ReadableStream`, body Node `Readable` bọc bằng `Readable.toWeb`, và phản hồi controller của Orbit (được đệm thành `Response` trước khi middleware chạy).
- Chế độ streaming không thay thế pipeline biết backpressure khi upstream vốn đã streaming: middleware mồi chunk đầu để phát hiện body rỗng, rồi pipe qua zlib với backpressure chuẩn của Node stream.
- Hàm `compress` tùy chỉnh luôn dùng đường đệm; không có streaming từng phần cho compressor tùy chỉnh.
- Package phụ thuộc `@galaxy-stack/orbit-common` và peer tùy chọn `@galaxy-stack/orbit-core >= 0.3.0`.

Xem thêm: [CORS & Security Headers](/vi/guide/security-headers) và [@galaxy-stack/orbit-core](/vi/packages/core).
