# Lifecycle Hooks

Orbit provides lifecycle hooks for initialization and cleanup.

## Available Hooks

| Hook | Description |
|------|-------------|
| `OnModuleInit` | Called in `app.listen()` before the server accepts requests, for every resolved instance |
| `OnApplicationBootstrap` | Called right after `OnModuleInit` in `app.listen()` |
| `BeforeApplicationShutdown` | Called first during `app.close()` / shutdown |
| `OnApplicationShutdown` | Called after `BeforeApplicationShutdown` (receives the signal) |
| `OnModuleDestroy` | Called last during `app.close()` |

All interfaces come from `@galaxy-stack/orbit-common` and are re-exported from `@galaxy-stack/orbit-core`.

## OnModuleInit

```typescript
import { Injectable, type OnModuleInit } from '@galaxy-stack/orbit-core';

@Injectable()
export class DatabaseService implements OnModuleInit {
  async onModuleInit() {
    await this.connect();
    console.log('Database connected');
  }
}
```

## OnApplicationBootstrap

```typescript
import { Injectable, type OnApplicationBootstrap } from '@galaxy-stack/orbit-core';

@Injectable()
export class AppService implements OnApplicationBootstrap {
  onApplicationBootstrap() {
    console.log('Application fully initialized');
    this.startBackgroundJobs();
  }
}
```

## OnApplicationShutdown

```typescript
import { Injectable, type OnApplicationShutdown } from '@galaxy-stack/orbit-core';

@Injectable()
export class CacheService implements OnApplicationShutdown {
  async onApplicationShutdown(signal?: string) {
    console.log(`Shutting down due to ${signal}`);
    await this.flush();
    await this.close();
  }
}
```

## OnModuleDestroy

```typescript
import { Injectable, type OnModuleDestroy } from '@galaxy-stack/orbit-core';

@Injectable()
export class DatabaseService implements OnModuleDestroy {
  async onModuleDestroy() {
    await this.disconnect();
    console.log('Database disconnected');
  }
}
```

## BeforeApplicationShutdown

```typescript
import { Injectable, type BeforeApplicationShutdown } from '@galaxy-stack/orbit-core';

@Injectable()
export class QueueWorker implements BeforeApplicationShutdown {
  async beforeApplicationShutdown(signal?: string) {
    await this.drain();
  }
}
```

`BeforeApplicationShutdown` and `OnApplicationShutdown` receive `signal?: string` (passed by the graceful shutdown manager; `app.close()` calls without a signal).

## Graceful Shutdown

```typescript
const app = await BunFactory.create(AppModule);

app.enableShutdownHooks(); // no-op for NestJS parity: listen() always installs graceful shutdown
app.onShutdown(async (signal) => {
  // extra callback after provider hooks
});

await app.listen(3000);
// or manually: await app.close();
```

`listen()` installs graceful shutdown (SIGTERM/SIGINT/SIGHUP, plus `uncaughtException`/`unhandledRejection`) and does not depend on `enableShutdownHooks()`; `app.close()` stops the server, runs the hook chain and the `onShutdown()` callbacks. Process listeners are attached on each `listen()` and are not removed in `close()` — call `listen()` once per process.

## Execution Order

1. `OnModuleInit` — every resolved instance in the container
2. `OnApplicationBootstrap` — right after, also inside `listen()`
3. Application runs...
4. `BeforeApplicationShutdown(signal?)` — on `close()` or a signal
5. `OnApplicationShutdown(signal?)`
6. `OnModuleDestroy`
7. `onShutdown()` callbacks (if registered)

Hooks are called on every instance returned by `container.getAllInstances()`; errors thrown in a hook are logged and do not abort the rest of the chain.
