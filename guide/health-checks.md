# Health Checks

Monitor your application's health with built-in indicators.

## Installation

```bash
bun add @galaxy-stack/orbit-terminus
```

## Setup

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { TerminusModule } from '@galaxy-stack/orbit-terminus';

@Module({
  imports: [TerminusModule.forRoot()],
})
export class AppModule {}
```

`TerminusModule.forRoot(options?)` / `forRootAsync({ useFactory, inject?, imports? })` provides and exports `HealthCheckService`, `MemoryHealthIndicator`, `HttpHealthIndicator`, `DatabaseHealthIndicator`, plus `HEALTH_CHECK_SERVICE` and `TERMINUS_OPTIONS`.

## Health Controller

```typescript
import { Controller, Get } from '@galaxy-stack/orbit-core';
import {
  HealthCheckService,
  MemoryHealthIndicator,
  HttpHealthIndicator,
  DatabaseHealthIndicator,
} from '@galaxy-stack/orbit-terminus';

@Controller('health')
export class HealthController {
  constructor(
    private health: HealthCheckService,
    private memory: MemoryHealthIndicator,
    private http: HttpHealthIndicator,
    private database: DatabaseHealthIndicator,
  ) {}

  @Get()
  check() {
    return this.health.check('health', [
      () => this.memory.checkHeap('memory_heap', { heapUsedThreshold: 150 * 1024 * 1024 }),
      () => this.memory.checkRSS('memory_rss', { rssThreshold: 300 * 1024 * 1024 }),
      () => this.http.pingCheck('api', 'https://api.example.com/health'),
      () => this.database.pingCheck('database', this.dataSource),
    ]);
  }

  @Get('live')
  liveness() {
    return { status: 'ok' };
  }

  @Get('ready')
  readiness() {
    return this.health.check('readiness', [
      () => this.database.pingCheck('database', this.dataSource),
    ], { timeout: 5000 });
  }
}
```

`HealthCheckService.check(key, indicators, options?)` takes a `key` (used as the error bucket key when an indicator throws), an array of functions `() => Promise<HealthIndicatorResult>`, and `options?: { timeout?: number }` (default 10000ms). It returns a `Promise<HealthCheckResult>` with `status: 'ok' | 'error' | 'shutting_down'`, `info`, `error`, `details`. There is no `@HealthCheck()` decorator — return the result directly from the handler.

## Health Indicators

### Memory Indicator

`MemoryHealthIndicator`:

```typescript
// Check heap memory usage (< 150MB)
this.memory.checkHeap('memory_heap', { heapUsedThreshold: 150 * 1024 * 1024 });

// Check RSS memory usage (< 300MB)
this.memory.checkRSS('memory_rss', { rssThreshold: 300 * 1024 * 1024 });

// Default check (heap < 150MB)
this.memory.check('memory');
```

### HTTP Indicator

```typescript
// Check external service availability
this.http.pingCheck('api', 'https://api.example.com/health');

// With timeout
this.http.pingCheck('api', 'https://api.example.com/health', { timeout: 5000 });
```

### Database Indicator

`DatabaseHealthIndicator.pingCheck(key, connection, timeout?)` requires a connection object (e.g. `BunDataSource`) exposing `query()`, `ping()` or `isInitialized`:

```typescript
// Simple ping check
this.database.pingCheck('database', this.dataSource);

// With timeout (ms)
this.database.pingCheck('database', this.dataSource, 3000);
```

### Custom Indicators

`HealthIndicator` is an abstract class with `protected getStatus(key, isHealthy, data?)` and `abstract check(key): Promise<HealthIndicatorResult>`. There is no `HealthCheckError` — return `getStatus(key, false, { message })` (or throw and let `HealthCheckService` mark it `down`):

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { HealthIndicator, type HealthIndicatorResult } from '@galaxy-stack/orbit-terminus';

@Injectable()
export class QueueHealthIndicator extends HealthIndicator {
  constructor(private queueService: QueueService) {
    super();
  }

  async check(key: string): Promise<HealthIndicatorResult> {
    const queueSize = await this.queueService.getSize();
    const isHealthy = queueSize < 1000;

    return this.getStatus(key, isHealthy, {
      message: isHealthy ? undefined : 'Queue is overloaded',
      details: { queueSize },
    });
  }
}
```

## Response Format

`HealthCheckService.check()` returns an object (`status`, `info`, `error`, `details`) which core serializes to JSON:

```json
{
  "status": "ok",
  "info": {
    "database": { "status": "up", "details": { "responseTime": "2ms" } },
    "memory_heap": { "status": "up", "details": { "heapUsed": "42.10 MB" } }
  },
  "details": {
    "database": { "status": "up", "details": { "responseTime": "2ms" } },
    "memory_heap": { "status": "up", "details": { "heapUsed": "42.10 MB" } }
  }
}
```

When unhealthy, `down` entries sit in `error` and `details`, and `status` is `"error"`.

## Kubernetes Integration

```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 3000
  initialDelaySeconds: 10
  periodSeconds: 5

readinessProbe:
  httpGet:
    path: /health/ready
    port: 3000
  initialDelaySeconds: 5
  periodSeconds: 5
```

## Graceful Shutdown

```typescript
import { OnApplicationShutdown } from '@galaxy-stack/orbit-core';

@Injectable()
export class AppService implements OnApplicationShutdown {
  async onApplicationShutdown(signal?: string) {
    console.log('Received shutdown signal:', signal);
  }
}
```

Call `healthCheckService.setShuttingDown()` so subsequent checks return `status: 'shutting_down'`. Note: `TerminusModule` does not call it automatically — do it in your own `onApplicationShutdown` hook (and note that the pipeline runs `OnApplicationShutdown` after the server has stopped accepting requests).

## Exports

```typescript
export {
  TerminusModule,
  HealthCheckService,
  HealthIndicator,
  MemoryHealthIndicator,
  HttpHealthIndicator,
  DatabaseHealthIndicator,
  TERMINUS_OPTIONS,
  HEALTH_CHECK_SERVICE,
};
```
