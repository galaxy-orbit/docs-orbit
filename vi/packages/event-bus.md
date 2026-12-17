# @galaxy-stack/orbit-event-bus

Event bus trong tiến trình — decorator `@OnEvent`, wildcard, priority, phát sự kiện sync/async. Tương đương `@nestjs/event-emitter`.

```bash
bun add @galaxy-stack/orbit-event-bus
```

## Sử dụng

```ts
import { Module, Injectable } from '@galaxy-stack/orbit-core';
import { EventBusModule, EventBus, OnEvent } from '@galaxy-stack/orbit-event-bus';

@Injectable()
export class UserHandlers {
  @OnEvent('user.created')
  onCreated(payload: { id: string }) { /* ... */ }

  @OnEvent('order.**')   // mọi độ sâu dưới order.*
  async onOrderEvent(payload: any, event: string) { /* ... */ }
}

@Module({
  imports: [EventBusModule.forRoot({ handlers: [new UserHandlers()] })],
})
export class AppModule {}

// ở bất kỳ đâu có DI:
constructor(private bus: EventBus) {}
await this.bus.emitAsync('user.created', { id: 'u1' });
```

`EventBusModule.forRoot(options?)` / `EventBusModule.forRootAsync({ useFactory, inject? })` — tùy chọn: `wildcards` (mặc định `true`), `throwErrors` (mặc định `false`), `onError`, `handlers` (instance có handler `@OnEvent` được đăng ký ngay), `isGlobal` (mặc định `true`). Token: `EVENT_BUS`, `EVENT_BUS_OPTIONS`.

Phương thức `EventBus`: `register(instance)`, `emit(event, payload?)`, `emitAsync(event, payload?)`, `listenerCount(event)`, `reset()`, `wiring()`.

`@OnEvent(event, { priority?, once? })` — `user.*` khớp một đoạn, `order.**` khớp mọi độ sâu, sắp xếp theo priority, handler `once`, cô lập lỗi (hoặc `throwErrors: true`).
