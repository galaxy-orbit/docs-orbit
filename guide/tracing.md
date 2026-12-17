# Distributed Tracing

OpenTelemetry-based tracing with `@galaxy-stack/orbit-observability`.

## Setup

`@galaxy-stack/orbit-observability` has no `ObservabilityModule`; initialize the tracer with `initTracer()` before calling `getTracer()`/`trace()`:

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

`TracerOptions`: `{ serviceName, serviceVersion?, environment?, exporter?: SpanExporter, sampler?: Sampler }`. `BatchExporter` sends batched JSON `{ spans: [...] }` to `endpoint`; `ConsoleExporter` prints each span as JSON; `AlwaysSampler`/`RatioSampler(ratio)` control sampling. The tracer flushes every 5 seconds while an exporter is configured.

## Custom Spans

`getTracer()` returns the global tracer; `trace(name, fn)` runs `fn` inside a self-ending span. The tracer exposes `startSpan(options)` and `withSpan(options, fn)`:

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

`SpanOptions`: `{ name, kind?, attributes?, parentContext? }`; `SpanKind`: `'internal' | 'server' | 'client' | 'producer' | 'consumer'`. `Span` has `setAttribute`, `addEvent`, `setStatus({ code: 'unset' | 'ok' | 'error', message? })`, `end()`. The tracer has `getActiveSpan()`, `flush()`, `shutdown()`.

There is no `@Span()` decorator or `@InjectTracer()` — get the tracer via `getTracer()` or inject the `Tracer` instance (e.g. provider `{ provide: Tracer, useFactory: getTracer }`).

## Recording Errors

```typescript
try {
  await this.riskyOperation();
} catch (error) {
  const span = this.tracer.getActiveSpan();
  span?.setStatus({ code: 'error', message: (error as Error).message });
  throw error;
}
```

## Logging with correlation

The observability logger provides `createRequestLogger` / `getLogger` / `log` plus correlation helpers `generateCorrelationId`, `getCorrelationId`, `setCorrelationId`, `clearCorrelationId`, `Logger`, `initLogger`:

```typescript
import {
  createRequestLogger,
  generateCorrelationId,
  setCorrelationId,
  getLogger,
} from '@galaxy-stack/orbit-observability';

const requestLogger = createRequestLogger(getLogger()); // middleware (request, next) logging each request
app.use(requestLogger);

setCorrelationId(generateCorrelationId());
getLogger().info('Handling request');
```

## Exporters

- **Console**: `new ConsoleExporter()` — development/debug
- **HTTP batch**: `new BatchExporter({ endpoint, headers?, batchSize? })` — sends JSON to an OTLP/HTTP collector
- Implement `SpanExporter` with `export(spans)` and `shutdown()` to integrate Jaeger/Zipkin/OTLP.

## Exports (tracing)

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
