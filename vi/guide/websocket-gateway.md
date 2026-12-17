# Cổng WebSocket

Giao tiếp thời gian thực với `@galaxy-stack/orbit-websockets`.

## Thiết lập

`WebSocketsModule` (không phải `WebSocketModule`) nhận danh sách gateway qua `forRoot({ gateways })` hoặc `forFeature([...])`:

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { WebSocketsModule } from '@galaxy-stack/orbit-websockets';
import { ChatGateway } from './chat.gateway';

@Module({
  imports: [
    WebSocketsModule.forRoot({ gateways: [ChatGateway] }),
  ],
})
export class AppModule {}
```

## Tạo một Cổng

`WebSocketClient` là wrapper client (không phải `WebSocket` gốc); `WebSocketServerInstance` có `emit`/`to(room).emit`/`clients`:

```typescript
import {
  WebSocketGateway,
  SubscribeMessage,
  MessageBody,
  ConnectedSocket,
  WebSocketServer,
  OnGatewayConnection,
  OnGatewayDisconnect,
  type WebSocketClient,
  type WebSocketServerInstance,
} from '@galaxy-stack/orbit-websockets';

@WebSocketGateway({ path: '/ws/chat' })
export class ChatGateway implements OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer()
  server!: WebSocketServerInstance;

  handleConnection(client: WebSocketClient) {
    console.log('Khách hàng đã kết nối:', client.id);
  }

  handleDisconnect(client: WebSocketClient) {
    console.log('Khách hàng đã ngắt kết nối:', client.id);
  }

  @SubscribeMessage('message')
  handleMessage(@MessageBody() payload: { room: string; text: string }, @ConnectedSocket() client: WebSocketClient) {
    this.server.to(payload.room).emit('message', {
      from: client.id,
      text: payload.text,
    });
  }
}
```

## Phòng

Quản lý phòng qua adapter (`joinRoom(clientId, room)` / `leaveRoom(clientId, room)`), không có `client.join(room)`/`client.to(room)`:

```typescript
import { BunWebSocketAdapter } from '@galaxy-stack/orbit-websockets';

const adapter = new BunWebSocketAdapter();

@SubscribeMessage('joinRoom')
handleJoinRoom(@MessageBody() payload: { room: string }, @ConnectedSocket() client: WebSocketClient) {
  adapter.joinRoom(client.id, payload.room);
  this.server.to(payload.room).emit('userJoined', { userId: client.id });
}

@SubscribeMessage('leaveRoom')
handleLeaveRoom(@MessageBody() payload: { room: string }, @ConnectedSocket() client: WebSocketClient) {
  adapter.leaveRoom(client.id, payload.room);
  this.server.to(payload.room).emit('userLeft', { userId: client.id });
}
```

## Phát sóng

```typescript
@SubscribeMessage('broadcast')
handleBroadcast(@MessageBody() data: any) {
  this.server.emit('announcement', data);
}

@SubscribeMessage('toRoom')
sendToRoom(@ConnectedSocket() client: WebSocketClient, @MessageBody() payload: { room: string; data: any }) {
  this.server.to(payload.room).emit('roomMessage', payload.data);
}
```

## Xác thực

Adapter WebSocket không chạy `@UseGuards()` / `@UseInterceptors()`; hãy kiểm tra token trong `handleConnection` (lưu vào `client.data`) hoặc đầu mỗi handler:

```typescript
@WebSocketGateway({ path: '/ws/secure' })
export class SecureGateway implements OnGatewayConnection {
  handleConnection(client: WebSocketClient) {
    // Adapter chỉ truyền client wrapper; token handshake phải lấy trước khi
    // upgrade (ví dụ trong handleUpgrade) hoặc gửi trong frame đầu tiên.
    client.data.set('connectedAt', Date.now());
  }

  @SubscribeMessage('privateMessage')
  handlePrivate(@ConnectedSocket() client: WebSocketClient, @MessageBody() data: any) {
    if (!client.data.get('token')) {
      throw new Error('Unauthorized');
    }
    return { event: 'privateReply', data: { ok: true } };
  }
}
```

## Ví dụ khách hàng

```typescript
const ws = new WebSocket('ws://localhost:3000/ws/chat');

ws.onopen = () => {
  ws.send(JSON.stringify({ event: 'message', data: { room: 'general', text: 'Xin chào!' } }));
};

ws.onmessage = (event) => {
  const { event: eventName, data } = JSON.parse(event.data);
  console.log(eventName, data);
};
```

`gateway` cần được gắn vào `Bun.serve` qua adapter (`WebSocketsModule.getAdapter()`/`getBunWebSocketHandlers()`); xem [@galaxy-stack/orbit-websockets](/vi/packages/websockets) cho chi tiết.
