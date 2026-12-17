# @galaxy-stack/orbit-compression

Middleware nén phản hồi HTTP cho Orbit. Thương lượng `br`, `gzip` và `deflate` từ header `Accept-Encoding` của client, tôn trọng ngưỡng kích thước, bỏ qua phản hồi không nén được, và đặt `Content-Encoding`, `Content-Length` cùng `Vary: Accept-Encoding`. Xây trên `node:zlib` gốc của Bun (không phụ thuộc JS userland).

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

## Tùy chọn

`CompressionOptions`:

| Tùy chọn | Kiểu | Mặc định | Mô tả |
|---|---|---|---|
| `threshold` | `number` | `1024` | Kích thước body tối thiểu (byte) mới nén. Phản hồi nhỏ hơn được gửi nguyên vẹn. |
| `encodings` | `('br' \| 'gzip' \| 'deflate')[]` | `['br', 'gzip', 'deflate']` | Thứ tự ưu tiên phía server. Giá trị `q` của client chỉ ghi đè khi khác nhau; thứ tự server phá thế hòa. `q=0` từ chối rõ ràng một encoding. |
| `gzipLevel` | `number` | `6` | Mức zlib (0–9) cho gzip và deflate. |
| `brotliQuality` | `number` | `4` | Chất lượng Brotli (0–11). |
| `filter` | `(request: Request, response: Response) => boolean` | kiểm content-type + status + cache-control | Trả `false` để bỏ qua nén. |
| `compress` | `(body: Uint8Array, encoding: CompressionEncoding) => Uint8Array \| Promise<Uint8Array>` | zlib | Hàm nén tùy chỉnh (vd. để tinh chỉnh hoặc test). |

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
- Nén toàn bộ body (không streaming): middleware đệm phản hồi, nén rồi đặt `Content-Length`. Với nén streaming cho phản hồi rất lớn, hãy dùng `CompressionStream` hoặc `Bun.gzipSync` trong middleware tùy chỉnh.
- Package phụ thuộc `@galaxy-stack/orbit-common` và peer tùy chọn `@galaxy-stack/orbit-core >= 0.2.0`.

Xem thêm: [CORS & Security Headers](/vi/guide/security-headers) và [@galaxy-stack/orbit-core](/vi/packages/core).
