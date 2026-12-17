# @galaxy-stack/orbit-sse

Server-Sent Events — `sseResponse` for streaming async generators, `SseHub` broadcaster, `@Sse` route decorator.

```bash
bun add @galaxy-stack/orbit-sse
```

## sseResponse

`sseResponse(source, options?)` turns an `AsyncIterable<SseMessage>` (or any iterable) into a `Response` with `Content-Type: text/event-stream`, `Cache-Control: no-cache, no-transform` and `Connection: keep-alive`. It writes an initial `: connected` comment and closes cleanly when the source ends or throws.

```ts
import { sseResponse, type SseMessage } from '@galaxy-stack/orbit-sse';

async function* events(): AsyncGenerator<SseMessage> {
  yield { event: 'tick', data: { t: Date.now() } };
  yield { id: '2', data: 'plain text' };
}
const response = sseResponse(events(), { headers: { 'X-Stream': 'events' } });
```

`SseMessage`: `{ event?: string, data: any, id?: string, retry?: number }`. `data` is JSON-stringified unless it is already a string; multi-line data is split into multiple `data:` lines.

`formatMessage(message)` returns the wire format for a single message.

## SseHub

`SseHub` fans a single message out to many subscribers:

```ts
import { SseHub } from '@galaxy-stack/orbit-sse';

const hub = new SseHub();
const res = hub.stream();                 // infinite text/event-stream Response
hub.broadcast({ event: 'msg', data: { hello: 'world' } });
hub.subscriberCount();                    // 1
hub.subscribe((msg) => console.log(msg)); // returns unsubscribe fn
```

`SseHub` methods: `subscribe(listener) → unsubscribe`, `unsubscribe(fn)`, `broadcast(message)`, `subscriberCount()`, `stream(options?)`. `stream()` returns a live `Response`; its `__unsubscribe` property holds the cleanup function.

## @Sse Decorator

`@Sse(path)` marks a controller method as an SSE endpoint. It records `SSE_METADATA = 'orbit:sse'` and also writes the core route metadata keys `orbit:route:path` and `orbit:route:method = 'GET'`, so the core route explorer discovers the handler as a GET route. For portability, return `sseResponse(asyncGenerator)` from the handler — `sseResponse` already builds the `text/event-stream` `Response`. (When core pipeline streaming of `AsyncIterable`/`ReadableStream` is enabled, returning the generator directly also works.)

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

## Exports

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
