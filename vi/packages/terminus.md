# @galaxy-stack/orbit-terminus

Module kiểm tra sức khỏe với các chỉ số để giám sát.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-terminus
```

## Thiết lập

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { TerminusModule } from '@galaxy-stack/orbit-terminus';

@Module({
  imports: [TerminusModule.forRoot()],
})
export class AppModule {}
```

`TerminusModule.forRoot(options?)` / `TerminusModule.forRootAsync({ useFactory, inject?, imports? })` là module toàn cục, cung cấp/export `HealthCheckService` (token alias `HEALTH_CHECK_SERVICE`), `MemoryHealthIndicator`, `HttpHealthIndicator`, `DatabaseHealthIndicator`, `TERMINUS_OPTIONS`. Tùy chọn: `{ endpoints?: TerminusEndpoint[], gracefulShutdownTimeout?: number }` (hiện chỉ là metadata — endpoint không được tự mount; hãy tự viết controller).

## Controller sức khỏe

`HealthCheckService.check(key, indicators, options?)` nhận key bucket lỗi, mảng callback chỉ số và tùy chọn `{ timeout? }` (ms, mặc định 10000). Kết quả là `HealthCheckResult`:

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

`MemoryHealthIndicator`: `checkHeap(key, { heapUsedThreshold? })` (mặc định 150 MB), `checkRSS(key, { rssThreshold? })` (mặc định 300 MB), `check(key)` (kiểm heap). Details báo giá trị MB đã format.

`HttpHealthIndicator.pingCheck(key, url, { timeout?, expectedStatus? }?)` — gửi GET (timeout mặc định 5000 ms), báo `up` khi status khớp (mặc định 200); `check(key)` ném lỗi và yêu cầu dùng `pingCheck()`.

`HealthIndicatorResult` là export **chỉ kiểu** — import bằng `import type`:

```typescript
import type { HealthIndicatorResult } from '@galaxy-stack/orbit-terminus';
```

## Sức khỏe cơ sở dữ liệu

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

`DatabaseHealthIndicator.pingCheck(key, connection, timeout?)` (timeout mặc định 5000 ms) nhận `BunDataSource` hoặc object có `query()`, `ping()` hay `isInitialized`; chạy `SELECT 1`. `check(key)` ném lỗi và yêu cầu dùng `pingCheck()`.

## Chỉ số tùy chỉnh

Kế thừa `HealthIndicator` và cài `check(key)` dùng helper protected `getStatus(key, isHealthy, data?)`:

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

Không có `HealthCheckError` — hãy trả `getStatus(key, false, { message })`, hoặc để chỉ số ném lỗi/vượt ngưỡng và `HealthCheckService` đánh dấu bucket `down`. Khi chỉ số ném lỗi, kết quả được ghi dưới `key` truyền vào `check()`.

## Định dạng phản hồi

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

`status` là `'ok' | 'error' | 'shutting_down'`; `info` chứa kết quả chỉ số khỏe (bỏ khi rỗng), `error` chứa chỉ số lỗi (bỏ khi rỗng), `details` gộp cả hai. `HealthCheckService` cũng có `setShuttingDown()` và `isShuttingDown()` — khi đang tắt, `check()` trả `{ status: 'shutting_down', details: {} }`. Không có decorator `@HealthCheck()` và không có hook tắt tự động gọi `setShuttingDown()`; hãy gọi nó trong `onApplicationShutdown` của bạn.

## Xuất khẩu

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

Xem [hướng dẫn Kiểm tra sức khỏe](/vi/guide/health-checks) cho mẫu liveness/readiness và probe Kubernetes.
