# Truy vết phân tán

Truy vết dựa trên OpenTelemetry với `@galaxy-stack/orbit-observability`.

## Thiết lập

`@galaxy-stack/orbit-observability` không có `ObservabilityModule`; hãy khởi tạo tracer bằng `initTracer()` trước khi dùng `getTracer()`/`trace()`:

```typescript
import {
  initTracer,
  BatchExporter,
  AlwaysSampler,
  ConsoleExporter,
} from '@galaxy-stack/orbit-observability';

initTracer({
  serviceName: 'my-service',
  serviceVersion: '1.0.0',
  environment: process.env.NODE_ENV,
  exporter: process.env.NODE_ENV === 'production'
    ? new BatchExporter({
        endpoint: process.env.OTEL_ENDPOINT ?? 'http://localhost:4318/v1/traces',
        headers: { Authorization: `Bearer ${process.env.OTEL_TOKEN}` },
        batchSize: 100,
      })
    : new ConsoleExporter(),
  sampler: new AlwaysSampler(),
});
```

`TracerOptions`: `{ serviceName, serviceVersion?, environment?, exporter?: SpanExporter, sampler?: Sampler }`. `BatchExporter` gửi batch JSON `{ spans: [...] }` tới `endpoint`; `ConsoleExporter` in JSON từng span; `AlwaysSampler`/`RatioSampler(ratio)` điều khiển lấy mẫu. Tracer tự flush mỗi 5 giây khi có exporter.

## Span tùy chỉnh

`getTracer()` trả về tracer toàn cục; `trace(name, fn)` chạy `fn` trong một span tự kết thúc. Tracer có `startSpan(options)` và `withSpan(options, fn)`:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { getTracer, trace, Span } from '@galaxy-stack/orbit-observability';

@Injectable()
export class OrdersService {
  constructor(private readonly tracer = getTracer()) {}

  async processOrder(orderId: number) {
    const span = this.tracer.startSpan({ name: 'processOrder', kind: 'internal' });
    try {
      await this.validate(orderId);
      await this.processPayment(orderId);
      span.setStatus({ code: 'ok' });
    } catch (error) {
      span.setStatus({ code: 'error', message: (error as Error).message });
      span.addEvent('order.failed', { orderId });
      throw error;
    } finally {
      span.end();
    }
  }

  fetchUser(id: number) {
    return trace('fetchUser', (span) => {
      span.setAttribute('user.id', id);
      return this.usersRepo.findById(id);
    });
  }
}
```

`SpanOptions`: `{ name, kind?, attributes?, parentContext? }`; `SpanKind`: `'internal' | 'server' | 'client' | 'producer' | 'consumer'`. `Span` có `setAttribute`, `addEvent`, `setStatus({ code: 'unset' | 'ok' | 'error', message? })`, `end()`. Tracer có `getActiveSpan()`, `flush()`, `shutdown()`.

Không có decorator `@Span()` hay `@InjectTracer()` — hãy lấy tracer qua `getTracer()` hoặc inject chính instance `Tracer` (ví dụ provider `{ provide: Tracer, useFactory: getTracer }`).

## Ghi lại lỗi

```typescript
try {
  await this.riskyOperation();
} catch (error) {
  const span = this.tracer.getActiveSpan();
  span?.setStatus({ code: 'error', message: (error as Error).message });
  throw error;
}
```

## Ghi log kèm correlation

Bộ logger observability cung cấp `createRequestLogger` / `getLogger` / `log` cùng các hàm correlation `generateCorrelationId`, `getCorrelationId`, `setCorrelationId`, `clearCorrelationId`, `Logger`, `initLogger`:

```typescript
import {
  createRequestLogger,
  generateCorrelationId,
  setCorrelationId,
  getLogger,
} from '@galaxy-stack/orbit-observability';

const requestLogger = createRequestLogger(); // middleware (request, next) ghi log request
setCorrelationId(generateCorrelationId());
getLogger().info('Xử lý yêu cầu');
```

## Trình xuất

- **Console**: `new ConsoleExporter()` — phát triển/debug
- **HTTP batch**: `new BatchExporter({ endpoint, headers?, batchSize? })` — gửi JSON tới collector OTLP/HTTP
- Tự viết `SpanExporter` với `export(spans)` và `shutdown()` để tích hợp Jaeger/Zipkin/OTLP khác.

## Xuất khẩu (tracing)

```typescript
export {
  initTracer,
  getTracer,
  trace,
  Tracer,
  ConsoleExporter,
  BatchExporter,
  AlwaysSampler,
  RatioSampler,
};
```
