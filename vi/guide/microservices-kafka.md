# Giao thức Kafka

Giao thức Apache Kafka với nhóm người tiêu dùng.

## Thiết lập máy chủ

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-kafka';

const server = MicroserviceFactory.create({
  transport: Transport.KAFKA,
  options: {
    brokers: ['localhost:9092'],
    clientId: 'orders-service',
    groupId: 'orders-consumer-group',
    sessionTimeout: 30000,
    heartbeatInterval: 3000,
  },
});

server.addHandler('orders.create', async (data: CreateOrderDto) => {
  return ordersService.process(data);
});
await server.listen();
```

## Trình xử lý tin nhắn

```typescript
import { MessagePattern, Payload } from '@galaxy-stack/orbit-microservices';

export class OrdersHandler {
  @MessagePattern('orders.create')
  async handleOrder(@Payload() order: CreateOrderDto) {
    return this.ordersService.process(order);
  }
}
```

## Cấu hình Client

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-kafka';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'KAFKA_SERVICE',
        transport: Transport.KAFKA,
        options: {
          brokers: ['localhost:9092'],
          clientId: 'api-gateway',
        },
      },
    ]),
  ],
})
export class AppModule {}
```

## Gửi tin nhắn

```typescript
import { Injectable, Inject } from '@galaxy-stack/orbit-core';
import { ClientProxy } from '@galaxy-stack/orbit-microservices';

@Injectable()
export class OrdersService {
  constructor(@Inject('KAFKA_SERVICE') private client: ClientProxy) {}

  async sendOrder(order: CreateOrderDto) {
    return this.client.send('orders.create', order);
  }

  emitEvent(event: any) {
    this.client.emit('events.topic', event);
  }
}
```

`ClientProxy.send(pattern, data)` trả về `Promise<T>` trực tiếp — không cần `subscribeToResponseOf` hay `connect()` thủ công. Pattern được ánh xạ thành topic `orbit-rpc-<pattern>` (hoặc `orbit-event-<pattern>` cho `emit`).

## Tùy chọn người tiêu dùng

```typescript
{
  brokers: ['localhost:9092'],
  clientId: 'orders-service',
  groupId: 'my-group',
  sessionTimeout: 30000,
  rebalanceTimeout: 60000,
  heartbeatInterval: 3000,
  autoCommit: true,
  autoCommitInterval: 5000,
}
```
