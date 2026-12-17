# RabbitMQ Transport

AMQP 0-9-1 protocol transport for RabbitMQ.

## Server Setup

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
    queue: 'orders_queue',
    queueOptions: {
      durable: true,
    },
  },
});

server.addHandler('order.create', async (data: CreateOrderDto) => {
  return ordersService.create(data);
});
await server.listen();
```

## Message Handlers

```typescript
import { MessagePattern, Payload } from '@galaxy-stack/orbit-microservices';

export class OrdersHandler {
  @MessagePattern('order.create')
  async createOrder(@Payload() data: CreateOrderDto) {
    return this.ordersService.create(data);
  }
}
```

## Client Configuration

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-rmq';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'ORDERS_SERVICE',
        transport: Transport.RMQ,
        options: {
          host: 'localhost',
          port: 5672,
          username: 'guest',
          password: 'guest',
          queue: 'orders_queue',
          queueOptions: {
            durable: true,
          },
          prefetchCount: 10,
        },
      },
    ]),
  ],
})
export class AppModule {}
```

## Advanced Options

`RmqServerOptions` supports `host`, `port`, `username`, `password`, `vhost`, `queue`, `queueOptions`, `prefetchCount`, `noAck`, `persistent`, `requeue`, `heartbeat`, `frameMax`, `channelMax` and a `reconnect` policy. There are no `urls`/`exchange` options — the server consumes from queue `orbit.rpc.<pattern>`.

## Message Acknowledgment

ACK/NACK is handled automatically by `RmqServer` around handler execution (unless `noAck: true`), and there is no `RmqContext` with `getChannelRef()`/`getMessage()` for handlers. For low-level broker control, use `RmqConnection` (exported) with `ack(channel, deliveryTag)`/`nack(channel, deliveryTag, multiple?, requeue?)`.

See [@galaxy-stack/orbit-microservices-rmq](/packages/microservices-rmq).
