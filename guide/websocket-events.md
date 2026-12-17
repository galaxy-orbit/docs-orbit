# WebSocket Events

Handle real-time events with decorators.

## Message Decorators

```typescript
import { 
  WebSocketGateway,
  SubscribeMessage, 
  MessageBody, 
  ConnectedSocket,
  type WebSocketClient,
} from '@galaxy-stack/orbit-websockets';

@WebSocketGateway({ path: '/ws/events' })
export class EventsGateway {
  @SubscribeMessage('createItem')
  handleCreate(
    @MessageBody() data: CreateItemDto,
    @ConnectedSocket() client: WebSocketClient,
  ) {
    const item = this.itemsService.create(data);
    return { event: 'itemCreated', data: item };
  }
}
```

Incoming frames have the shape `{ event, data }`; the return value is sent back to the client by the adapter as `{ event, data }` (same event name by default, or `result.event` when you return an object with `event`).

## Event Acknowledgment

```typescript
@SubscribeMessage('saveData')
async handleSave(@MessageBody() data: any) {
  await this.dataService.save(data);
  return { event: 'dataSaved', data: true };
}
```

The adapter sends the result after the handler (including async) completes — no need to call `client.send` manually.

## Multiple Events

Rooms are managed by `BunWebSocketAdapter` (`joinRoom`/`leaveRoom`); the client wrapper has no `join`/`leave`:

```typescript
import { BunWebSocketAdapter } from '@galaxy-stack/orbit-websockets';

const adapter = new BunWebSocketAdapter();

@WebSocketGateway()
export class NotificationsGateway {
  @SubscribeMessage('subscribe')
  handleSubscribe(@ConnectedSocket() client: WebSocketClient, @MessageBody() channels: string[]) {
    channels.forEach(channel => adapter.joinRoom(client.id, channel));
    return { event: 'subscribed', data: channels };
  }

  @SubscribeMessage('unsubscribe')
  handleUnsubscribe(@ConnectedSocket() client: WebSocketClient, @MessageBody() channels: string[]) {
    channels.forEach(channel => adapter.leaveRoom(client.id, channel));
    return { event: 'unsubscribed', data: channels };
  }
}
```

## Error Handling

There is no `WsException` class in `orbit-websockets` and the adapter does **not** wrap handlers in try/catch (errors surface as unhandled rejections). Catch errors in the handler and return an explicit error object:

```typescript
@SubscribeMessage('riskyOperation')
async handleRisky(@MessageBody() data: any) {
  try {
    if (!this.isValid(data)) {
      return { event: 'error', data: { message: 'Invalid data' } };
    }
    return this.process(data);
  } catch (error: any) {
    return { event: 'error', data: { message: error.message } };
  }
}
```

## Interceptors

There is no `@UseInterceptors` integration in the WebSocket adapter; call logging logic directly or wrap the method:

```typescript
@SubscribeMessage('tracked')
async handleTracked(@MessageBody() data: any) {
  const start = Date.now();
  try {
    return await this.process(data);
  } finally {
    console.log('tracked', Date.now() - start, 'ms');
  }
}
```

## Pipes

`@MessageBody()` does not accept pipes; validate the payload inside the handler with Zod or run the pipe manually:

```typescript
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';

const pipe = new ZodValidationPipe(CreateSchema, 'body');

@SubscribeMessage('validated')
handleValidated(@MessageBody() data: any) {
  return this.create(pipe.transform(data, { type: 'body' }));
}
```

## Event Emitting from Services

`@WebSocketServer()` injects the server instance into the gateway; services can inject the gateway (it must be a provider) and emit events:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
export class AlertsService {
  constructor(private gateway: AlertsGateway) {}

  sendAlert(userId: string, alert: Alert) {
    this.gateway.server.to(userId).emit('alert', alert);
  }

  broadcastAlert(alert: Alert) {
    this.gateway.server.emit('globalAlert', alert);
  }
}
```
