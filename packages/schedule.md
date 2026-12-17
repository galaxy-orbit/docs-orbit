# @galaxy-stack/orbit-schedule

Task scheduling with @Cron, @Interval and @Timeout decorators.

## Installation

```bash
bun add @galaxy-stack/orbit-schedule
```

## Setup

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ScheduleModule } from '@galaxy-stack/orbit-schedule';

@Module({
  imports: [ScheduleModule.forRoot()],
})
export class AppModule {}
```

`ScheduleModule.forRoot(options?)` accepts `{ cronJobs?: boolean, disabled?: boolean }` (stored in `SCHEDULE_OPTIONS`; per-job `disabled` is controlled by decorator options) and provides/exports `SchedulerService` and `SchedulerRegistry`. A class **must** have `@Scheduler()` for its `@Cron` / `@Interval` / `@Timeout` methods to be registered. `ScheduleModule` does not scan providers by itself — register instances explicitly:

```typescript
// after providers are resolved (e.g. inside an onApplicationBootstrap hook)
await ScheduleModule.registerScheduledProviders(app.getContainer()); // or container.resolve(SchedulerService).registerScheduler(instance)
```

`SchedulerService.registerScheduler(instance)` reads the metadata of a `@Scheduler()` instance and schedules its enabled jobs; `registerScheduledProviders(instances)` registers a batch.

## @Cron Decorator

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

`@Cron(expression, options?)` uses 6-field cron expressions (`second minute hour dayOfMonth month dayOfWeek`). `CronOptions`: `{ name?, timeZone?, disabled?, runOnInit? }` (`timeZone` is accepted; evaluation uses the process local time zone). Without `name`, the job name defaults to `ClassName.methodName`.

## @Interval Decorator

```typescript
@Scheduler()
@Injectable()
export class MonitorService {
  @Interval(30000) // every 30 seconds
  async healthCheck() {
    await this.checkServices();
  }

  @Interval(60000, { name: 'metrics', runOnInit: true })
  async collectMetrics() {
    await this.gatherMetrics();
  }
}
```

`@Interval(milliseconds, options?)` accepts `{ name?, disabled?, runOnInit? }` — there is no name-first overload.

## @Timeout Decorator

```typescript
@Scheduler()
@Injectable()
export class StartupService {
  @Timeout(5000) // runs once after 5 seconds
  async delayedInit() {
    await this.warmupCache();
  }

  @Timeout(10000, { name: 'notification' })
  async sendStartupNotification() {
    await this.notify('Service started');
  }
}
```

## Dynamic Scheduling

`SchedulerService` exposes `addCronJob(name, expression, handler, runOnInit?)`, `addInterval(name, interval, handler, runOnInit?)`, `addTimeout(name, timeout, handler)` and `stopAll()`:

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

`SchedulerRegistry` methods: `getCronJob(name)`, `getCronJobs()`, `addCronJob(name, job: ScheduledJob)`, `deleteCronJob(name)`, and the matching `getInterval/getIntervals/addInterval/deleteInterval`, `getTimeout/getTimeouts/addTimeout/deleteTimeout`, plus `stopAll()`. `ScheduledJob` is a plain object `{ name, type, expression?, interval?, timeout?, handler, running, disabled, timerId? }` (there is no exported `CronJob` class).

## Cron Expressions

`CronExpressions` is an object of common 6-field expressions:

| Expression | Value |
|------------|-------|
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

`CronExpression` (singular) is the parsed interface `{ second, minute, hour, dayOfMonth, month, dayOfWeek }`; `CronParser` exposes `parse`, `getNextRun`, `matches`, `getDelayToNextRun` and `getNextNRuns`.

## Error Handling

The scheduler catches handler errors and logs them with `console.error`, so a failing run does not stop subsequent schedules. Wrap handlers in your own try/catch if you need custom reporting:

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
      this.logger.error('Task failed', error as Error);
    }
  }
}
```
