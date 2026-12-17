# @galaxy-stack/orbit-terminus

Health check module with indicators for monitoring.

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

`TerminusModule.forRoot(options?)` / `TerminusModule.forRootAsync({ useFactory, inject?, imports? })` is global and provides/exports `HealthCheckService` (alias token `HEALTH_CHECK_SERVICE`), `MemoryHealthIndicator`, `HttpHealthIndicator`, `DatabaseHealthIndicator`, `TERMINUS_OPTIONS`. Options: `{ endpoints?: TerminusEndpoint[], gracefulShutdownTimeout?: number }` (currently metadata only — endpoints are not auto-mounted; register your own controller).

## Health Controller

`HealthCheckService.check(key, indicators, options?)` accepts an error-bucket key, an array of indicator callbacks and optional `{ timeout? }` (ms, default 10000). It resolves to a `HealthCheckResult`:

```typescript
import { Controller, Get } from '@galaxy-stack/orbit-core';
import {
  HealthCheckService,
  MemoryHealthIndicator,
  HttpHealthIndicator,
} from '@galaxy-stack/orbit-terminus';

@Controller('health')
export class HealthController {
  constructor(
    private health: HealthCheckService,
    private memory: MemoryHealthIndicator,
    private http: HttpHealthIndicator,
  ) {}

  @Get()
  check() {
    return this.health.check('health', [
      () => this.memory.checkHeap('memory_heap', { heapUsedThreshold: 300 * 1024 * 1024 }),
      () => this.memory.checkRSS('memory_rss', { rssThreshold: 500 * 1024 * 1024 }),
      () => this.http.pingCheck('api', 'https://api.example.com/health'),
    ]);
  }
}
```

`MemoryHealthIndicator`: `checkHeap(key, { heapUsedThreshold? })` (default 150 MB), `checkRSS(key, { rssThreshold? })` (default 300 MB), `check(key)` (heap check). Details report formatted MB values.

`HttpHealthIndicator.pingCheck(key, url, { timeout?, expectedStatus? }?)` — performs a GET (timeout default 5000 ms) and reports `up` when the status matches (default 200); `check(key)` throws and asks you to use `pingCheck()`.

`HealthIndicatorResult` is a **type-only** export — import it with `import type`:

```typescript
import type { HealthIndicatorResult } from '@galaxy-stack/orbit-terminus';
```

## Database Health

```typescript
import { Controller, Get } from '@galaxy-stack/orbit-core';
import { DatabaseHealthIndicator, HealthCheckService } from '@galaxy-stack/orbit-terminus';

@Controller('health')
export class HealthController {
  constructor(
    private health: HealthCheckService,
    private db: DatabaseHealthIndicator,
  ) {}

  @Get('db')
  check() {
    return this.health.check('health', [
      () => this.db.pingCheck('database', dataSource),
    ]);
  }
}
```

`DatabaseHealthIndicator.pingCheck(key, connection, timeout?)` (timeout default 5000 ms) accepts a `BunDataSource` or any object exposing `query()`, `ping()` or `isInitialized`; it runs `SELECT 1`. `check(key)` throws and asks you to use `pingCheck()`.

## Custom Indicators

Extend `HealthIndicator` and implement `check(key)` using the protected `getStatus(key, isHealthy, data?)` helper:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { HealthIndicator, type HealthIndicatorResult } from '@galaxy-stack/orbit-terminus';

@Injectable()
export class RedisHealthIndicator extends HealthIndicator {
  constructor(private redis: RedisService) {
    super();
  }

  async check(key: string): Promise<HealthIndicatorResult> {
    const isHealthy = await this.redis.ping();
    return this.getStatus(key, isHealthy, {
      message: isHealthy ? undefined : 'Redis ping failed',
    });
  }
}
```

There is no `HealthCheckError` — return `getStatus(key, false, { message })`, or let the indicator throw/threshold and `HealthCheckService` marks the bucket `down`. When an indicator throws, the result is filed under the `key` argument passed to `check()`.

## Response Format

```json
{
  "status": "ok",
  "info": {
    "database": { "status": "up" },
    "memory_heap": { "status": "up", "details": { "heapUsed": "42.10 MB" } },
    "redis": { "status": "up" }
  },
  "details": {
    "database": { "status": "up" },
    "memory_heap": { "status": "up", "details": { "heapUsed": "42.10 MB" } },
    "redis": { "status": "up" }
  }
}
```

`status` is `'ok' | 'error' | 'shutting_down'`; `info` holds healthy indicator results (omitted when empty), `error` holds failed ones (omitted when empty), and `details` merges both. `HealthCheckService` also exposes `setShuttingDown()` and `isShuttingDown()` — while shutting down, `check()` resolves to `{ status: 'shutting_down', details: {} }`. There is no `@HealthCheck()` decorator and no built-in shutdown hook calling `setShuttingDown()`; call it from your own `onApplicationShutdown`.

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
  type HealthIndicatorResult,
  type HealthCheckResult,
  type HealthCheckOptions,
  type TerminusModuleOptions,
  type TerminusEndpoint,
  type MemoryHealthIndicatorOptions,
  type HttpHealthIndicatorOptions,
  type DatabaseHealthIndicatorOptions,
  type DiskHealthIndicatorOptions,
};
```

See [Health Checks guide](/guide/health-checks) for liveness/readiness patterns and Kubernetes probes.
