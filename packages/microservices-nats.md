# @galaxy-stack/orbit-microservices-nats

NATS transport with queue groups and wildcard subscriptions.

## Installation

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-nats
```

## Features

- Complete NATS text protocol (`NatsProtocolParser`, `NatsProtocolEncoder`)
- Queue groups for load balancing
- Wildcard subject matching (`*`, `>`) via `matchSubject(pattern, subject)`
- Request/reply pattern with INBOX subjects and event pub/sub

## Server

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-nats';

const server = MicroserviceFactory.create({
  transport: Transport.NATS,
  options: {
    servers: ['nats://localhost:4222'],
    queue: 'my-service',
  },
});

server.addHandler('orders.create', async (data: any) => ({ orderId: Date.now(), ...data }));
await server.listen();
```

## Client

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-nats';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'NATS_SERVICE',
        transport: Transport.NATS,
        options: {
          servers: ['nats://localhost:4222'],
        },
      },
    ]),
  ],
})
export class AppModule {}

// Or instantiate the client directly:
import { NatsClient } from '@galaxy-stack/orbit-microservices-nats';
const client = new NatsClient({ servers: ['nats://localhost:4222'] });
const order = await client.send('orders.create', { productId: 1, quantity: 2 });
```

## Wildcard Subscriptions

`addHandler` / `@MessagePattern` patterns support NATS-style wildcards: `*` matches a single token and `>` matches the rest of the subject:

```typescript
import { MessagePattern, Payload } from '@galaxy-stack/orbit-microservices';

export class OrderController {
  @MessagePattern('orders.*')
  handleOrderEvents(data: any) {
    // Matches: orders.created, orders.updated, orders.deleted
  }

  @MessagePattern('events.>')
  handleAllEvents(data: any) {
    // Matches: events.user.created, events.order.shipped, ...
  }
}
```

## Options

`NatsServerOptions` / `NatsClientOptions` (extend `NatsConnectionOptions`):

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `servers` | string[] | `['nats://localhost:4222']` | NATS servers |
| `host` / `port` | string / number | `'localhost'` / `4222` | Single-server alternative to `servers` |
| `user` / `pass` / `token` | string | - | Auth credentials |
| `queue` | string | `'orbit-workers'` | Queue group name (server) |
| `maxReconnectAttempts` | number | `10` | Max reconnection attempts |
| `reconnectTimeWait` | number | `2000` | Wait time between reconnects (ms) |
| `reconnectJitter` | number | - | Reconnect jitter (ms) |
| `pingInterval` / `maxPingOut` | number | - | Keep-alive ping settings |
| `name` | string | - | Connection name |
| `noEcho` | boolean | - | Disable echo |
| `serializer` / `deserializer` | function | JSON | Custom payload codec |

Also exported: `NatsConnection`, `NatsProtocolParser`, `NatsProtocolEncoder`, `matchSubject` and protocol types.
