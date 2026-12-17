# @galaxy-stack/orbit-microservices-redis

Transport Redis pub/sub với triển khai giao thức RESP hoàn chỉnh.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-redis
```

## Tính năng

- Bộ mã hóa/giải mã giao thức RESP hoàn chỉnh (`RespParser`, `RespEncoder`)
- Pub/Sub với tự động kết nối lại
- Kết nối pub/sub riêng biệt
- Mẫu yêu cầu/phản hồi qua kênh reply và mẫu sự kiện qua pub/sub

## Máy chủ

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

server.addHandler('sum', async (data: { a: number; b: number }) => data.a + data.b);
await server.listen();
```

Phương thức `RedisServer`: `addHandler`, `listen(callback?)`, `close()`, getter `listening` và `subscribedPatterns`.

## Client

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-redis';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'REDIS_SERVICE',
        transport: Transport.REDIS,
        options: {
          host: 'localhost',
          port: 6379,
        },
      },
    ]),
  ],
})
export class AppModule {}

// Hoặc khởi tạo trực tiếp lớp client:
import { RedisClient } from '@galaxy-stack/orbit-microservices-redis';
const client = new RedisClient({ host: 'localhost', port: 6379, password: 'secret' });
const total = await client.send<number>('calculate_total', { items: [] });
```

## Tùy chọn

`RedisServerOptions` / `RedisClientOptions` (kế thừa `RedisConnectionOptions`):

| Tùy chọn | Kiểu | Mặc định | Mô tả |
|----------|------|----------|-------|
| `host` | string | `'localhost'` | Host Redis |
| `port` | number | `6379` | Cổng Redis |
| `password` | string | - | Mật khẩu Redis |
| `db` | number | `0` | Chỉ số database |
| `retryAttempts` | number | `10` | Số lần thử kết nối lại |
| `retryDelay` | number | `1000` | Độ trễ giữa các lần thử (ms) |
| `connectTimeout` | number | - | Timeout kết nối (ms) |
| `commandTimeout` | number | - | Timeout lệnh (ms) |
| `keepAlive` | boolean | - | TCP keep-alive |
| `wildcards` | boolean | `false` | (server) bật đăng ký pattern wildcard |
| `requestTimeout` | number | `30000` | (client) timeout yêu cầu (ms) |
| `serializer` | `{ serialize, deserialize }` | JSON | Bộ tuần tự hóa payload tùy chỉnh |

## Giao thức RESP

Gói export các thành phần RESP: `RespParser`, `RespEncoder`, `parsePubSubMessage`, `RedisConnection` và kiểu `RespValue`, `PubSubMessage`.
