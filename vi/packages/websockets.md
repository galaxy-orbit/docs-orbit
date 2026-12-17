# @galaxy-stack/orbit-websockets

WebSocket gateway với decorator theo phong cách NestJS.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-websockets
```

## Tạo Gateway

```typescript
import {
  WebSocketGateway,
  SubscribeMessage,
  WebSocketServer,
  ConnectedSocket,
  MessageBody,
  OnGatewayConnection,
  OnGatewayDisconnect,
  type WebSocketServerInstance,
  type WebSocketClient,
} from '@galaxy-stack/orbit-websockets';

@WebSocketGateway({ path: '/ws/chat' })
export class ChatGateway implements OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer()
  server!: WebSocketServerInstance;

  handleConnection(client: WebSocketClient) {
    console.log('Client đã kết nối', client.id);
  }

  handleDisconnect(client: WebSocketClient) {
    console.log('Client đã ngắt kết nối', client.id);
  }

  @SubscribeMessage('message')
  handleMessage(@MessageBody() payload: any, @ConnectedSocket() client: WebSocketClient) {
    this.server.emit('message', payload);
  }
}
```

## Decorator

| Decorator | Mô tả |
|-----------|-------|
| `@WebSocketGateway(options?)` | Đánh dấu lớp là gateway (`{ namespace?, path?, port?, cors? }`) |
| `@SubscribeMessage(event)` | Đăng ký sự kiện đến |
| `@WebSocketServer()` | Inject server instance (`WebSocketServerInstance`) |
| `@ConnectedSocket()` | Lấy client wrapper (`WebSocketClient`) |
| `@MessageBody()` | Lấy payload tin nhắn |

Frame đến là JSON `{ event, data }`. Handler được gọi với `(data, client)` trừ khi `@MessageBody()`/`@ConnectedSocket()` đặt vị trí tham số. Giá trị trả về được gửi lại dạng `{ event: sameEvent, data: result }`; trả `{ event, data }` để chọn tên sự kiện khác.

## Tùy chọn Gateway

`GatewayOptions`: `{ namespace?: string; path?: string; port?: number; cors?: boolean | { origin?: string | string[]; credentials?: boolean } }`. Cũng nhận `@WebSocketGateway(port, options?)`.

```typescript
@WebSocketGateway({
  port: 3001,
  path: '/ws',
  cors: { origin: '*' },
})
export class AppGateway {}
```

## Phòng & Phát sóng

`WebSocketClient` có `id`, `socket`, `data: Map<string, any>`, `send(event, data)`, `broadcast(event, data)`, `disconnect()`. Dùng `adapter.joinRoom(clientId, room)` / `adapter.leaveRoom(clientId, room)` để quản lý phòng; không có `client.join(room)`:

```typescript
import { BunWebSocketAdapter } from '@galaxy-stack/orbit-websockets';

const adapter = new BunWebSocketAdapter();
// sau khi đăng ký gateway:
adapter.joinRoom(client.id, 'room-1');
this.server.to('room-1').emit('message', { text: 'hello' });
```

`WebSocketServerInstance`: `clients: Set<WebSocketClient>`, `emit(event, data)`, `to(room).emit(event, data)`.

## Adapter & handler Bun

Phương thức `BunWebSocketAdapter`: `registerGateway(gatewayClass, instance)`, `handleUpgrade(request, server)`, `setServer(server)`, `createBunWebSocketHandlers()` (trả `{ open, message, close }` cho `Bun.serve({ websocket })`), `joinRoom(clientId, room)`, `leaveRoom(clientId, room)`, `close()`.

```typescript
const adapter = WebSocketsModule.getAdapter();
Bun.serve({
  fetch(request, server) {
    if (adapter?.handleUpgrade(request, server)) return undefined as any;
    return new Response('Not found', { status: 404 });
  },
  websocket: WebSocketsModule.getBunWebSocketHandlers() ?? undefined,
});
```

## Thiết lập Module

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { WebSocketsModule } from '@galaxy-stack/orbit-websockets';

@Module({
  imports: [
    WebSocketsModule.forRoot({
      gateways: [ChatGateway],
    }),
  ],
})
export class AppModule {}

// Hoặc chỉ đăng ký provider:
@Module({
  imports: [WebSocketsModule.forRoot(), WebSocketsModule.forFeature([ChatGateway])],
})
export class ChatModule {}
```

`WebSocketsModule.forRoot({ gateways? })` (không có `WebSocketModule`) cung cấp `WS_ADAPTER`/`'WebSocketAdapter'` và đăng ký từng gateway vào container. `WebSocketsModule.registerGatewaysFromContainer(container)` gắn gateway đã resolve vào adapter tĩnh.

## Guard & Interceptor

Adapter WebSocket **không** chạy `@UseGuards()` / `@UseInterceptors()` của core cho handler tin nhắn — hãy xác thực trong gateway hoặc bọc dispatch của bạn. `OnGatewayInit` (`afterInit(server)`) được export dưới dạng kiểu, nhưng adapter không tự gọi.

## Xuất khẩu

```typescript
export {
  WebSocketGateway,
  SubscribeMessage,
  WebSocketServer,
  ConnectedSocket,
  MessageBody,
  OnGatewayInit,
  OnGatewayConnection,
  OnGatewayDisconnect,
  BunWebSocketAdapter,
  WebSocketsModule,
  WS_ADAPTER,
  WS_GATEWAYS,
  WEBSOCKET_GATEWAY_METADATA,
  WEBSOCKET_SERVER_METADATA,
  SUBSCRIBE_MESSAGE_METADATA,
};
```
