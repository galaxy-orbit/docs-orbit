# Số liệu Prometheus

Hiển thị số liệu để giám sát với `@galaxy-stack/orbit-observability`.

## Thiết lập

`@galaxy-stack/orbit-observability` export các registry/metric/logger dạng hàm và lớp, không có `ObservabilityModule`. Hãy đăng ký middleware và endpoint metrics thủ công:

```typescript
import { BunFactory } from '@galaxy-stack/orbit-core';
import {
  metricsMiddleware,
  createMetricsEndpoint,
  globalRegistry,
} from '@galaxy-stack/orbit-observability';

const app = await BunFactory.create(AppModule);

globalRegistry.setDefaultLabels({
  app: 'my-service',
  env: process.env.NODE_ENV ?? 'development',
});

app.use(metricsMiddleware());

app.use(async (request, next) => {
  if (new URL(request.url).pathname === '/metrics') {
    return createMetricsEndpoint()();
  }
  return next();
});

await app.listen();
```

## Số liệu tích hợp

`metricsMiddleware()` tăng các số liệu sau trong `globalRegistry`:

- `http_requests_total` (Counter, labels `method`, `path`, `status`) — Tổng số yêu cầu HTTP
- `http_request_duration_seconds` (Histogram, labels `method`, `path`) — Biểu đồ thời gian yêu cầu
- `http_active_connections` (Gauge) — Số kết nối đang hoạt động

`createMetricsEndpoint(registry?)` trả về hàm async tạo `Response` text/plain theo định dạng Prometheus (`registry.toPrometheusFormat()`).

## Bộ đếm tùy chỉnh

`MetricsRegistry` có `createCounter(options)`, `createGauge(options)`, `createHistogram(options)`, `get(name)`, `collect()`, `toPrometheusFormat()`, `reset()`, `setDefaultLabels(labels)`. Có thể inject `globalRegistry` bằng cách export nó từ một provider, hoặc dùng trực tiếp:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { MetricsRegistry, globalRegistry } from '@galaxy-stack/orbit-observability';

@Injectable()
export class OrdersService {
  private ordersCounter = globalRegistry.createCounter({
    name: 'orders_total',
    help: 'Tổng số đơn hàng',
    labels: ['status'],
  });

  constructor(private metrics: MetricsRegistry = globalRegistry) {}

  async createOrder(data: CreateOrderDto) {
    const order = await this.ordersRepo.create(data);
    this.ordersCounter.inc({ status: 'created' });
    return order;
  }
}
```

Nếu muốn dùng DI thuần, đăng ký provider trong module:

```typescript
@Module({
  providers: [
    { provide: MetricsRegistry, useValue: globalRegistry },
  ],
  exports: [MetricsRegistry],
})
export class MetricsModule {}
```

Sau đó `constructor(private metrics: MetricsRegistry)` hoạt động bình thường. Không có decorator `@InjectMetrics()` hay `MetricsService` — `MetricsRegistry` là lớp quản lý số liệu.

## Biểu đồ Histogram

```typescript
private responseTime = this.metrics.createHistogram({
  name: 'external_api_duration_seconds',
  help: 'Thời gian gọi API bên ngoài',
  labels: ['endpoint'],
  buckets: [0.1, 0.5, 1, 2, 5],
});

async callExternalApi() {
  const timer = this.responseTime.startTimer({ endpoint: '/users' });
  const result = await fetch('https://api.example.com/users');
  timer();
  return result;
}
```

`Histogram` có `observe(labels, value)` và `startTimer(labels)` (trả về hàm dừng tính giây). `Counter` có `inc(labels?, value?)`; `Gauge` có `set(labels, value)`, `inc(labels?, value?)`, `dec(labels?, value?)`.

## Đồng hồ đo (Gauges)

```typescript
private activeConnections = this.metrics.createGauge({
  name: 'websocket_connections_active',
  help: 'Số kết nối WebSocket hoạt động',
});

onConnect() {
  this.activeConnections.inc();
}

onDisconnect() {
  this.activeConnections.dec();
}
```

## Các phần export khác

- `Metric`, `MetricOptions`, `MetricValue`, `MetricType`, `HistogramOptions`
- `Counter`, `Gauge`, `Histogram`, `MetricsRegistry`, `globalRegistry`
- `httpRequestsTotal`, `httpRequestDuration`, `activeConnections`
- `metricsMiddleware`, `createMetricsEndpoint`
