# @galaxy-stack/orbit-observability

Truy vết kiểu OpenTelemetry, metric Prometheus và ghi log có cấu trúc kèm ID tương quan cho hệ thống phân tán.

::: tip
Để ghi log độc lập với transport và formatter, sử dụng [@galaxy-stack/orbit-logger](/packages/logger). Gói này cung cấp `Logger` gọn nhẹ với các helper **ID tương quan** cùng metric và primitive truy vết.
:::

## Cài đặt

```bash
bun add @galaxy-stack/orbit-observability
```

## Truy vết

### Thiết lập Tracer

Truy vết được nối trực tiếp bằng `Tracer` (hoặc helper toàn cục `initTracer`) — không có module kiểu Nest:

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
  exporter: new ConsoleExporter(),       // hoặc new BatchExporter({ endpoint, headers?, batchSize? })
  sampler: new RatioSampler(0.1),         // lấy mẫu 10% (hoặc new AlwaysSampler())
});

// Hoặc giữ instance riêng:
const localTracer = new Tracer({ serviceName: 'my-service' });
```

### Sử dụng Tracer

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

Phương thức `Tracer`: `startSpan(options)`, `withSpan(options, fn)` (tự kết thúc span và ghi status cho kết quả sync/async), `recordSpan(span)`, `getActiveSpan()`, `flush()`, `shutdown()`.

Phương thức `Span`: `setAttribute(key, value)`, `addEvent(name, attributes?)`, `setStatus({ code: 'unset' | 'ok' | 'error', message? })`, `end()`.

### Helper `trace()`

```typescript
import { trace } from '@galaxy-stack/orbit-observability';

// Dùng tracer đã đăng ký bởi initTracer()
const users = await trace('findAllUsers', async (span) => {
  span.setAttribute('users.count', 12);
  return this.repository.findAll();
});
```

Exporter: `ConsoleExporter`, `BatchExporter` (`{ endpoint, headers?, batchSize? }`); sampler: `AlwaysSampler`, `RatioSampler(ratio)`.

## Metric

### Thiết lập Registry

```typescript
import {
  MetricsRegistry,
  createMetricsEndpoint,
} from '@galaxy-stack/orbit-observability';

const registry = new MetricsRegistry();
registry.setDefaultLabels({ app: 'my-service', env: process.env.NODE_ENV ?? 'dev' });

// Phơi định dạng Prometheus từ mọi runtime kiểu fetch:
app.use(async (request, next) => { // GET /metrics → text/plain exposition
  if (new URL(request.url).pathname === '/metrics') return createMetricsEndpoint(registry)();
  return next();
});
```

### Tạo Metric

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
      help: 'Tổng số yêu cầu HTTP',
      labels: ['method', 'path', 'status'],
    });

    this.connections = registry.createGauge({
      name: 'active_connections',
      help: 'Kết nối đang hoạt động',
    });

    this.responseTime = registry.createHistogram({
      name: 'http_response_time_seconds',
      help: 'Thời gian phản hồi HTTP',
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
    return end; // gọi end() khi request hoàn tất
  }
}
```

Tùy chọn metric gồm `name`, `help`, và `labels` (tên nhãn). `Counter` có `inc(labels?, value?)`; `Gauge` có `set(labels, value)`, `inc(labels?, value?)`, `dec(labels?, value?)`; `Histogram` có `observe(labels, value)` và `startTimer(labels?)` (trả về hàm dừng). Mọi metric đều có `collect()` và `reset()`.

### Metric HTTP tích hợp

Gói đăng ký sẵn metric toàn cục trên `globalRegistry`:

- `http_requests_total` (`httpRequestsTotal`, nhãn `method`, `path`, `status`)
- `http_request_duration_seconds` (`httpRequestDuration`, nhãn `method`, `path`)
- `http_active_connections` (`activeConnections`)

Dùng `metricsMiddleware()` để ghi nhận tự động:

```typescript
import { metricsMiddleware, createMetricsEndpoint } from '@galaxy-stack/orbit-observability';

app.use(metricsMiddleware());
app.use(async (request, next) => { // serves globalRegistry on GET /metrics
  if (new URL(request.url).pathname === '/metrics') return createMetricsEndpoint()();
  return next();
});
```

Phương thức `MetricsRegistry`: `createCounter`, `createGauge`, `createHistogram`, `register(metric)`, `get(name)`, `collect()`, `toPrometheusFormat()`, `setDefaultLabels(labels)`, `reset()`, `clear()`.

### Hiển thị Prometheus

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

## Logger có ID tương quan

`Logger` là logger có cấu trúc theo mức, gắn ngữ cảnh và ID tương quan. Dùng `initLogger()` / `getLogger()` cho instance toàn tiến trình, hoặc tạo `new Logger(options)` cho từng module:

```typescript
import { initLogger, Logger } from '@galaxy-stack/orbit-observability';

const logger = initLogger({
  level: 'info',
  service: 'my-service',
  pretty: false, // true để in console dễ đọc
  output: (entry) => console.log(JSON.stringify(entry)),
});

const requestLogger = logger.child({ correlationId: 'abc-123', requestId: 'req-1' });
requestLogger.info('Người dùng đã đăng nhập', { userId: '123', email: 'user@example.com' });
```

Phương thức `Logger`: `trace`, `debug`, `info`, `warn`, `error`, `fatal` (`(message, data?)`), `child(context)`, `setContext(context)`. Helper: `getLogger()`, `log(level, message, data?)`.

`LoggerOptions`: `level` (`'trace' | 'debug' | 'info' | 'warn' | 'error' | 'fatal'`), `service`, `pretty`, `output`.

Entry JSON đầu ra:

```json
{
  "level": "info",
  "message": "Người dùng đã đăng nhập",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "service": "my-service",
  "correlationId": "abc-123",
  "requestId": "req-1",
  "userId": "123",
  "email": "user@example.com"
}
```

::: info
Để ghi log mục đích chung với transport, formatter và che dữ liệu, sử dụng [@galaxy-stack/orbit-logger](/packages/logger).
:::

## ID tương quan

```typescript
import {
  createRequestLogger,
  getLogger,
  generateCorrelationId,
  setCorrelationId,
  getCorrelationId,
  clearCorrelationId,
} from '@galaxy-stack/orbit-observability';

// Middleware HTTP: đọc/truyền header x-correlation-id và x-request-id
app.use(createRequestLogger(getLogger()));

// Theo dõi ID tương quan thủ công:
const id = generateCorrelationId();
const asyncId = setCorrelationId(id);
getCorrelationId(asyncId); // id
clearCorrelationId(asyncId);
```

## Xuất khẩu

```typescript
export {
  // Truy vết
  Tracer,
  initTracer,
  getTracer,
  trace,
  ConsoleExporter,
  BatchExporter,
  AlwaysSampler,
  RatioSampler,
  // Metric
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
  // Log & ID tương quan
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
