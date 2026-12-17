# Lifecycle Interfaces

Interfaces for application and module lifecycle hooks. All are exported from `@galaxy-stack/orbit-common` and re-exported from `@galaxy-stack/orbit-core`.

## OnModuleInit

Called at the start of `app.listen()`, before the HTTP server starts accepting requests, for every resolved provider instance.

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

## OnModuleDestroy

Called last during `app.close()` (including signal-triggered graceful shutdown).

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

## OnApplicationBootstrap

Called right after `OnModuleInit` in `app.listen()`.

```typescript
import { Injectable, type OnApplicationBootstrap } from '@galaxy-stack/orbit-core';

@Injectable()
export class CacheWarmupService implements OnApplicationBootstrap {
  async onApplicationBootstrap() {
    await this.warmupCache();
    console.log('Cache warmed up');
  }
}
```

## OnApplicationShutdown

Called after `BeforeApplicationShutdown` during `app.close()`; receives the shutdown signal (if any).

```typescript
import { Injectable, type OnApplicationShutdown } from '@galaxy-stack/orbit-core';

@Injectable()
export class CleanupService implements OnApplicationShutdown {
  async onApplicationShutdown(signal?: string) {
    console.log(`Shutting down on signal: ${signal}`);
    await this.cleanup();
  }
}
```

## BeforeApplicationShutdown

Called first during `app.close()`.

```typescript
import { Injectable, type BeforeApplicationShutdown } from '@galaxy-stack/orbit-core';

@Injectable()
export class GracefulShutdownService implements BeforeApplicationShutdown {
  async beforeApplicationShutdown(signal?: string) {
    await this.stopAcceptingRequests();
    await this.waitForPendingRequests();
  }
}
```

## Lifecycle Order

1. `OnModuleInit` — every resolved instance, in registration order
2. `OnApplicationBootstrap` — every resolved instance
3. Application runs...
4. `BeforeApplicationShutdown(signal?)` — on `app.close()` or shutdown signal
5. `OnApplicationShutdown(signal?)`
6. `OnModuleDestroy`
7. `onShutdown()` callbacks registered on the application

## Shutdown Behaviour

`app.listen()` already installs graceful shutdown for `SIGTERM`, `SIGINT`, `SIGHUP`, plus `uncaughtException` / `unhandledRejection`. `app.enableShutdownHooks()` exists for NestJS parity and is a no-op returning the app. `app.onShutdown(cb)` registers an extra callback run after the provider hooks. `await app.close()` performs the same sequence manually.

```typescript
import { BunFactory } from '@galaxy-stack/orbit-core';

const app = await BunFactory.create(AppModule);
app.enableShutdownHooks(); // optional no-op, listen() always installs signal handlers
app.onShutdown(async (signal) => { /* extra cleanup */ });
await app.listen(3000);
```

See [Lifecycle Hooks](/guide/lifecycle) for the full narrative.
