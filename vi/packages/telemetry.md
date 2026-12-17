# @galaxy-stack/orbit-telemetry

Module telemetry cho Orbit — metric tương thích Prometheus, truy vết phân tán kiểu OpenTelemetry và đo request. (Với primitive observability nhẹ dạng hàm, xem [@galaxy-stack/orbit-observability](/vi/packages/observability); hai package độc lập.)

## Cài đặt

```bash
bun add @galaxy-stack/orbit-telemetry
```

## Metrics

### Thiết lập

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { MetricsModule } from '@galaxy-stack/orbit-telemetry';

@Module({
  imports: [
    MetricsModule.forRoot({
      path: '/metrics',
      collectDefaultMetrics: true,
      defaultLabels: { app: 'my-service', env: 'production' },
    }),
  ],
})
export class AppModule {}
```

`MetricsModule.forRoot(options?)` toàn cục theo mặc định (`isGlobal: true`), cung cấp `MetricsRegistry` (token alias `METRICS_REGISTRY`), `MetricsMiddleware`, `DefaultCollectors` và `METRICS_PATH`. `MetricsModuleOptions`: `{ path? (mặc định '/metrics'), defaultLabels?, collectDefaultMetrics? (mặc định true), collectInterval? (mặc định 10000ms), middleware?: MetricsMiddlewareOptions, isGlobal? }`.

Module ghi collector tiến trình khi `OnModuleInit` (nếu `collectDefaultMetrics`) và dừng khi `OnModuleDestroy`, nhưng **không tự mount route HTTP**. Hãy tự expose exposition bằng registry được inject:

```typescript
import { Module, Controller, Get } from '@galaxy-stack/orbit-core';
import { MetricsModule, MetricsRegistry } from '@galaxy-stack/orbit-telemetry';

@Controller('metrics')
export class MetricsController {
  constructor(private readonly registry: MetricsRegistry) {}

  @Get()
  scrape() {
    return this.registry.collect(); // text/plain; version=0.0.4
  }
}

@Module({
  imports: [MetricsModule.forRoot()],
  controllers: [MetricsController],
})
export class AppModule {}
```

### Metric mặc định

Với `collectDefaultMetrics: true`, `DefaultCollectors` đăng ký gauge tiến trình (thời gian start, uptime, RSS, heap used/total, event-loop lag, phiên bản Bun). Phương thức `MetricsRegistry`: `createCounter`, `createGauge`, `createHistogram`, `getMetric(name)`, `getMetrics()`, `removeMetric(name)`, `setDefaultLabels`, `getDefaultLabels`, `collect()`, `getContentType()`, `resetAll()`, `clear()`.

### Counter, Gauge, Histogram

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { MetricsRegistry } from '@galaxy-stack/orbit-telemetry';

@Injectable()
export class MetricsCollector {
  private readonly requests;
  private readonly connections;
  private readonly duration;

  constructor(registry: MetricsRegistry) {
    this.requests = registry.createCounter({
      name: 'http_requests_total',
      help: 'Total HTTP requests',
      labelNames: ['method', 'route', 'status_code'],
    });
    this.connections = registry.createGauge({ name: 'active_connections', help: 'Active connections' });
    this.duration = registry.createHistogram({
      name: 'http_request_duration_seconds',
      help: 'Request duration',
      labelNames: ['method', 'route'],
      buckets: [0.01, 0.05, 0.1, 0.5, 1, 5],
    });
  }

  record(method: string, route: string, status: number, seconds: number) {
    this.requests.inc({ method, route, status_code: String(status) });
    this.duration.observe({ method, route }, seconds);
  }
}
```

- `Counter`: `inc(labels?, value?)` (từ chối giá trị âm), `get()`, `labels(labels).inc(value?)`
- `Gauge`: `set(labels | number, value?)`, `inc(labels?, value?)`, `dec(labels?, value?)`, `get()`, `labels(labels)`
- `Histogram`: `observe(labels | number, value?)`, `startTimer(labels?)` (trả hàm dừng), `labels(labels)`
- Trùng tên trả cùng metric; đăng ký lại cùng tên khác kiểu sẽ ném lỗi.

### Decorator

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { Counter, Gauge, Histogram, Timed, Counted } from '@galaxy-stack/orbit-telemetry';

@Injectable()
export class OrderService {
  @Counter({ name: 'orders_created_total', help: 'Orders created' })
  private ordersCreated: any;

  @Histogram({ name: 'order_process_seconds', help: 'Order processing time' })
  private processTime: any;

  @Timed('order_process_seconds')
  async process() { /* ... */ }

  @Counted('orders_created_total')
  create() { /* ... */ }
}
```

`@Counter`/`@Gauge`/`@Histogram` là decorator thuộc tính được `MetricsProvider` khởi tạo (kế thừa và inject `MetricsRegistry`; gọi `super(registry)`). `@Timed(histogramName?)` và `@Counted(counterName?, labels?)` bọc method và ghi vào `this.__metricsRegistry` — lớp cần có registry instance ở `__metricsRegistry`.

### MetricsMiddleware

`MetricsMiddleware` là middleware injectable **kiểu Node/Express** (`use(req, res, next)`), không phải fetch `(request, next)`, và không được mount tự động:

```typescript
const middleware = new MetricsMiddleware(registry, {
  middleware: { excludePaths: ['/health'], buckets: [0.01, 0.1, 1] },
});
// chỉ gọi middleware.use(req, res, next) nếu stack của bạn dùng chữ ký đó
```

Trên app `Bun.serve` của Orbit, hãy ghi metric từ fetch middleware của bạn hoặc controller ở trên. `MetricsMiddlewareOptions`: `{ path?, excludePaths?, customLabels?(req), buckets? }`.

## Truy vết

### Thiết lập

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import {
  TracingModule,
  ConsoleExporter,
  OTLPExporter,
  ProbabilitySampler,
} from '@galaxy-stack/orbit-telemetry';

@Module({
  imports: [
    TracingModule.forRoot({
      serviceName: 'my-service',
      serviceVersion: '1.0.0',
      exporter: process.env.NODE_ENV === 'production'
        ? new OTLPExporter({ endpoint: 'http://localhost:4318', serviceName: 'my-service' })
        : new ConsoleExporter({ prettyPrint: true }),
      sampler: new ProbabilitySampler(0.1),
      batchSize: 100,
      flushInterval: 5000,
    }),
  ],
})
export class AppModule {}
```

`TracingModule.forRoot(options)` toàn cục theo mặc định, cung cấp/export `Tracer` (token alias `TRACER`), `TRACER_OPTIONS` và `TracingMiddleware`. `TracingModuleOptions`: `{ serviceName, serviceVersion?, exporter?, sampler?, batchSize?, flushInterval?, middleware?: TracingMiddlewareOptions, isGlobal? }`.

Constructor `Tracer` nhận `{ name, version?, exporter?, sampler?, batchSize?, flushInterval? }` (`TracingModule` map `serviceName` → `name`). Khi có exporter, tracer flush mỗi `flushInterval` ms và khi `flush()`/`shutdown()`.

### Span API

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { Tracer, SpanKind, SpanStatusCode } from '@galaxy-stack/orbit-telemetry';

@Injectable()
export class OrderService {
  constructor(private readonly tracer: Tracer) {}

  async processOrder(orderId: string) {
    return this.tracer.startActiveSpan('processOrder', {
      kind: SpanKind.INTERNAL,
      attributes: { 'order.id': orderId },
    }, async (span) => {
      try {
        const order = await this.validateOrder(orderId);
        span.setStatus({ code: SpanStatusCode.OK });
        return order;
      } catch (error) {
        span.setStatus({ code: SpanStatusCode.ERROR, message: (error as Error).message });
        span.setAttribute('error.type', (error as Error).name);
        throw error;
      }
    });
  }
}
```

- `tracer.startSpan(name, options?)` — `options`: `{ kind?, attributes?, startTime?, links?, parent? }`; trả span với `setAttribute`, `setAttributes`, `addEvent`, `setStatus`, `updateName`, `end()`, `isRecording()`, `toReadonlySpan()`
- `tracer.startActiveSpan(name, options, fn)` — chạy `fn(span)` trong context active và tự kết thúc span
- `tracer.getContextManager()` — `withAsync(span, fn)`, truy cập span hiện tại
- `tracer.flush()`, `tracer.shutdown()`
- `SpanKind`: `INTERNAL`, `SERVER`, `CLIENT`, `PRODUCER`, `CONSUMER`; `SpanStatusCode`: `UNSET`, `OK`, `ERROR`

### Decorator @Trace()

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { TracingProvider, Tracer, Trace, SpanKind } from '@galaxy-stack/orbit-telemetry';

@Injectable()
export class PaymentService extends TracingProvider {
  constructor(tracer: Tracer) {
    super(tracer);
  }

  @Trace({ kind: SpanKind.CLIENT })
  async chargeCard(amount: number) {
    return this.gateway.charge(amount);
  }

  @Trace({ name: 'payment.refund' })
  async refund(transactionId: string) {
    return this.gateway.refund(transactionId);
  }
}
```

Decorator đọc `this.__tracer` (do `TracingProvider` cung cấp hoặc gán thủ công). Nếu không có, method chạy không trace và cảnh báo ngoài production. `@TraceSpan(name, kind?)` là dạng viết tắt.

### Lan truyền context

```typescript
import { extractContext, injectContext } from '@galaxy-stack/orbit-telemetry';

const parent = extractContext(request.headers); // W3C traceparent / tracestate
const headers = new Headers();
injectContext(span.spanContext, headers);
await fetch('http://other-service/api', { headers });
```

Helper: `extractContext`, `injectContext`, `parseTraceparent`, `formatTraceparent`, `generateTraceId`, `generateSpanId`, `W3C_TRACEPARENT_HEADER`, `W3C_TRACESTATE_HEADER`.

`TracingMiddleware` / `createTracingMiddleware(tracer, options?)` tạo span SERVER kèm thuộc tính HTTP. `createTracingMiddleware` nhận `(ctx: { request }, next)` — context kiểu Node, không phải fetch `(request, next)` của Orbit — nên hãy bọc nếu muốn span HTTP tự động:

```typescript
import { createTracingMiddleware } from '@galaxy-stack/orbit-telemetry';

const traceMiddleware = createTracingMiddleware(tracer, { excludePaths: ['/health'] });

app.use(async (request, next) => {
  let response!: Response;
  await traceMiddleware({ request }, async () => { response = await next(); });
  return response;
});
```

`TracingMiddlewareOptions`: `{ excludePaths?, includeHeaders? }`.

### Exporter & sampler

- `ConsoleExporter({ prettyPrint? (mặc định true), logLevel?: 'debug' | 'info' | 'log' })`
- `OTLPExporter({ endpoint, headers?, timeout? (mặc định 10000ms), compression?, serviceName, serviceVersion? })` — POST OTLP JSON tới `<endpoint>/v1/traces`
- Sampler: `AlwaysOnSampler`, `AlwaysOffSampler`, `ProbabilitySampler(p)`, `RateLimitingSampler(maxTracesPerSecond)`, `ParentBasedSampler(rootSampler?)`

## Xuất khẩu

```typescript
// Metrics
export { MetricsModule, MetricsRegistry, MetricsMiddleware, DefaultCollectors, CounterMetric, GaugeMetric, HistogramMetric };
export { Counter, Gauge, Histogram, Timed, Counted, MetricsProvider, METRICS_PATH, METRICS_OPTIONS, METRICS_REGISTRY, METRIC_METADATA, METRICS_PROVIDER_FLAG };

// Tracing
export { TracingModule, Tracer, TracingMiddleware, TracingProvider, Span, ContextManager, createTracingMiddleware, TRACER, TRACER_OPTIONS, TRACE_CONTEXT, TRACE_METADATA };
export { Trace, TraceSpan, SpanKind, SpanStatusCode, ConsoleExporter, OTLPExporter, AlwaysOnSampler, AlwaysOffSampler, ProbabilitySampler, RateLimitingSampler, ParentBasedSampler };
export { extractContext, injectContext, parseTraceparent, formatTraceparent, generateTraceId, generateSpanId, W3C_TRACEPARENT_HEADER, W3C_TRACESTATE_HEADER };
```

Với API observability dạng hàm đơn giản hơn (`initTracer`, `Tracer.withSpan`, `MetricsRegistry`, `metricsMiddleware`, `createMetricsEndpoint`), xem [@galaxy-stack/orbit-observability](/vi/packages/observability) và hướng dẫn [Truy vết](/vi/guide/tracing) / [Metric](/vi/guide/metrics).
