# Sự kiện WebSocket

Xử lý sự kiện thời gian thực với các decorator.

## Decorator tin nhắn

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

Frame đến có dạng `{ event, data }`; giá trị trả về được adapter gửi lại cho client theo dạng `{ event, data }` (mặc định cùng tên event, hoặc `result.event` nếu bạn trả object có `event`).

## Xác nhận sự kiện

```typescript
@SubscribeMessage('saveData')
async handleSave(@MessageBody() data: any) {
  await this.dataService.save(data);
  return { event: 'dataSaved', data: true };
}
```

Adapter tự gửi kết quả sau khi handler (kể cả async) hoàn tất — không cần tự gọi `client.send`.

## Nhiều sự kiện

Phòng được quản lý bởi `BunWebSocketAdapter` (`joinRoom`/`leaveRoom`), client wrapper không có `join`/`leave`:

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

## Xử lý lỗi

Không có lớp `WsException` trong `orbit-websockets` và adapter **không** bọc try/catch quanh handler (lỗi ném ra thành unhandled rejection). Hãy tự bắt lỗi trong handler và trả object lỗi có chủ đích:

```typescript
@SubscribeMessage('riskyOperation')
async handleRisky(@MessageBody() data: any) {
  try {
    if (!this.isValid(data)) {
      return { event: 'error', data: { message: 'Dữ liệu không hợp lệ' } };
    }
    return this.process(data);
  } catch (error: any) {
    return { event: 'error', data: { message: error.message } };
  }
}
```

## Interceptor

Không có tích hợp `@UseInterceptors` trong adapter WebSocket; hãy gọi logic logging trực tiếp hoặc bọc method:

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

`@MessageBody()` không nhận pipe; hãy xác thực payload trong handler bằng Zod hoặc gọi pipe thủ công:

```typescript
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';

const pipe = new ZodValidationPipe(CreateSchema, 'body');

@SubscribeMessage('validated')
handleValidated(@MessageBody() data: any) {
  return this.create(pipe.transform(data, { type: 'body' }));
}
```

## Phát sự kiện từ Services

`@WebSocketServer()` gắn instance server vào gateway; service có thể inject gateway (gateway phải là provider) và phát sự kiện:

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
