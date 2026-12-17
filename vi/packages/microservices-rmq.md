# @galaxy-stack/orbit-microservices-rmq

Giao thức RabbitMQ với triển khai giao thức AMQP 0-9-1 hoàn chỉnh.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-rmq
```

## Tính năng

- Bộ mã hóa/giải mã giao thức AMQP 0-9-1 hoàn chỉnh (`AmqpEncoder`, `AmqpDecoder`)
- Bắt tay kết nối với xác thực PLAIN
- Quản lý kênh và heartbeat
- Khai báo hàng đợi (durable/exclusive/autoDelete)
- Xác nhận tin nhắn ACK/NACK
- RPC với hàng đợi phản hồi độc quyền
- Tự động kết nối lại và đăng ký lại consumer

## Máy chủ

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

Server tiêu thụ mỗi pattern từ hàng đợi tên `orbit.rpc.<pattern>` (dấu gạch chéo đổi thành dấu chấm), tự ACK sau khi xử lý thành công (trừ khi bật `noAck`), và NACK kèm requeue khi lỗi.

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

// Hoặc khởi tạo trực tiếp lớp client:
import { RmqClient } from '@galaxy-stack/orbit-microservices-rmq';
const client = new RmqClient({ host: 'localhost', port: 5672, queue: 'my_queue' });
const result = await client.send('orders.process', { orderId: 1, items: [] });
```

## Tùy chọn

`RmqServerOptions` / `RmqClientOptions` (kế thừa `RmqConnectionOptions`):

| Tùy chọn | Kiểu | Mặc định | Mô tả |
|----------|------|----------|-------|
| `host` | string | `'localhost'` | Host RabbitMQ |
| `port` | number | `5672` | Cổng AMQP |
| `username` / `password` | string | `'guest'` | Thông tin xác thực PLAIN |
| `vhost` | string | `'/'` | Virtual host |
| `queue` | string | `'orbit_queue'` | Tên hàng đợi cơ sở |
| `queueOptions` | object | `{ durable: true }` | `durable`, `exclusive`, `autoDelete`, `args` |
| `prefetchCount` | number | `10` | Prefetch consumer (server) |
| `noAck` | boolean | `false` | Tự động ACK (server) |
| `persistent` | boolean | `true` | Chế độ gửi bền vững |
| `requeue` | boolean | `true` | Requeue khi NACK (server) |
| `heartbeat` / `frameMax` / `channelMax` | number | - | Tinh chỉnh AMQP |
| `reconnect` / `reconnectAttempts` / `reconnectDelay` | boolean / number / number | - | Chính sách kết nối lại |
| `timeout` | number | `30000` | Timeout yêu cầu (ms, client) |
| `serializer` | `{ serialize, deserialize }` | JSON | Bộ tuần tự hóa payload tùy chỉnh |

Không có API `RmqContext` ack thủ công cho handler — ACK/NACK do `RmqServer` xử lý quanh quá trình chạy handler. `RmqConnection` (được export) cung cấp `ack()` / `nack()` mức thấp khi cần điều khiển broker tùy chỉnh.
