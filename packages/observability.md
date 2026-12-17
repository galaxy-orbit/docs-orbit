# @galaxy-stack/orbit-observability

OpenTelemetry-style tracing, Prometheus metrics, and correlation-aware structured logging primitives for distributed systems.

::: tip
For standalone logging with transports and formatters, use [@galaxy-stack/orbit-logger](/packages/logger). This package provides a lightweight `Logger` with **correlation ID** helpers plus metrics and tracing primitives.
:::

## Installation

```bash
bun add @galaxy-stack/orbit-observability
```

## Tracing

### Tracer setup

Tracing is wired directly with `Tracer` (or the global `initTracer` helper) — there is no Nest-style module:

```typescript
import {
  Tracer,
  ConsoleExporter,
  RatioSampler,
  initTracer,
} from '@galaxy-stack/orbit-observability';

const tracer = initTracer({
  serviceName: 'my-service',
  serviceVersion: '1.0.0',
  environment: process.env.NODE_ENV,
  exporter: new ConsoleExporter(),       // or new BatchExporter({ endpoint, headers?, batchSize? })
  sampler: new RatioSampler(0.1),         // sample 10% (or new AlwaysSampler())
});

// Or keep a local instance:
const localTracer = new Tracer({ serviceName: 'my-service' });
```

### Using Tracer

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { Tracer, Span } from '@galaxy-stack/orbit-observability';

@Injectable()
export class UserService {
  constructor(private tracer: Tracer) {}

  async findUser(id: string) {
    return this.tracer.withSpan({ name: 'findUser' }, async (span: Span) => {
      span.setAttribute('user.id', id);

      try {
        const user = await this.repository.findById(id);
        span.setStatus({ code: 'ok' });
        return user;
      } catch (error) {
        span.setStatus({ code: 'error', message: (error as Error).message });
        throw error;
      }
    });
  }
}
```

`Tracer` methods: `startSpan(options)`, `withSpan(options, fn)` (auto-ends the span and records status for sync/async results), `recordSpan(span)`, `getActiveSpan()`, `flush()`, `shutdown()`.

`Span` methods: `setAttribute(key, value)`, `addEvent(name, attributes?)`, `setStatus({ code: 'unset' | 'ok' | 'error', message? })`, `end()`.

### The `trace()` helper

```typescript
import { trace } from '@galaxy-stack/orbit-observability';

// Uses the tracer registered by initTracer()
const users = await trace('findAllUsers', async (span) => {
  span.setAttribute('users.count', 12);
  return this.repository.findAll();
});
```

Exporters: `ConsoleExporter`, `BatchExporter` (`{ endpoint, headers?, batchSize? }`); samplers: `AlwaysSampler`, `RatioSampler(ratio)`.

## Metrics

### Registry setup

```typescript
import {
  MetricsRegistry,
  createMetricsEndpoint,
} from '@galaxy-stack/orbit-observability';

const registry = new MetricsRegistry();
registry.setDefaultLabels({ app: 'my-service', env: process.env.NODE_ENV ?? 'dev' });

// Expose Prometheus format from any fetch-style runtime:
app.use(async (request, next) => { // GET /metrics → text/plain exposition
  if (new URL(request.url).pathname === '/metrics') return createMetricsEndpoint(registry)();
  return next();
});
```

### Creating Metrics

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { Counter, Gauge, Histogram, MetricsRegistry } from '@galaxy-stack/orbit-observability';

@Injectable()
export class MetricsCollector {
  private requestCounter: Counter;
  private connections: Gauge;
  private responseTime: Histogram;

  constructor(private registry: MetricsRegistry) {
    this.requestCounter = registry.createCounter({
      name: 'http_requests_total',
      help: 'Total HTTP requests',
      labels: ['method', 'path', 'status'],
    });

    this.connections = registry.createGauge({
      name: 'active_connections',
      help: 'Active connections',
    });

    this.responseTime = registry.createHistogram({
      name: 'http_response_time_seconds',
      help: 'HTTP response time',
      buckets: [0.01, 0.05, 0.1, 0.5, 1, 5],
    });
  }

  recordRequest(method: string, path: string, status: number) {
    this.requestCounter.inc({ method, path, status: String(status) });
  }

  recordResponseTime(labels: { method: string; path: string }, duration: number) {
    this.responseTime.observe(labels, duration);
  }

  startTimer(labels: { method: string; path: string }) {
    const end = this.responseTime.startTimer(labels);
    return end; // call end() when the request finishes
  }
}
```

Metric option fields are `name`, `help`, and `labels` (label names). `Counter` exposes `inc(labels?, value?)`; `Gauge` exposes `set(labels, value)`, `inc(labels?, value?)`, `dec(labels?, value?)`; `Histogram` exposes `observe(labels, value)` and `startTimer(labels?)` (returns a stop function). All metrics expose `collect()` and `reset()`.

### Built-in HTTP metrics

The package registers global metrics on `globalRegistry`:

- `http_requests_total` (`httpRequestsTotal`, labels `method`, `path`, `status`)
- `http_request_duration_seconds` (`httpRequestDuration`, labels `method`, `path`)
- `http_active_connections` (`activeConnections`)

Use `metricsMiddleware()` to record them automatically:

```typescript
import { metricsMiddleware, createMetricsEndpoint } from '@galaxy-stack/orbit-observability';

app.use(metricsMiddleware());
app.use(async (request, next) => { // serves globalRegistry on GET /metrics
  if (new URL(request.url).pathname === '/metrics') return createMetricsEndpoint()();
  return next();
});
```

`MetricsRegistry` methods: `createCounter`, `createGauge`, `createHistogram`, `register(metric)`, `get(name)`, `collect()`, `toPrometheusFormat()`, `setDefaultLabels(labels)`, `reset()`, `clear()`.

### Prometheus Exposition

```text
# HELP http_requests_total Total number of HTTP requests
# TYPE http_requests_total counter
http_requests_total{app="my-service",method="GET",path="/users",status="200"} 1234

# HELP http_request_duration_seconds HTTP request duration in seconds
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{method="GET",path="/users",le="0.05"} 500
http_request_duration_seconds_sum{method="GET",path="/users"} 45.67
http_request_duration_seconds_count{method="GET",path="/users"} 1000
```

## Correlation-Aware Logger

`Logger` is a leveled structured logger that attaches context and correlation IDs. Use `initLogger()` / `getLogger()` for a process-wide instance, or construct `new Logger(options)` per module:

```typescript
import { initLogger, Logger } from '@galaxy-stack/orbit-observability';

const logger = initLogger({
  level: 'info',
  service: 'my-service',
  pretty: false, // true for human-readable console output
  output: (entry) => console.log(JSON.stringify(entry)),
});

const requestLogger = logger.child({ correlationId: 'abc-123', requestId: 'req-1' });
requestLogger.info('User logged in', { userId: '123', email: 'user@example.com' });
```

`Logger` methods: `trace`, `debug`, `info`, `warn`, `error`, `fatal` (`(message, data?)`), `child(context)`, `setContext(context)`. Helpers: `getLogger()`, `log(level, message, data?)`.

`LoggerOptions`: `level` (`'trace' | 'debug' | 'info' | 'warn' | 'error' | 'fatal'`), `service`, `pretty`, `output`.

JSON output entry:

```json
{
  "level": "info",
  "message": "User logged in",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "service": "my-service",
  "correlationId": "abc-123",
  "requestId": "req-1",
  "userId": "123",
  "email": "user@example.com"
}
```

::: info
For general-purpose logging with transports, formatters and redaction, use [@galaxy-stack/orbit-logger](/packages/logger).
:::

## Correlation IDs

```typescript
import {
  createRequestLogger,
  getLogger,
  generateCorrelationId,
  setCorrelationId,
  getCorrelationId,
  clearCorrelationId,
} from '@galaxy-stack/orbit-observability';

// HTTP middleware: reads/propagates x-correlation-id and x-request-id headers
app.use(createRequestLogger(getLogger()));

// Manual correlation tracking:
const id = generateCorrelationId();
const asyncId = setCorrelationId(id);
getCorrelationId(asyncId); // id
clearCorrelationId(asyncId);
```

## Exports

```typescript
export {
  // Tracing
  Tracer,
  initTracer,
  getTracer,
  trace,
  ConsoleExporter,
  BatchExporter,
  AlwaysSampler,
  RatioSampler,
  // Metrics
  MetricsRegistry,
  globalRegistry,
  Counter,
  Gauge,
  Histogram,
  httpRequestsTotal,
  httpRequestDuration,
  activeConnections,
  metricsMiddleware,
  createMetricsEndpoint,
  // Logging & correlation
  Logger,
  initLogger,
  getLogger,
  log,
  createRequestLogger,
  generateCorrelationId,
  setCorrelationId,
  getCorrelationId,
  clearCorrelationId,
};
```
