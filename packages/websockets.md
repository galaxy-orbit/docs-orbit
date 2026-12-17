# @galaxy-stack/orbit-websockets

WebSocket gateway with NestJS-style decorators.

## Installation

```bash
bun add @galaxy-stack/orbit-websockets
```

## Creating a Gateway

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
    console.log('Client connected', client.id);
  }

  handleDisconnect(client: WebSocketClient) {
    console.log('Client disconnected', client.id);
  }

  @SubscribeMessage('message')
  handleMessage(@MessageBody() payload: any, @ConnectedSocket() client: WebSocketClient) {
    this.server.emit('message', payload);
  }
}
```

## Decorators

| Decorator | Description |
|-----------|-------------|
| `@WebSocketGateway(options?)` | Mark class as gateway (`{ namespace?, path?, port?, cors? }`) |
| `@SubscribeMessage(event)` | Subscribe to an incoming event |
| `@WebSocketServer()` | Inject the server instance (`WebSocketServerInstance`) |
| `@ConnectedSocket()` | Get the client wrapper (`WebSocketClient`) |
| `@MessageBody()` | Get the message payload |

Incoming frames are JSON `{ event, data }`. Handlers are invoked with `(data, client)` unless `@MessageBody()`/`@ConnectedSocket()` set parameter positions. A returned value is sent back as `{ event: sameEvent, data: result }`; return `{ event, data }` to choose a different event name.

## Gateway Options

`GatewayOptions`: `{ namespace?: string; path?: string; port?: number; cors?: boolean | { origin?: string | string[]; credentials?: boolean } }`. `@WebSocketGateway(port, options?)` is also accepted.

```typescript
@WebSocketGateway({
  port: 3001,
  path: '/ws',
  cors: { origin: '*' },
})
export class AppGateway {}
```

## Rooms & Broadcasting

`WebSocketClient` exposes `id`, `socket`, `data: Map<string, any>`, `send(event, data)`, `broadcast(event, data)`, `disconnect()`. Use `adapter.joinRoom(clientId, room)` / `adapter.leaveRoom(clientId, room)` to manage rooms; there is no `client.join(room)` method:

```typescript
import { BunWebSocketAdapter } from '@galaxy-stack/orbit-websockets';

const adapter = new BunWebSocketAdapter();
// after registering gateways:
adapter.joinRoom(client.id, 'room-1');
this.server.to('room-1').emit('message', { text: 'hello' });
```

`WebSocketServerInstance`: `clients: Set<WebSocketClient>`, `emit(event, data)`, `to(room).emit(event, data)`.

## Adapter & Bun handlers

`BunWebSocketAdapter` methods: `registerGateway(gatewayClass, instance)`, `handleUpgrade(request, server)`, `setServer(server)`, `createBunWebSocketHandlers()` (returns `{ open, message, close }` for `Bun.serve({ websocket }) `), `joinRoom(clientId, room)`, `leaveRoom(clientId, room)`, `close()`.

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

## Module Setup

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

// Or register only providers:
@Module({
  imports: [WebSocketsModule.forRoot(), WebSocketsModule.forFeature([ChatGateway])],
})
export class ChatModule {}
```

`WebSocketsModule.forRoot({ gateways? })` (there is **no** `WebSocketModule`) provides `WS_ADAPTER`/`'WebSocketAdapter'` and registers each gateway class in the container. `WebSocketsModule.registerGatewaysFromContainer(container)` wires container-resolved gateways into the static adapter.

## Guards & Interceptors

The WebSocket adapter does **not** run core `@UseGuards()` / `@UseInterceptors()` for message handlers — authenticate inside the gateway or via a custom wrapper around your message dispatch. `OnGatewayInit` (`afterInit(server)`) is exported as a type, but the adapter does not call it automatically.

## Exports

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
