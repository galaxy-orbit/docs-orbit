# Hook vòng đời

Orbit cung cấp các hook vòng đời để khởi tạo và dọn dẹp.

## Các Hook có sẵn

| Hook | Mô tả |
|------|-------------|
| `OnModuleInit` | Được gọi trong `app.listen()` trước khi server bắt đầu nhận request, cho mọi instance đã resolve |
| `OnApplicationBootstrap` | Được gọi ngay sau `OnModuleInit` trong `app.listen()` |
| `BeforeApplicationShutdown` | Được gọi đầu tiên khi `app.close()` / shutdown |
| `OnApplicationShutdown` | Được gọi sau `BeforeApplicationShutdown` (nhận tín hiệu) |
| `OnModuleDestroy` | Được gọi cuối cùng trong `app.close()` |

Tất cả interface lấy từ `@galaxy-stack/orbit-common` và được re-export từ `@galaxy-stack/orbit-core`.

## OnModuleInit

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

## OnApplicationBootstrap

```typescript
import { Injectable, type OnApplicationBootstrap } from '@galaxy-stack/orbit-core';

@Injectable()
export class AppService implements OnApplicationBootstrap {
  onApplicationBootstrap() {
    console.log('Ứng dụng đã được khởi tạo hoàn toàn');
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
    console.log(`Đang tắt do ${signal}`);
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
    console.log('Đã ngắt kết nối cơ sở dữ liệu');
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

`BeforeApplicationShutdown` và `OnApplicationShutdown` nhận `signal?: string` (do trình quản lý graceful shutdown truyền vào; `app.close()` gọi không có signal).

## Tắt ứng dụng đúng cách

```typescript
const app = await BunFactory.create(AppModule);

app.enableShutdownHooks(); // no-op tương thích NestJS: listen() luôn cài graceful shutdown
app.onShutdown(async (signal) => {
  // callback bổ sung sau các hook của provider
});

await app.listen(3000);
// hoặc tắt thủ công: await app.close();
```

`listen()` cài sẵn graceful shutdown (lắng nghe SIGTERM/SIGINT/SIGHUP, cùng `uncaughtException`/`unhandledRejection`) và không phụ thuộc `enableShutdownHooks()`; `app.close()` dừng server, chạy chuỗi hook và các callback `onShutdown()`. Các process listener được gắn mỗi lần `listen()` và chưa được gỡ trong `close()` — gọi `listen()` một lần cho mỗi tiến trình.

## Thứ tự thực thi

1. `OnModuleInit` — mọi instance đã resolve trong container
2. `OnApplicationBootstrap` — ngay sau đó, cùng trong `listen()`
3. Ứng dụng chạy...
4. `BeforeApplicationShutdown(signal?)` — khi `close()` hoặc nhận tín hiệu
5. `OnApplicationShutdown(signal?)`
6. `OnModuleDestroy`
7. Callback của `onShutdown()` (nếu có)

Hook được gọi trên mọi instance trả về bởi `container.getAllInstances()`; lỗi ném trong hook được ghi log và không chặn phần còn lại của chuỗi.
