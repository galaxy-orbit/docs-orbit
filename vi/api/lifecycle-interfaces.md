# Interface Vòng đời

Interface cho hook vòng đời của ứng dụng và module. Tất cả được export từ `@galaxy-stack/orbit-common` và re-export từ `@galaxy-stack/orbit-core`.

## OnModuleInit

Được gọi đầu `app.listen()`, trước khi server HTTP bắt đầu nhận yêu cầu, cho mọi instance provider đã resolve.

```typescript
import { Injectable, type OnModuleInit } from '@galaxy-stack/orbit-core';

@Injectable()
export class DatabaseService implements OnModuleInit {
  async onModuleInit() {
    await this.connect();
    console.log('Đã kết nối cơ sở dữ liệu');
  }
}
```

## OnModuleDestroy

Được gọi cuối cùng trong `app.close()` (kể cả tắt êm ái do tín hiệu).

```typescript
import { Injectable, type OnModuleDestroy } from '@galaxy-stack/orbit-core';

@Injectable()
export class DatabaseService implements OnModuleDestroy {
  async onModuleDestroy() {
    await this.disconnect();
    console.log('Đã ngắt kết nối cơ sở dữ liệu');
  }
}
```

## OnApplicationBootstrap

Được gọi ngay sau `OnModuleInit` trong `app.listen()`.

```typescript
import { Injectable, type OnApplicationBootstrap } from '@galaxy-stack/orbit-core';

@Injectable()
export class CacheWarmupService implements OnApplicationBootstrap {
  async onApplicationBootstrap() {
    await this.warmupCache();
    console.log('Bộ nhớ đệm đã được làm nóng');
  }
}
```

## OnApplicationShutdown

Được gọi sau `BeforeApplicationShutdown` trong `app.close()`; nhận tín hiệu tắt (nếu có).

```typescript
import { Injectable, type OnApplicationShutdown } from '@galaxy-stack/orbit-core';

@Injectable()
export class CleanupService implements OnApplicationShutdown {
  async onApplicationShutdown(signal?: string) {
    console.log(`Đang tắt với tín hiệu: ${signal}`);
    await this.cleanup();
  }
}
```

## BeforeApplicationShutdown

Được gọi đầu tiên trong `app.close()`.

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

## Thứ tự Vòng đời

1. `OnModuleInit` — mọi instance đã resolve, theo thứ tự đăng ký
2. `OnApplicationBootstrap` — mọi instance đã resolve
3. Ứng dụng chạy...
4. `BeforeApplicationShutdown(signal?)` — khi `app.close()` hoặc tín hiệu tắt
5. `OnApplicationShutdown(signal?)`
6. `OnModuleDestroy`
7. Callback `onShutdown()` đăng ký trên ứng dụng

## Hành vi khi tắt

`app.listen()` đã cài sẵn tắt êm ái cho `SIGTERM`, `SIGINT`, `SIGHUP`, cùng `uncaughtException` / `unhandledRejection`. `app.enableShutdownHooks()` tồn tại để tương thích NestJS và là no-op trả về app. `app.onShutdown(cb)` đăng ký callback bổ sung chạy sau hook của provider. `await app.close()` thực hiện cùng chuỗi thủ công.

```typescript
import { BunFactory } from '@galaxy-stack/orbit-core';

const app = await BunFactory.create(AppModule);
app.enableShutdownHooks(); // no-op tùy chọn, listen() luôn cài signal handler
app.onShutdown(async (signal) => { /* dọn dẹp bổ sung */ });
await app.listen(3000);
```

Xem [Hook vòng đời](/vi/guide/lifecycle) để biết chi tiết.
