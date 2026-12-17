# Prometheus Metrics

Expose metrics for monitoring with `@galaxy-stack/orbit-observability`.

## Setup

`@galaxy-stack/orbit-observability` exports registries/metrics/logger as functions and classes; there is no `ObservabilityModule`. Register middleware and the metrics endpoint manually:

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

## Built-in Metrics

`metricsMiddleware()` increments these metrics in `globalRegistry`:

- `http_requests_total` (Counter, labels `method`, `path`, `status`) — total HTTP requests
- `http_request_duration_seconds` (Histogram, labels `method`, `path`) — request duration
- `http_active_connections` (Gauge) — active connections

`createMetricsEndpoint(registry?)` returns an async function producing a `text/plain` Prometheus response (`registry.toPrometheusFormat()`).

## Custom Counters

`MetricsRegistry` exposes `createCounter(options)`, `createGauge(options)`, `createHistogram(options)`, `get(name)`, `collect()`, `toPrometheusFormat()`, `reset()`, `setDefaultLabels(labels)`. You can inject `globalRegistry` by exporting it from a provider, or use it directly:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { MetricsRegistry, globalRegistry } from '@galaxy-stack/orbit-observability';

@Injectable()
export class OrdersService {
  private ordersCounter = globalRegistry.createCounter({
    name: 'orders_total',
    help: 'Total number of orders',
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

For pure DI, register a provider in a module:

```typescript
@Module({
  providers: [
    { provide: MetricsRegistry, useValue: globalRegistry },
  ],
  exports: [MetricsRegistry],
})
export class MetricsModule {}
```

Then `constructor(private metrics: MetricsRegistry)` works. There is no `@InjectMetrics()` decorator or `MetricsService` — `MetricsRegistry` is the metrics manager class.

## Histograms

```typescript
private responseTime = this.metrics.createHistogram({
  name: 'external_api_duration_seconds',
  help: 'External API call duration',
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

`Histogram` exposes `observe(labels, value)` and `startTimer(labels)` (returns a stop function measuring seconds). `Counter` has `inc(labels?, value?)`; `Gauge` has `set(labels, value)`, `inc(labels?, value?)`, `dec(labels?, value?)`.

## Gauges

```typescript
private activeConnections = this.metrics.createGauge({
  name: 'websocket_connections_active',
  help: 'Active WebSocket connections',
});

onConnect() {
  this.activeConnections.inc();
}

onDisconnect() {
  this.activeConnections.dec();
}
```

## Other Exports

- `Metric`, `MetricOptions`, `MetricValue`, `MetricType`, `HistogramOptions`
- `Counter`, `Gauge`, `Histogram`, `MetricsRegistry`, `globalRegistry`
- `httpRequestsTotal`, `httpRequestDuration`, `activeConnections`
- `metricsMiddleware`, `createMetricsEndpoint`
