# Microservices

Orbit hỗ trợ 6 giao thức microservice, tất cả được triển khai thuần native không cần phụ thuộc bên ngoài.

## Tổng quan giao thức

| Giao thức | Gói | Transport |
|-----------|-----|-----------|
| TCP | `@galaxy-stack/orbit-microservices-tcp` | JSON phân tách newline trên TCP gốc của Bun |
| Redis | `@galaxy-stack/orbit-microservices-redis` | RESP + Pub/Sub |
| NATS | `@galaxy-stack/orbit-microservices-nats` | Giao thức văn bản + queue group/wildcard |
| RabbitMQ | `@galaxy-stack/orbit-microservices-rmq` | AMQP 0-9-1 |
| Kafka | `@galaxy-stack/orbit-microservices-kafka` | Giao thức nhị phân + consumer group |
| gRPC | `@galaxy-stack/orbit-microservices-grpc` | HTTP/2 + đóng khung tin nhắn |

Mỗi gói transport export lớp `<Tên>Server` và `<Tên>Client` (ví dụ `TcpServer`/`TcpClient`) và tự đăng ký vào registry khi được import.

## Tạo một Microservice

`MicroserviceFactory.create({ transport, options })` tạo server cho transport đã đăng ký:

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

const server = MicroserviceFactory.create({
  transport: Transport.TCP,
  options: {
    host: '0.0.0.0',
    port: 4000,
  },
});

server.addHandler('sum', async (data: { a: number; b: number }) => data.a + data.b);
await server.listen();
console.log('Microservice đang chạy trên cổng', server.getPort());
```

`Server` (lớp cơ sở) cung cấp `addHandler(pattern, handler, isEventHandler?)`, `getHandlers()`, `getHandlerByPattern(pattern)`; mỗi transport cài `listen(callback?)` và `close()`.

## Mẫu tin nhắn

Các decorator nằm trong `@galaxy-stack/orbit-microservices` và ghi metadata pattern trên lớp; gắn chúng vào server bằng `server.bindHandlers(instance)` (protected, dùng trong lớp con hoặc qua `addHandler`):

```typescript
import { MessagePattern, EventPattern, Payload, Ctx } from '@galaxy-stack/orbit-microservices';

export class MathHandler {
  @MessagePattern('sum')
  sum(@Payload() data: { a: number; b: number }) {
    return data.a + data.b;
  }

  @EventPattern('user.created')
  handleUserCreated(@Payload() data: { userId: string }, @Ctx() context: any) {
    console.log('Người dùng đã tạo:', data.userId, context.getPattern());
  }
}
```

`MessageContext` truyền vào handler có `getPattern()`, `getData<T>()` và `getArgs()`.

## Proxy khách hàng

### Gửi tin nhắn

`ClientProxy.send(pattern, data)` trả về `Promise<T>` và `ClientProxy.emit(pattern, data)` là fire-and-forget:

```typescript
import { Injectable, Inject } from '@galaxy-stack/orbit-core';
import { ClientProxy } from '@galaxy-stack/orbit-microservices';

@Injectable()
export class MathService {
  constructor(
    @Inject('MATH_SERVICE') private client: ClientProxy,
  ) {}

  async sum(a: number, b: number): Promise<number> {
    return this.client.send<number>('sum', { a, b });
  }

  emitEvent(data: any): void {
    this.client.emit('user.created', data);
  }
}
```

### Đăng ký khách hàng

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'MATH_SERVICE',
        transport: Transport.TCP,
        options: {
          host: 'localhost',
          port: 4000,
        },
      },
    ]),
  ],
})
export class AppModule {}
```

`ClientsModule.registerAsync([{ name, useFactory, inject? }])` cũng có sẵn; `useFactory` trả về `{ transport?, options? }`.

## Tính năng đặc biệt theo giao thức

### Redis Pub/Sub

```typescript
import { RedisServer, RedisClient } from '@galaxy-stack/orbit-microservices-redis';

const server = new RedisServer({ host: 'localhost', port: 6379 });
const client = new RedisClient({ host: 'localhost', port: 6379 });
```

### Nhóm hàng đợi NATS

```typescript
import { NatsServer } from '@galaxy-stack/orbit-microservices-nats';

const server = new NatsServer({
  servers: ['nats://localhost:4222'],
  queue: 'my-queue-group',
});
```

### Nhóm người tiêu dùng Kafka

```typescript
import { KafkaServer } from '@galaxy-stack/orbit-microservices-kafka';

const server = new KafkaServer({
  brokers: ['localhost:9092'],
  groupId: 'my-consumer-group',
  clientId: 'my-client',
});
```

### RabbitMQ

```typescript
import { RmqServer } from '@galaxy-stack/orbit-microservices-rmq';

const server = new RmqServer({
  host: 'localhost',
  port: 5672,
  username: 'guest',
  password: 'guest',
  queue: 'my-queue',
  noAck: false,
});
```

### gRPC

```typescript
import { GrpcServer, GrpcClient } from '@galaxy-stack/orbit-microservices-grpc';

const server = new GrpcServer({
  host: '0.0.0.0',
  port: 50051,
  package: 'users',
  protoPath: './proto/users.proto', // protobuf thật; bỏ qua để dùng đóng khung JSON
  insecure: true,
});
server.addHandler('UsersService/FindOne', async (data: { id: number }) => ({ id: data.id }));
const client = new GrpcClient({ host: 'localhost', port: 50051, package: 'users', protoPath: './proto/users.proto' });
await client.send('UsersService/FindOne', { id: 1 });
```

Xem [Giao thức gRPC](/vi/guide/microservices-grpc) cho định nghĩa protobuf, chi tiết HTTP/2 và fallback JSON.

> Không còn `Transport` class hay `createMicroservice`/`connectMicroservice` trên core — hãy dùng `MicroserviceFactory` hoặc trực tiếp lớp server/client của từng gói transport.
