# Lập lịch tác vụ

Lên lịch cho các tác vụ định kỳ với biểu thức cron, khoảng thời gian và thời gian chờ.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-schedule
```

## Thiết lập

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ScheduleModule } from '@galaxy-stack/orbit-schedule';

@Module({
  imports: [ScheduleModule.forRoot()],
})
export class AppModule {}
```

`ScheduleModule.forRoot(options?)` nhận `{ cronJobs?: boolean, disabled?: boolean }` và cung cấp/export `SchedulerService`, `SchedulerRegistry`. Lớp chứa `@Cron`/`@Interval`/`@Timeout` **phải** có decorator `@Scheduler()` thì mới được đăng ký — và bạn cần gọi `await ScheduleModule.registerScheduledProviders(app.getContainer())` (hoặc `scheduler.registerScheduler(instance)`) sau khi provider được resolve, vì module không tự quét container.

## Công việc Cron

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { Scheduler, Cron, CronExpressions } from '@galaxy-stack/orbit-schedule';

@Injectable()
@Scheduler()
export class TaskService {
  @Cron(CronExpressions.EVERY_DAY_AT_MIDNIGHT)
  handleDailyCleanup() {
    console.log('Đang chạy dọn dẹp hàng ngày...');
  }

  @Cron('0 0 */2 * * *') // Mỗi 2 giờ
  handleFrequentTask() {
    console.log('Chạy mỗi 2 giờ...');
  }

  @Cron('0 0 9 * * 1', { name: 'weekly-report', timeZone: 'Asia/Ho_Chi_Minh' })
  handleWeeklyReport() {
    console.log('Đang tạo báo cáo hàng tuần...');
  }
}
```

`@Cron(expression, options?)` dùng cron 6 trường (`second minute hour dayOfMonth month dayOfWeek`); hỗ trợ cả 5 trường (giây mặc định `0`). `CronOptions`: `{ name?, timeZone?, disabled?, runOnInit? }`.

## Biểu thức Cron

| Biểu thức | Mô tả |
|------------|-------------|
| `* * * * * *` | Mỗi giây |
| `0 * * * * *` | Mỗi phút |
| `0 0 * * * *` | Mỗi giờ |
| `0 0 0 * * *` | Mỗi ngày lúc nửa đêm |
| `0 0 0 * * 0` | Mỗi Chủ Nhật |
| `0 0 0 1 * *` | Ngày đầu tiên của tháng |
| `0 */15 * * * *` | Mỗi 15 phút |

## Biểu thức tích hợp

```typescript
import { CronExpressions } from '@galaxy-stack/orbit-schedule';

CronExpressions.EVERY_SECOND
CronExpressions.EVERY_MINUTE
CronExpressions.EVERY_HOUR
CronExpressions.EVERY_DAY_AT_MIDNIGHT
CronExpressions.EVERY_WEEK
CronExpressions.EVERY_1ST_DAY_OF_MONTH
CronExpressions.EVERY_YEAR
```

Không có `CronExpression.EVERY_DAY_AT_MIDNIGHT` — `CronExpressions` (số nhiều) là object hằng; `CronExpression` (số ít) là interface đã parse `{ second, minute, hour, dayOfMonth, month, dayOfWeek }`.

## Khoảng thời gian

```typescript
import { Scheduler, Interval } from '@galaxy-stack/orbit-schedule';

@Scheduler()
@Injectable()
export class TaskService {
  @Interval(5000) // Mỗi 5 giây
  handleInterval() {
    console.log('Chạy mỗi 5 giây');
  }

  @Interval(10000, { name: 'metrics', runOnInit: true })
  collectMetrics() {
    console.log('Thu thập số liệu...');
  }
}
```

Không có overload `@Interval('metrics', 10000)` — truyền số ms trước, tên trong `options.name`.

## Thời gian chờ

```typescript
import { Scheduler, Timeout } from '@galaxy-stack/orbit-schedule';

@Scheduler()
@Injectable()
export class TaskService {
  @Timeout(5000) // Chạy một lần sau 5 giây
  handleTimeout() {
    console.log('Thực thi một lần sau 5 giây');
  }

  @Timeout(1000, { name: 'warmup' })
  warmupCache() {
    console.log('Bộ nhớ cache đã được khởi động');
  }
}
```

## Lập lịch động

`SchedulerService` có `addCronJob(name, expression, handler, runOnInit?)`, `addInterval(name, interval, handler, runOnInit?)`, `addTimeout(name, timeout, handler)`, `stopAll()`:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { SchedulerService, SchedulerRegistry } from '@galaxy-stack/orbit-schedule';

@Injectable()
export class DynamicTaskService {
  constructor(
    private scheduler: SchedulerService,
    private registry: SchedulerRegistry,
  ) {}

  addCronJob(name: string, cronTime: string, callback: () => void) {
    this.scheduler.addCronJob(name, cronTime, callback);
  }

  deleteCronJob(name: string) {
    this.registry.deleteCronJob(name);
  }

  getCronJobs() {
    return this.registry.getCronJobs(); // Map<string, ScheduledJob>
  }

  addInterval(name: string, milliseconds: number, callback: () => void) {
    this.scheduler.addInterval(name, milliseconds, callback);
  }

  addTimeout(name: string, milliseconds: number, callback: () => void) {
    this.scheduler.addTimeout(name, milliseconds, callback);
  }
}
```

`SchedulerRegistry.addCronJob(name, job)` nhận một `ScheduledJob` (`{ name, type, expression, handler, running, disabled, timerId? }`), không nhận expression + callback — dùng `SchedulerService.addCronJob` cho tiện. Không có lớp `CronJob`.

## Tùy chọn công việc

```typescript
@Cron('0 0 0 * * *', {
  name: 'daily-cleanup',
  timeZone: 'Asia/Ho_Chi_Minh',
  runOnInit: false,
})
handleDailyCleanup() {}
```

## Xử lý lỗi

Scheduler bắt lỗi handler và ghi bằng `console.error`, nên một lần chạy lỗi không dừng lịch tiếp theo. Bọc try/catch nếu cần báo lỗi tùy chỉnh:

```typescript
@Scheduler()
@Injectable()
export class TaskService {
  constructor(private readonly logger: LoggerService) {}

  @Cron('0 */5 * * * *')
  async handleTask() {
    try {
      await this.doWork();
    } catch (error) {
      this.logger.error('Tác vụ thất bại', error as Error);
    }
  }
}
```

## Kiểm soát đồng thời

Scheduler tự bỏ qua lần chạy mới nếu job trước còn đang chạy (cờ `job.running`). Vẫn có thể thêm cờ riêng nếu handler chạy ngoài scheduler:

```typescript
@Scheduler()
@Injectable()
export class TaskService {
  private isRunning = false;

  @Cron('0 */1 * * * *')
  async handleTask() {
    if (this.isRunning) {
      console.log('Tác vụ trước vẫn đang chạy, bỏ qua...');
      return;
    }

    this.isRunning = true;
    try {
      await this.longRunningTask();
    } finally {
      this.isRunning = false;
    }
  }
}
```
