# @galaxy-stack/orbit-microservices-rmq

RabbitMQ transport with a complete AMQP 0-9-1 protocol implementation.

## Installation

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-rmq
```

## Features

- Complete AMQP 0-9-1 protocol encoder/decoder (`AmqpEncoder`, `AmqpDecoder`)
- Connection handshake with PLAIN auth
- Channel management and heartbeats
- Queue declaration (durable/exclusive/autoDelete)
- Message ACK/NACK acknowledgments
- RPC with exclusive reply queues
- Automatic reconnection with consumer re-subscription

## Server

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-rmq';

const server = MicroserviceFactory.create({
  transport: Transport.RMQ,
  options: {
    host: 'localhost',
    port: 5672,
    username: 'guest',
    password: 'guest',
    queue: 'my_queue',
    queueOptions: { durable: true },
    prefetchCount: 10,
  },
});

server.addHandler('orders.process', async (data: any) => ({ success: true, orderId: data.orderId }));
await server.listen();
```

The server consumes each pattern from a queue named `orbit.rpc.<pattern>` (slashes replaced by dots), auto-acks after successful handling (unless `noAck` is set), and NACKs with requeue on errors.

## Client

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-rmq';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'RMQ_SERVICE',
        transport: Transport.RMQ,
        options: {
          host: 'localhost',
          port: 5672,
          username: 'guest',
          password: 'guest',
          queue: 'my_queue',
        },
      },
    ]),
  ],
})
export class AppModule {}

// Or instantiate the client directly:
import { RmqClient } from '@galaxy-stack/orbit-microservices-rmq';
const client = new RmqClient({ host: 'localhost', port: 5672, queue: 'my_queue' });
const result = await client.send('orders.process', { orderId: 1, items: [] });
```

## Options

`RmqServerOptions` / `RmqClientOptions` (extend `RmqConnectionOptions`):

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `host` | string | `'localhost'` | RabbitMQ host |
| `port` | number | `5672` | AMQP port |
| `username` / `password` | string | `'guest'` | PLAIN auth credentials |
| `vhost` | string | `'/'` | Virtual host |
| `queue` | string | `'orbit_queue'` | Base queue name |
| `queueOptions` | object | `{ durable: true }` | `durable`, `exclusive`, `autoDelete`, `args` |
| `prefetchCount` | number | `10` | Consumer prefetch (server) |
| `noAck` | boolean | `false` | Auto-acknowledge (server) |
| `persistent` | boolean | `true` | Persistent delivery mode |
| `requeue` | boolean | `true` | Requeue on NACK (server) |
| `heartbeat` / `frameMax` / `channelMax` | number | - | AMQP tuning |
| `reconnect` / `reconnectAttempts` / `reconnectDelay` | boolean / number / number | - | Reconnect policy |
| `timeout` | number | `30000` | Request timeout (ms, client) |
| `serializer` | `{ serialize, deserialize }` | JSON | Custom payload serializer |

There is no `RmqContext` manual-ack API exposed to handlers — ACK/NACK is handled by `RmqServer` around handler execution. `RmqConnection` (exported) exposes low-level `ack()` / `nack()` when you need custom broker control.
