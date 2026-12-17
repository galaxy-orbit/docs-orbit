# @galaxy-stack/orbit-microservices-nats

Giao thức NATS với nhóm hàng đợi và đăng ký ký tự đại diện.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-nats
```

## Tính năng

- Giao thức văn bản NATS hoàn chỉnh (`NatsProtocolParser`, `NatsProtocolEncoder`)
- Nhóm hàng đợi để cân bằng tải
- Khớp chủ đề ký tự đại diện (`*`, `>`) qua `matchSubject(pattern, subject)`
- Mẫu yêu cầu/phản hồi với INBOX subject và pub/sub sự kiện

## Máy chủ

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

// Hoặc khởi tạo trực tiếp lớp client:
import { NatsClient } from '@galaxy-stack/orbit-microservices-nats';
const client = new NatsClient({ servers: ['nats://localhost:4222'] });
const order = await client.send('orders.create', { productId: 1, quantity: 2 });
```

## Đăng ký wildcard

`addHandler` / `@MessagePattern` hỗ trợ wildcard kiểu NATS: `*` khớp một token và `>` khớp phần còn lại của subject:

```typescript
import { MessagePattern, Payload } from '@galaxy-stack/orbit-microservices';

export class OrderController {
  @MessagePattern('orders.*')
  handleOrderEvents(data: any) {
    // Khớp: orders.created, orders.updated, orders.deleted
  }

  @MessagePattern('events.>')
  handleAllEvents(data: any) {
    // Khớp: events.user.created, events.order.shipped, ...
  }
}
```

## Tùy chọn

`NatsServerOptions` / `NatsClientOptions` (kế thừa `NatsConnectionOptions`):

| Tùy chọn | Kiểu | Mặc định | Mô tả |
|----------|------|----------|-------|
| `servers` | string[] | `['nats://localhost:4222']` | Các server NATS |
| `host` / `port` | string / number | `'localhost'` / `4222` | Thay thế `servers` cho một server |
| `user` / `pass` / `token` | string | - | Thông tin xác thực |
| `queue` | string | `'orbit-workers'` | Tên nhóm hàng đợi (server) |
| `maxReconnectAttempts` | number | `10` | Số lần thử kết nối lại tối đa |
| `reconnectTimeWait` | number | `2000` | Thời gian chờ giữa các lần kết nối lại (ms) |
| `reconnectJitter` | number | - | Độ nhiễu kết nối lại (ms) |
| `pingInterval` / `maxPingOut` | number | - | Thiết lập ping keep-alive |
| `name` | string | - | Tên kết nối |
| `noEcho` | boolean | - | Tắt echo |
| `serializer` / `deserializer` | function | JSON | Codec payload tùy chỉnh |

Xuất khẩu thêm: `NatsConnection`, `NatsProtocolParser`, `NatsProtocolEncoder`, `matchSubject` và các kiểu giao thức.
