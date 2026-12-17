# Task Scheduling

Schedule recurring tasks with cron expressions, intervals, and timeouts.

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

`ScheduleModule.forRoot(options?)` accepts `{ cronJobs?: boolean, disabled?: boolean }` and provides/exports `SchedulerService` and `SchedulerRegistry`. A class containing `@Cron`/`@Interval`/`@Timeout` **must** be decorated with `@Scheduler()` to be registered — and you must call `await ScheduleModule.registerScheduledProviders(app.getContainer())` (or `scheduler.registerScheduler(instance)`) after providers are resolved, because the module does not scan the container by itself.

## Cron Jobs

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { Scheduler, Cron, CronExpressions } from '@galaxy-stack/orbit-schedule';

@Injectable()
@Scheduler()
export class TaskService {
  @Cron(CronExpressions.EVERY_DAY_AT_MIDNIGHT)
  handleDailyCleanup() {
    console.log('Running daily cleanup...');
  }

  @Cron('0 0 */2 * * *') // Every 2 hours
  handleFrequentTask() {
    console.log('Running every 2 hours...');
  }

  @Cron('0 0 9 * * 1', { name: 'weekly-report', timeZone: 'America/New_York' })
  handleWeeklyReport() {
    console.log('Generating weekly report...');
  }
}
```

`@Cron(expression, options?)` uses 6-field cron (`second minute hour dayOfMonth month dayOfWeek`); 5-field expressions are also accepted (seconds default to `0`). `CronOptions`: `{ name?, timeZone?, disabled?, runOnInit? }`.

## Cron Expressions

| Expression | Description |
|------------|-------------|
| `* * * * * *` | Every second |
| `0 * * * * *` | Every minute |
| `0 0 * * * *` | Every hour |
| `0 0 0 * * *` | Every day at midnight |
| `0 0 0 * * 0` | Every Sunday |
| `0 0 0 1 * *` | First day of month |
| `0 */15 * * * *` | Every 15 minutes |

## Built-in Expressions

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

There is no `CronExpression.EVERY_DAY_AT_MIDNIGHT` — `CronExpressions` (plural) is the constant object; `CronExpression` (singular) is the parsed interface `{ second, minute, hour, dayOfMonth, month, dayOfWeek }`.

## Intervals

```typescript
import { Scheduler, Interval } from '@galaxy-stack/orbit-schedule';

@Scheduler()
@Injectable()
export class TaskService {
  @Interval(5000) // Every 5 seconds
  handleInterval() {
    console.log('Running every 5 seconds');
  }

  @Interval(10000, { name: 'metrics', runOnInit: true })
  collectMetrics() {
    console.log('Collecting metrics...');
  }
}
```

There is no `@Interval('metrics', 10000)` overload — pass milliseconds first and the name in `options.name`.

## Timeouts

```typescript
import { Scheduler, Timeout } from '@galaxy-stack/orbit-schedule';

@Scheduler()
@Injectable()
export class TaskService {
  @Timeout(5000) // Run once after 5 seconds
  handleTimeout() {
    console.log('Executed once after 5 seconds');
  }

  @Timeout(1000, { name: 'warmup' })
  warmupCache() {
    console.log('Cache warmed up');
  }
}
```

## Dynamic Scheduling

`SchedulerService` exposes `addCronJob(name, expression, handler, runOnInit?)`, `addInterval(name, interval, handler, runOnInit?)`, `addTimeout(name, timeout, handler)`, `stopAll()`:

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

`SchedulerRegistry.addCronJob(name, job)` takes a `ScheduledJob` (`{ name, type, expression, handler, running, disabled, timerId? }`), not expression + callback — use `SchedulerService.addCronJob` for convenience. There is no `CronJob` class.

## Job Options

```typescript
@Cron('0 0 0 * * *', {
  name: 'daily-cleanup',
  timeZone: 'America/New_York',
  runOnInit: false,
})
handleDailyCleanup() {}
```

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

## Concurrency Control

The scheduler skips a new run while the previous one is still executing (the `job.running` flag). You can still add your own guard if the handler runs outside the scheduler:

```typescript
@Scheduler()
@Injectable()
export class TaskService {
  private isRunning = false;

  @Cron('0 */1 * * * *')
  async handleTask() {
    if (this.isRunning) {
      console.log('Previous task still running, skipping...');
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
