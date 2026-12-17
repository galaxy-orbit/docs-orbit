# @galaxy-stack/orbit-schedule

Lập lịch tác vụ với các decorator @Cron, @Interval và @Timeout.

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

`ScheduleModule.forRoot(options?)` nhận `{ cronJobs?: boolean, disabled?: boolean }` (lưu trong `SCHEDULE_OPTIONS`; việc bật/tắt từng job do tùy chọn decorator quyết định) và cung cấp/export `SchedulerService` và `SchedulerRegistry`. Lớp **phải** có `@Scheduler()` thì các phương thức `@Cron` / `@Interval` / `@Timeout` mới được đăng ký. `ScheduleModule` không tự quét provider — hãy đăng ký thủ công:

```typescript
// sau khi provider đã được resolve (vd trong hook onApplicationBootstrap)
await ScheduleModule.registerScheduledProviders(app.getContainer()); // hoặc container.resolve(SchedulerService).registerScheduler(instance)
```

`SchedulerService.registerScheduler(instance)` đọc metadata của instance có `@Scheduler()` và lập lịch các job đang bật; `registerScheduledProviders(instances)` đăng ký hàng loạt.

## Decorator @Cron

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { Scheduler, Cron, CronExpressions } from '@galaxy-stack/orbit-schedule';

@Injectable()
@Scheduler()
export class TasksService {
  @Cron(CronExpressions.EVERY_DAY_AT_MIDNIGHT)
  async dailyCleanup() {
    await this.cleanupOldRecords();
  }

  @Cron('0 0 */2 * * *')
  async everyTwoHours() {
    await this.syncData();
  }

  @Cron('0 0 9 * * 1', { name: 'weekly-report', timeZone: 'Asia/Ho_Chi_Minh' })
  async weeklyReport() {
    await this.generateReport();
  }
}
```

`@Cron(expression, options?)` dùng biểu thức cron 6 trường (`second minute hour dayOfMonth month dayOfWeek`). `CronOptions`: `{ name?, timeZone?, disabled?, runOnInit? }` (`timeZone` được chấp nhận; việc tính lịch dùng múi giờ cục bộ của tiến trình). Không có `name`, tên job mặc định là `ClassName.methodName`.

## Decorator @Interval

```typescript
@Scheduler()
@Injectable()
export class MonitorService {
  @Interval(30000) // mỗi 30 giây
  async healthCheck() {
    await this.checkServices();
  }

  @Interval(60000, { name: 'metrics', runOnInit: true })
  async collectMetrics() {
    await this.gatherMetrics();
  }
}
```

`@Interval(milliseconds, options?)` nhận `{ name?, disabled?, runOnInit? }` — không có overload đặt tên trước.

## Decorator @Timeout

```typescript
@Scheduler()
@Injectable()
export class StartupService {
  @Timeout(5000) // chạy một lần sau 5 giây
  async delayedInit() {
    await this.warmupCache();
  }

  @Timeout(10000, { name: 'notification' })
  async sendStartupNotification() {
    await this.notify('Service started');
  }
}
```

## Lập lịch động

`SchedulerService` cung cấp `addCronJob(name, expression, handler, runOnInit?)`, `addInterval(name, interval, handler, runOnInit?)`, `addTimeout(name, timeout, handler)` và `stopAll()`:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { SchedulerService, SchedulerRegistry } from '@galaxy-stack/orbit-schedule';

@Injectable()
export class DynamicTasksService {
  constructor(
    private scheduler: SchedulerService,
    private registry: SchedulerRegistry,
  ) {}

  addCronJob(name: string, cronExpression: string, callback: () => void) {
    this.scheduler.addCronJob(name, cronExpression, callback);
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

Phương thức `SchedulerRegistry`: `getCronJob(name)`, `getCronJobs()`, `addCronJob(name, job: ScheduledJob)`, `deleteCronJob(name)`, cùng `getInterval/getIntervals/addInterval/deleteInterval`, `getTimeout/getTimeouts/addTimeout/deleteTimeout`, và `stopAll()`. `ScheduledJob` là object thường `{ name, type, expression?, interval?, timeout?, handler, running, disabled, timerId? }` (không có lớp `CronJob` được export).

## Biểu thức Cron

`CronExpressions` là object các biểu thức 6 trường thông dụng:

| Biểu thức | Giá trị |
|-----------|---------|
| `EVERY_SECOND` | `'* * * * * *'` |
| `EVERY_MINUTE` | `'0 * * * * *'` |
| `EVERY_HOUR` | `'0 0 * * * *'` |
| `EVERY_DAY_AT_MIDNIGHT` | `'0 0 0 * * *'` |
| `EVERY_DAY_AT_NOON` | `'0 0 12 * * *'` |
| `EVERY_WEEK` | `'0 0 0 * * 0'` |
| `EVERY_WEEKDAY` | `'0 0 0 * * 1-5'` |
| `EVERY_1ST_DAY_OF_MONTH` | `'0 0 0 1 * *'` |
| `EVERY_QUARTER` | `'0 0 0 1 */3 *'` |
| `EVERY_YEAR` | `'0 0 0 1 1 *'` |

`CronExpression` (số ít) là interface đã parse `{ second, minute, hour, dayOfMonth, month, dayOfWeek }`; `CronParser` có `parse`, `getNextRun`, `matches`, `getDelayToNextRun` và `getNextNRuns`.

## Xử lý lỗi

Bộ lập lịch bắt lỗi handler và ghi log bằng `console.error`, nên một lần chạy lỗi không dừng các lịch tiếp theo. Hãy bọc try/catch trong handler nếu cần báo lỗi tùy chỉnh:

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
