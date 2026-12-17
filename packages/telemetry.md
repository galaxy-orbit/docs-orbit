# @galaxy-stack/orbit-telemetry

Telemetry module for Orbit — Prometheus-compatible metrics, OpenTelemetry-style distributed tracing, and request instrumentation. (For the lighter, function-based observability primitives, see [@galaxy-stack/orbit-observability](/packages/observability); both packages are independent.)

## Installation

```bash
bun add @galaxy-stack/orbit-telemetry
```

## Metrics

### Setup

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

`MetricsModule.forRoot(options?)` is global by default (`isGlobal: true`) and provides `MetricsRegistry` (alias token `METRICS_REGISTRY`), `MetricsMiddleware`, `DefaultCollectors` and `METRICS_PATH`. `MetricsModuleOptions`: `{ path? (default '/metrics'), defaultLabels?, collectDefaultMetrics? (default true), collectInterval? (default 10000ms), middleware?: MetricsMiddlewareOptions, isGlobal? }`.

The module records `collectDefaultMetrics` process collectors on `OnModuleInit` and stops them on `OnModuleDestroy`, but **it does not mount an HTTP route**. Expose the exposition yourself using the injected registry:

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

### Default metrics

With `collectDefaultMetrics: true` the `DefaultCollectors` register process gauges (start time, uptime, resident memory, heap used/total, event-loop lag, Bun version info). `MetricsRegistry` methods: `createCounter`, `createGauge`, `createHistogram`, `getMetric(name)`, `getMetrics()`, `removeMetric(name)`, `setDefaultLabels`, `getDefaultLabels`, `collect()`, `getContentType()`, `resetAll()`, `clear()`.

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

- `Counter`: `inc(labels?, value?)` (rejects negative values), `get()`, `labels(labels).inc(value?)`
- `Gauge`: `set(labels | number, value?)`, `inc(labels?, value?)`, `dec(labels?, value?)`, `get()`, `labels(labels)`
- `Histogram`: `observe(labels | number, value?)`, `startTimer(labels?)` (returns a stop function), `labels(labels)`
- Duplicate names return the same metric; registering an existing name with a different type throws.

### Decorators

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

`@Counter`/`@Gauge`/`@Histogram` are property decorators initialized by `MetricsProvider` (extend it and inject `MetricsRegistry`; call `super(registry)`). `@Timed(histogramName?)` and `@Counted(counterName?, labels?)` wrap methods and record into `this.__metricsRegistry` — the class must expose a registry instance as `__metricsRegistry`.

### MetricsMiddleware

`MetricsMiddleware` is an injectable **Node/Express-style** middleware (`use(req, res, next)`), not a fetch `(request, next)` middleware, and it is not mounted automatically:

```typescript
const middleware = new MetricsMiddleware(registry, {
  middleware: { excludePaths: ['/health'], buckets: [0.01, 0.1, 1] },
});
// call middleware.use(req, res, next) only if your stack uses that signature
```

On Orbit's `Bun.serve` app, record metrics from your own fetch middleware or the controller above instead. `MetricsMiddlewareOptions`: `{ path?, excludePaths?, customLabels?(req), buckets? }`.

## Tracing

### Setup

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

`TracingModule.forRoot(options)` is global by default and provides/exports `Tracer` (alias token `TRACER`), `TRACER_OPTIONS` and `TracingMiddleware`. `TracingModuleOptions`: `{ serviceName, serviceVersion?, exporter?, sampler?, batchSize?, flushInterval?, middleware?: TracingMiddlewareOptions, isGlobal? }`.

The `Tracer` constructor takes `{ name, version?, exporter?, sampler?, batchSize?, flushInterval? }` (`TracingModule` maps `serviceName` → `name`). When an exporter is configured, the tracer flushes every `flushInterval` ms and on `flush()`/`shutdown()`.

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

- `tracer.startSpan(name, options?)` — `options`: `{ kind?, attributes?, startTime?, links?, parent? }`; returns a span with `setAttribute`, `setAttributes`, `addEvent`, `setStatus`, `updateName`, `end()`, `isRecording()`, `toReadonlySpan()`
- `tracer.startActiveSpan(name, options, fn)` — runs `fn(span)` inside the active context and ends the span automatically
- `tracer.getContextManager()` — `withAsync(span, fn)`, current-span access
- `tracer.flush()`, `tracer.shutdown()`
- `SpanKind`: `INTERNAL`, `SERVER`, `CLIENT`, `PRODUCER`, `CONSUMER`; `SpanStatusCode`: `UNSET`, `OK`, `ERROR`

### @Trace() decorator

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

The decorator reads `this.__tracer` (provided by `TracingProvider` or set manually). Without it, the method runs untraced and logs a warning outside production. `@TraceSpan(name, kind?)` is a shorthand.

### Context propagation

```typescript
import { extractContext, injectContext } from '@galaxy-stack/orbit-telemetry';

const parent = extractContext(request.headers); // W3C traceparent / tracestate
const headers = new Headers();
injectContext(span.spanContext, headers);
await fetch('http://other-service/api', { headers });
```

Helpers: `extractContext`, `injectContext`, `parseTraceparent`, `formatTraceparent`, `generateTraceId`, `generateSpanId`, `W3C_TRACEPARENT_HEADER`, `W3C_TRACESTATE_HEADER`.

`TracingMiddleware` / `createTracingMiddleware(tracer, options?)` create SERVER spans with HTTP attributes. `createTracingMiddleware` takes `(ctx: { request }, next)` — a Node-style context, not Orbit's fetch `(request, next)` signature — so wrap it if you want automatic HTTP spans:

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

### Exporters & samplers

- `ConsoleExporter({ prettyPrint? (default true), logLevel?: 'debug' | 'info' | 'log' })`
- `OTLPExporter({ endpoint, headers?, timeout? (default 10000ms), compression?, serviceName, serviceVersion? })` — POSTs OTLP JSON to `<endpoint>/v1/traces`
- Samplers: `AlwaysOnSampler`, `AlwaysOffSampler`, `ProbabilitySampler(p)`, `RateLimitingSampler(maxTracesPerSecond)`, `ParentBasedSampler(rootSampler?)`

## Exports

```typescript
// Metrics
export { MetricsModule, MetricsRegistry, MetricsMiddleware, DefaultCollectors, CounterMetric, GaugeMetric, HistogramMetric };
export { Counter, Gauge, Histogram, Timed, Counted, MetricsProvider, METRICS_PATH, METRICS_OPTIONS, METRICS_REGISTRY, METRIC_METADATA, METRICS_PROVIDER_FLAG };

// Tracing
export { TracingModule, Tracer, TracingMiddleware, TracingProvider, Span, ContextManager, createTracingMiddleware, TRACER, TRACER_OPTIONS, TRACE_CONTEXT, TRACE_METADATA };
export { Trace, TraceSpan, SpanKind, SpanStatusCode, ConsoleExporter, OTLPExporter, AlwaysOnSampler, AlwaysOffSampler, ProbabilitySampler, RateLimitingSampler, ParentBasedSampler };
export { extractContext, injectContext, parseTraceparent, formatTraceparent, generateTraceId, generateSpanId, W3C_TRACEPARENT_HEADER, W3C_TRACESTATE_HEADER };
```

For the simpler function-based observability API (`initTracer`, `Tracer.withSpan`, `MetricsRegistry`, `metricsMiddleware`, `createMetricsEndpoint`), see [@galaxy-stack/orbit-observability](/packages/observability) and guides [Tracing](/guide/tracing) / [Metrics](/guide/metrics).
