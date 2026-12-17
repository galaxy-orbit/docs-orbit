# Kiểm tra sức khỏe

Giám sát sức khỏe ứng dụng của bạn với `@galaxy-stack/orbit-terminus`.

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

`TerminusModule.forRoot(options?)` / `forRootAsync({ useFactory, inject?, imports? })` cung cấp và export `HealthCheckService`, `MemoryHealthIndicator`, `HttpHealthIndicator`, `DatabaseHealthIndicator`, cùng `HEALTH_CHECK_SERVICE` và `TERMINUS_OPTIONS`.

## Controller kiểm tra sức khỏe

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

`HealthCheckService.check(key, indicators, options?)` nhận `key` (dùng làm khoá lỗi nếu một indicator ném lỗi), mảng hàm `() => Promise<HealthIndicatorResult>`, và `options?: { timeout?: number }` (mặc định 10000ms). Kết quả là `Promise<HealthCheckResult>` với `status: 'ok' | 'error' | 'shutting_down'`, `info`, `error`, `details`. Không có decorator `@HealthCheck()` — trả kết quả trực tiếp từ handler.

## Chỉ số sức khỏe

### Chỉ số bộ nhớ

`MemoryHealthIndicator`:

```typescript
// Kiểm tra sử dụng bộ nhớ heap (< 150MB)
this.memory.checkHeap('memory_heap', { heapUsedThreshold: 150 * 1024 * 1024 });

// Kiểm tra sử dụng bộ nhớ RSS (< 300MB)
this.memory.checkRSS('memory_rss', { rssThreshold: 300 * 1024 * 1024 });

// Kiểm tra mặc định (heap < 150MB)
this.memory.check('memory');
```

### Chỉ số HTTP

```typescript
// Kiểm tra tính khả dụng của dịch vụ bên ngoài
this.http.pingCheck('api', 'https://api.example.com/health');

// Với thời gian chờ
this.http.pingCheck('api', 'https://api.example.com/health', { timeout: 5000 });
```

### Chỉ số cơ sở dữ liệu

`DatabaseHealthIndicator.pingCheck(key, connection, timeout?)` cần đối tượng kết nối (ví dụ `BunDataSource`) có `query()`, `ping()` hoặc `isInitialized`:

```typescript
// Kiểm tra ping đơn giản
this.database.pingCheck('database', this.dataSource);

// Với timeout (ms)
this.database.pingCheck('database', this.dataSource, 3000);
```

### Chỉ số tùy chỉnh

`HealthIndicator` là lớp trừu tượng với `protected getStatus(key, isHealthy, data?)` và `abstract check(key): Promise<HealthIndicatorResult>`. Không có `HealthCheckError` — hãy trả về `getStatus(key, false, { message })` (hoặc ném lỗi để `HealthCheckService` đánh dấu `down`):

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
      message: isHealthy ? undefined : 'Hàng đợi bị quá tải',
      details: { queueSize },
    });
  }
}
```

## Định dạng phản hồi

`HealthCheckService.check()` trả về object (`status`, `info`, `error`, `details`) và core tự serialize thành JSON:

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

Khi không khỏe mạnh, các mục `down` nằm trong `error` và `details`, còn `status` là `"error"`.

## Tích hợp Kubernetes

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

## Tắt ứng dụng đúng cách

```typescript
import { OnApplicationShutdown } from '@galaxy-stack/orbit-core';

@Injectable()
export class AppService implements OnApplicationShutdown {
  async onApplicationShutdown(signal?: string) {
    console.log('Nhận tín hiệu tắt:', signal);
  }
}
```

Gọi `healthCheckService.setShuttingDown()` để các lần kiểm tra sau trả về `status: 'shutting_down'`. Lưu ý: `TerminusModule` không tự gọi nó — hãy gọi trong hook `onApplicationShutdown` của bạn (và lưu ý pipeline chạy `OnApplicationShutdown` sau khi server đã ngừng nhận request).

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
};
```
