# @galaxy-stack/orbit-queue

Job queue — pluggable drivers (memory included), retries with exponential backoff, delayed jobs.

```bash
bun add @galaxy-stack/orbit-queue
```

## Usage

```ts
import { Module, Injectable } from '@galaxy-stack/orbit-core';
import { QueueModule, QueueService } from '@galaxy-stack/orbit-queue';

@Module({
  imports: [QueueModule.forRoot({ concurrency: 2, retryDelayMs: 500 })],
})
export class AppModule {}

@Injectable()
export class EmailWorker {
  constructor(private queue: QueueService) {}

  start() {
    this.queue.register('send-email', {
      process: async (job) => { /* job.data */ },
      onFailed: (job, err) => { /* dead-letter */ },
      maxAttempts: 5,
    });
    this.queue.start();
  }

  async enqueue(to: string) {
    await this.queue.add('send-email', { to }, { delayMs: 5000 });
  }
}
```

`QueueModule.forRoot(options)` / `forRootAsync({ useFactory, inject? })` — options: `concurrency`, `pollIntervalMs`, `retryDelayMs`, `driver` (`'redis'` or a `QueueDriver` instance), `redisUrl`, `redisPrefix`. Tokens: `QUEUE_SERVICE`, `QUEUE_OPTIONS`.

`QueueService` methods: `register(name, handler, queue?)`, `add(name, data, { queue?, delayMs?, maxAttempts? }?)`, `start()`, `stop()`, `isRunning()`, `count(queue?)`, `processOnce(queue?)`.

## Redis driver

Uses Bun's native Redis client — no extra dependency:

```ts
QueueModule.forRoot({ driver: 'redis', redisUrl: 'redis://localhost:6379', redisPrefix: 'orbit:queue' })
```

Atomic claims via Lua EVAL so multiple workers never receive the same job. Jobs live in a Redis ZSET scored by `runAt` (delayed jobs supported natively). Memory driver (`MemoryQueueDriver`) included for local development; implement `QueueDriver` for other backends.
