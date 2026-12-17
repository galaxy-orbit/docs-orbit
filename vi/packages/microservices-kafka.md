# @galaxy-stack/orbit-microservices-kafka

Giao thức Kafka với nhóm người tiêu dùng và phân công phân vùng.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-kafka
```

## Tính năng

- Giao thức Kafka nhị phân hoàn chỉnh (`KafkaEncoder`, `KafkaDecoder`, `KafkaProtocol`)
- Giao thức nhóm người tiêu dùng (JoinGroup / SyncGroup / Heartbeat / LeaveGroup)
- Phân công phân vùng theo phạm vi
- Thao tác Fetch và Produce
- Quản lý offset với tự động commit
- Kết nối đa broker với làm mới metadata

## Máy chủ

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-kafka';

const server = MicroserviceFactory.create({
  transport: Transport.KAFKA,
  options: {
    brokers: ['localhost:9092'],
    clientId: 'my-consumer',
    groupId: 'my-group',
    heartbeatInterval: 3000,
    autoCommit: true,
  },
});

server.addHandler('math/Sum', async (data: { a: number; b: number }) => data.a + data.b);
await server.listen();
```

Server ánh xạ mỗi pattern tới topic yêu cầu `orbit-rpc-<pattern với "/" → "-">` (ví dụ `math/Sum` → `orbit-rpc-math-Sum`), lấy bản ghi RPC theo nhóm người tiêu dùng, phản hồi trên reply topic và commit offset (trừ khi `autoCommit: false`). Đăng ký pattern sự kiện bằng `addHandler(pattern, handler, true)`; chúng tiêu thụ từ `orbit-event-<pattern>` mà không chờ phản hồi.

## Client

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
          clientId: 'my-producer',
        },
      },
    ]),
  ],
})
export class AppModule {}

// Hoặc khởi tạo trực tiếp lớp client:
import { KafkaClient } from '@galaxy-stack/orbit-microservices-kafka';
const client = new KafkaClient({ brokers: ['localhost:9092'], clientId: 'my-producer' });
const sum = await client.send<number>('math/Sum', { a: 1, b: 2 });
```

## Tùy chọn

`KafkaServerOptions` / `KafkaClientOptions`:

| Tùy chọn | Kiểu | Mặc định | Mô tả |
|----------|------|----------|-------|
| `brokers` | string[] | `['localhost:9092']` | Địa chỉ broker Kafka |
| `clientId` | string | `'orbit-server'` / `'orbit-client'` | Client id |
| `groupId` | string | `'orbit-group'` | Nhóm người tiêu dùng (server) |
| `sessionTimeout` | number | `30000` | Thời gian chờ phiên (ms, server) |
| `heartbeatInterval` | number | `3000` | Chu kỳ heartbeat (ms, server) |
| `autoCommit` | boolean | `true` | Tự động commit offset (server) |
| `autoCommitInterval` | number | `5000` | Chu kỳ tự commit (ms, server) |
| `acks` | number | `-1` | Produce acks (client) |
| `timeout` | number | `30000` | Timeout yêu cầu (ms, client) |
| `compression` | string | `'none'` | Nén khi produce |
| `serializer` / `deserializer` | function | JSON | Codec payload tùy chỉnh |

Không có API `client.getService()` — hãy gọi trực tiếp `ClientProxy.send(pattern, data)` / `emit(pattern, data)` (hoặc `KafkaClient.send`) với chuỗi `service/Method` hoặc object `{ service, method }`.
