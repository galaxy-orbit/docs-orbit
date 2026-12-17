# Giao thức RabbitMQ

Giao thức AMQP 0-9-1 cho RabbitMQ.

## Thiết lập máy chủ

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

## Trình xử lý tin nhắn

```typescript
import { MessagePattern, Payload } from '@galaxy-stack/orbit-microservices';

export class OrdersHandler {
  @MessagePattern('order.create')
  async createOrder(@Payload() data: CreateOrderDto) {
    return this.ordersService.create(data);
  }
}
```

## Cấu hình Client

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

## Tùy chọn nâng cao

`RmqServerOptions` hỗ trợ `host`, `port`, `username`, `password`, `vhost`, `queue`, `queueOptions`, `prefetchCount`, `noAck`, `persistent`, `requeue`, `heartbeat`, `frameMax`, `channelMax` và chính sách `reconnect`. Không có tùy chọn `urls`/`exchange` — server tiêu thụ từ hàng đợi `orbit.rpc.<pattern>`.

## Xác nhận tin nhắn

ACK/NACK được `RmqServer` xử lý tự động quanh quá trình chạy handler (trừ khi `noAck: true`), và không có `RmqContext` với `getChannelRef()`/`getMessage()` cho handler. Nếu cần điều khiển broker mức thấp, dùng `RmqConnection` (được export) với `ack(channel, deliveryTag)`/`nack(channel, deliveryTag, multiple?, requeue?)`.
