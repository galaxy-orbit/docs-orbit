# @galaxy-stack/orbit-sse

Server-Sent Events — `sseResponse` cho async generator, bộ phát `SseHub`, decorator route `@Sse`.

```bash
bun add @galaxy-stack/orbit-sse
```

## sseResponse

`sseResponse(source, options?)` biến `AsyncIterable<SseMessage>` (hoặc iterable) thành `Response` với `Content-Type: text/event-stream`, `Cache-Control: no-cache, no-transform` và `Connection: keep-alive`. Hàm ghi comment `: connected` mở đầu và đóng sạch khi source kết thúc hoặc lỗi.

```ts
import { sseResponse, type SseMessage } from '@galaxy-stack/orbit-sse';

async function* events(): AsyncGenerator<SseMessage> {
  yield { event: 'tick', data: { t: Date.now() } };
  yield { id: '2', data: 'plain text' };
}
const response = sseResponse(events(), { headers: { 'X-Stream': 'events' } });
```

`SseMessage`: `{ event?: string, data: any, id?: string, retry?: number }`. `data` được JSON.stringify nếu không phải chuỗi; dữ liệu nhiều dòng được tách thành nhiều dòng `data:`.

`formatMessage(message)` trả về định dạng wire của một message.

## SseHub

`SseHub` phát một message tới nhiều subscriber:

```ts
import { SseHub } from '@galaxy-stack/orbit-sse';

const hub = new SseHub();
const res = hub.stream();                 // Response text/event-stream vô hạn
hub.broadcast({ event: 'msg', data: { hello: 'world' } });
hub.subscriberCount();                    // 1
hub.subscribe((msg) => console.log(msg)); // trả về hàm unsubscribe
```

Phương thức `SseHub`: `subscribe(listener) → unsubscribe`, `unsubscribe(fn)`, `broadcast(message)`, `subscriberCount()`, `stream(options?)`. `stream()` trả về `Response` sống; thuộc tính `__unsubscribe` giữ hàm dọn dẹp.

## Decorator @Sse

`@Sse(path)` đánh dấu method controller là endpoint SSE. Nó ghi `SSE_METADATA = 'orbit:sse'` và cả metadata route của core `orbit:route:path` / `orbit:route:method = 'GET'`, để route explorer của core phát hiện handler như route GET. Để portable, hãy trả `sseResponse(asyncGenerator)` từ handler — `sseResponse` đã tự dựng `Response` `text/event-stream`. (Khi pipeline core bật streaming `AsyncIterable`/`ReadableStream`, trả trực tiếp generator cũng hoạt động.)

```ts
import { Controller, Get } from '@galaxy-stack/orbit-core';
import { Sse, sseResponse, type SseMessage } from '@galaxy-stack/orbit-sse';

@Controller('events')
export class EventsController {
  @Sse('stream')
  async *stream(): AsyncGenerator<SseMessage> {
    yield { event: 'hello', data: { ok: true } };
  }

  @Get('snapshot')
  snapshot() {
    return sseResponse((async function* () {
      yield { data: { snapshot: true } };
    })());
  }
}
```

## Xuất khẩu

```ts
export {
  Sse,
  sseResponse,
  formatMessage,
  SseHub,
  SSE_METADATA,
  SSE_ROUTE_PATH_METADATA,
  SSE_ROUTE_METHOD_METADATA,
  type SseMessage,
};
```
