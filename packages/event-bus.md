# @galaxy-stack/orbit-event-bus

In-process event bus — `@OnEvent` decorators, wildcard patterns, priorities, sync/async emission. Equivalent of `@nestjs/event-emitter`.

```bash
bun add @galaxy-stack/orbit-event-bus
```

## Usage

```ts
import { Module, Injectable } from '@galaxy-stack/orbit-core';
import { EventBusModule, EventBus, OnEvent } from '@galaxy-stack/orbit-event-bus';

@Injectable()
export class UserHandlers {
  @OnEvent('user.created')
  onCreated(payload: { id: string }) { /* ... */ }

  @OnEvent('order.**')   // any depth under order.*
  async onOrderEvent(payload: any, event: string) { /* ... */ }
}

@Module({
  imports: [EventBusModule.forRoot({ handlers: [new UserHandlers()] })],
})
export class AppModule {}

// anywhere with DI:
constructor(private bus: EventBus) {}
await this.bus.emitAsync('user.created', { id: 'u1' });
```

`EventBusModule.forRoot(options?)` / `EventBusModule.forRootAsync({ useFactory, inject? })` — options: `wildcards` (default `true`), `throwErrors` (default `false`), `onError`, `handlers` (instances with `@OnEvent` handlers registered eagerly), `isGlobal` (default `true`). Tokens: `EVENT_BUS`, `EVENT_BUS_OPTIONS`.

`EventBus` methods: `register(instance)`, `emit(event, payload?)` (sync), `emitAsync(event, payload?)`, `listenerCount(event)`, `reset()`, `wiring()`.

`@OnEvent(event, { priority?, once? })` — `user.*` matches one segment, `order.**` matches any depth, priority ordering, `once` handlers, error isolation (or `throwErrors: true`).
