# Redis Transport

Redis pub/sub transport for microservices.

## Server Setup

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-redis';

const server = MicroserviceFactory.create({
  transport: Transport.REDIS,
  options: {
    host: 'localhost',
    port: 6379,
    password: process.env.REDIS_PASSWORD,
  },
});

server.addHandler('orders.process', async (data: ProcessOrderDto) => {
  const result = await ordersService.process(data);
  return { success: true, orderId: result.id };
});
server.addHandler('payments.completed', async (payment: Payment) => {
  await ordersService.markPaid(payment.orderId);
}, true);

await server.listen();
```

## Message Handlers

```typescript
import { MessagePattern, EventPattern, Payload } from '@galaxy-stack/orbit-microservices';

export class OrdersHandler {
  @MessagePattern('orders.process')
  async processOrder(@Payload() data: ProcessOrderDto) {
    const result = await this.ordersService.process(data);
    return { success: true, orderId: result.id };
  }

  @EventPattern('payments.completed')
  async handlePaymentCompleted(@Payload() payment: Payment) {
    await this.ordersService.markPaid(payment.orderId);
  }
}
```

## Client Configuration

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-redis';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'ORDERS_SERVICE',
        transport: Transport.REDIS,
        options: {
          host: 'localhost',
          port: 6379,
          retryAttempts: 5,
          retryDelay: 1000,
        },
      },
    ]),
  ],
})
export class AppModule {}
```

## Request/Response

```typescript
import { Injectable, Inject } from '@galaxy-stack/orbit-core';
import { ClientProxy } from '@galaxy-stack/orbit-microservices';

@Injectable()
export class PaymentsService {
  constructor(@Inject('ORDERS_SERVICE') private client: ClientProxy) {}

  async processPayment(orderId: number) {
    const order = await this.client.send('orders.get', { orderId });

    const payment = await this.createPayment(order);

    this.client.emit('payments.completed', payment);

    return payment;
  }
}
```

## Connection Options

```typescript
{
  transport: Transport.REDIS,
  options: {
    host: 'localhost',
    port: 6379,
    password: 'secret',
    db: 0,
    retryAttempts: 5,
    retryDelay: 3000,
  },
}
```

`send(pattern, data)` returns `Promise<T>` directly — do not wrap it in `firstValueFrom`. See [@galaxy-stack/orbit-microservices-redis](/packages/microservices-redis).
