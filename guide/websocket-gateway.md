# WebSocket Gateway

Real-time communication with `@galaxy-stack/orbit-websockets`.

## Setup

`WebSocketsModule` (not `WebSocketModule`) takes gateways via `forRoot({ gateways })` or `forFeature([...])`:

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

## Creating a Gateway

`WebSocketClient` is a client wrapper (not a raw `WebSocket`); `WebSocketServerInstance` exposes `emit`/`to(room).emit`/`clients`:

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
    console.log('Client connected:', client.id);
  }

  handleDisconnect(client: WebSocketClient) {
    console.log('Client disconnected:', client.id);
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

## Rooms

Manage rooms through the adapter (`joinRoom(clientId, room)` / `leaveRoom(clientId, room)`); there is no `client.join(room)`/`client.to(room)`:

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

## Broadcasting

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

## Authentication

The WebSocket adapter does not run `@UseGuards()`/`@UseInterceptors()`; verify tokens in `handleConnection` (store into `client.data`) or at the top of each handler:

```typescript
@WebSocketGateway({ path: '/ws/secure' })
export class SecureGateway implements OnGatewayConnection {
  handleConnection(client: WebSocketClient) {
    // The adapter only passes the client wrapper; read the handshake token
    // before upgrade (e.g. in handleUpgrade) or send it in the first frame.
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

## Client Example

```typescript
const ws = new WebSocket('ws://localhost:3000/ws/chat');

ws.onopen = () => {
  ws.send(JSON.stringify({ event: 'message', data: { room: 'general', text: 'Hello!' } }));
};

ws.onmessage = (event) => {
  const { event: eventName, data } = JSON.parse(event.data);
  console.log(eventName, data);
};
```

The gateway must be attached to `Bun.serve` through the adapter (`WebSocketsModule.getAdapter()`/`getBunWebSocketHandlers()`); see [@galaxy-stack/orbit-websockets](/packages/websockets) for details.
