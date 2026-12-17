# @galaxy-stack/orbit-queue

Hàng đợi job — driver cắm thêm (có sẵn memory), retry backoff lũy thừa, job trễ.

```bash
bun add @galaxy-stack/orbit-queue
```

## Sử dụng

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

`QueueModule.forRoot(options)` / `forRootAsync({ useFactory, inject? })` — tùy chọn: `concurrency`, `pollIntervalMs`, `retryDelayMs`, `driver` (`'redis'` hoặc instance `QueueDriver`), `redisUrl`, `redisPrefix`. Token: `QUEUE_SERVICE`, `QUEUE_OPTIONS`.

Phương thức `QueueService`: `register(name, handler, queue?)`, `add(name, data, { queue?, delayMs?, maxAttempts? }?)`, `start()`, `stop()`, `isRunning()`, `count(queue?)`, `processOnce(queue?)`.

## Redis driver

Dùng Redis client native của Bun — không thêm dependency:

```ts
QueueModule.forRoot({ driver: 'redis', redisUrl: 'redis://localhost:6379', redisPrefix: 'orbit:queue' })
```

Claim atomic qua Lua EVAL để nhiều worker không bao giờ nhận cùng một job. Job nằm trong Redis ZSET với score là `runAt` (hỗ trợ job trễ). Memory driver (`MemoryQueueDriver`) đi kèm cho dev local; implement `QueueDriver` cho backend khác.
