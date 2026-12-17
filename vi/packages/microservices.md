# @galaxy-stack/orbit-microservices

Gói cơ sở cho giao tiếp microservice.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-microservices

# Chọn transport(s)
bun add @galaxy-stack/orbit-microservices-tcp
bun add @galaxy-stack/orbit-microservices-redis
bun add @galaxy-stack/orbit-microservices-nats
bun add @galaxy-stack/orbit-microservices-rmq
bun add @galaxy-stack/orbit-microservices-kafka
bun add @galaxy-stack/orbit-microservices-grpc
```

## Transport có sẵn

| Gói | Transport | Lớp Server / Client | Giao thức |
|-----|-----------|---------------------|-----------|
| `@galaxy-stack/orbit-microservices-tcp` | `Transport.TCP` | `TcpServer` / `TcpClient` | JSON phân tách bằng newline trên TCP |
| `@galaxy-stack/orbit-microservices-redis` | `Transport.REDIS` | `RedisServer` / `RedisClient` | RESP + Pub/Sub |
| `@galaxy-stack/orbit-microservices-nats` | `Transport.NATS` | `NatsServer` / `NatsClient` | Giao thức văn bản NATS |
| `@galaxy-stack/orbit-microservices-rmq` | `Transport.RMQ` | `RmqServer` / `RmqClient` | AMQP 0-9-1 |
| `@galaxy-stack/orbit-microservices-kafka` | `Transport.KAFKA` | `KafkaServer` / `KafkaClient` | Giao thức nhị phân Kafka |
| `@galaxy-stack/orbit-microservices-grpc` | `Transport.GRPC` | `GrpcServer` / `GrpcClient` | HTTP/2 + đóng gói gRPC |

Mỗi gói transport tự đăng ký khi được import (`registerTransport`) và export lớp server/client của nó. `getTransport(transport)` trả về cặp `{ server, client }` đã đăng ký.

## Tạo Server Microservice

Import gói transport để kích hoạt đăng ký, rồi tạo server bằng `MicroserviceFactory.create()` (hoặc khởi tạo trực tiếp lớp server):

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

async function bootstrap() {
  const server = MicroserviceFactory.create({
    transport: Transport.TCP,
    options: { host: '0.0.0.0', port: 4000 },
  });

  server.addHandler('sum', async (data: { a: number; b: number }) => data.a + data.b);
  server.addHandler('user.created', async (data: { userId: string }) => {
    console.log('Người dùng đã tạo:', data.userId);
  }, true); // isEventHandler = true

  await server.listen();
}
```

`Server` (lớp trừu tượng) có `addHandler(pattern, handler, isEventHandler?)`, `getHandlers()`, `getHandlerByPattern(pattern)`, `listen(callback?)`, `close()`. Chữ ký handler là `(data, context?)`; context là `MessageContext` với `getPattern()`, `getData()`, `getArgs()`. Lớp con có thể gọi `bindHandlers(instance)` (protected) để đăng ký các method gắn `@MessagePattern` / `@EventPattern` từ instance controller.

## Bộ xử lý tin nhắn

### Yêu cầu-Phản hồi

```typescript
import { MessagePattern, Payload } from '@galaxy-stack/orbit-microservices';

export class MathController {
  @MessagePattern('sum')
  sum(data: { a: number; b: number }) {
    return data.a + data.b;
  }

  @MessagePattern({ cmd: 'multiply' })
  multiply(data: { a: number; b: number }) {
    return data.a * data.b;
  }
}
```

`@MessagePattern(pattern)` và `@EventPattern(pattern)` lưu metadata pattern trên lớp controller (lấy qua symbol `PATTERN_METADATA`). Pattern có thể là chuỗi hoặc object.

### Dựa trên sự kiện

```typescript
import { EventPattern, Ctx, MessageContext } from '@galaxy-stack/orbit-microservices';

export class NotificationController {
  @EventPattern('user.created')
  handleUserCreated(data: { userId: string }) {
    console.log('Người dùng đã tạo:', data.userId);
  }

  @EventPattern('order.*')
  handleOrderEvents(data: any, @Ctx() context: MessageContext) {
    console.log('Sự kiện đơn hàng:', context.getPattern());
  }
}
```

`@Payload(property?)` và `@Ctx()` là decorator metadata tham số (cho framework resolve tham số handler); `Server.handleMessage()` mặc định gọi handler theo `handler(data, context)`.

## Client Proxy

### Đăng ký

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

`ClientsModule.register(registrations)` cung cấp mỗi client dưới token `name`; ngoài ra có `ClientsModule.registerAsync({ name, useFactory, inject?, transport? })`.

### Gửi tin nhắn

```typescript
import { Injectable, Inject } from '@galaxy-stack/orbit-core';
import { ClientProxy } from '@galaxy-stack/orbit-microservices';

@Injectable()
export class MathService {
  constructor(
    @Inject('MATH_SERVICE') private client: ClientProxy,
  ) {}

  async sum(a: number, b: number): Promise<number> {
    return this.client.send('sum', { a, b });
  }

  emitEvent(data: any): void {
    this.client.emit('user.created', data);
  }
}
```

Phương thức `ClientProxy`: `send<TResult>(pattern, data)` (request/response, tự kết nối khi cần), `emit(pattern, data)` (bắn không chờ), `connect()`, `close()`.

## Context

```typescript
import { MessageContext } from '@galaxy-stack/orbit-microservices';

function handler(data: any, ctx: MessageContext) {
  console.log('Pattern:', ctx.getPattern());
  console.log('Data:', ctx.getData());
}
```

## Ứng dụng Hybrid

Không có API `app.connectMicroservice()` — chạy ứng dụng HTTP và server microservice song song:

```typescript
import { BunFactory } from '@galaxy-stack/orbit-core';
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

const app = await BunFactory.create(AppModule);

const tcpServer = MicroserviceFactory.create({
  transport: Transport.TCP,
  options: { host: '0.0.0.0', port: 4000 },
});
tcpServer.addHandler('ping', async () => 'pong');
await tcpServer.listen();

await app.listen(3000);
```

## Transport & tùy chọn Client

- TCP (`TcpClient` / `TcpServer`): `{ host?, port?, retryAttempts?, retryDelay? }` — gói JSON phân tách bằng newline (`{ pattern, data, id }`).
- Redis (`RedisClient` / `RedisServer`): `{ host?, port?, password?, db?, wildcards?, serializer?, retryAttempts?, retryDelay? }` — request/reply qua Redis Pub/Sub.
- NATS (`NatsClient` / `NatsServer`): `{ host?, port?, servers?, user?, pass?, token?, queue?, maxReconnectAttempts?, reconnectTimeWait? }`.
- RabbitMQ (`RmqClient` / `RmqServer`): `{ urls?, host?, port?, username?, password?, vhost?, queue?, queueOptions?, prefetchCount?, noAck?, persistent?, requeue? }`.
- Kafka (`KafkaClient` / `KafkaServer`): `{ brokers?, clientId?, groupId?, sessionTimeout?, heartbeatInterval?, autoCommit?, autoCommitInterval? }`.

Mặc định tuần tự hóa JSON (một số transport nhận `serializer`/`deserializer` hoặc `serializer: { serialize, deserialize }`); không có lớp `JsonSerializer` riêng.

## Xuất khẩu

```typescript
export {
  ClientsModule,
  ClientProxy,
  MicroserviceFactory,
  Server,
  MessagePattern,
  EventPattern,
  GrpcMethod,
  GrpcStreamMethod,
  Payload,
  Ctx,
  Client,
  Transport,
  registerTransport,
  getTransport,
};
```
