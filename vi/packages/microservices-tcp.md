# @galaxy-stack/orbit-microservices-tcp

Transport TCP gốc cho microservices — triển khai đầy đủ không có phụ thuộc bên ngoài.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-tcp
```

## Tính năng

- Giao thức JSON phân tách bằng newline trên TCP gốc của Bun (`Bun.listen` / `Bun.connect`)
- Mẫu yêu cầu/phản hồi và mẫu sự kiện (bắn và quên)
- Tự động kết nối lại với số lần thử
- Lớp client và server tự đăng ký qua `registerTransport(Transport.TCP, ...)`

## Máy chủ

Import gói transport để đăng ký nó. Tạo server qua `MicroserviceFactory` hoặc khởi tạo trực tiếp `TcpServer`:

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

const server = MicroserviceFactory.create({
  transport: Transport.TCP,
  options: { host: '0.0.0.0', port: 3001 },
});

server.addHandler('sum', async (data: { a: number; b: number }) => data.a + data.b);
await server.listen();
console.log('Microservice TCP đang lắng nghe trên', server.getHost(), server.getPort());
```

Phương thức `TcpServer`: `addHandler(pattern, handler, isEventHandler?)`, `listen(callback?)`, `close()`, `getHost()`, `getPort()`.

## Client

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'TCP_SERVICE',
        transport: Transport.TCP,
        options: {
          host: 'localhost',
          port: 3001,
        },
      },
    ]),
  ],
})
export class AppModule {}

// Hoặc khởi tạo trực tiếp lớp client:
import { TcpClient } from '@galaxy-stack/orbit-microservices-tcp';
const client = new TcpClient({ host: 'localhost', port: 3001 });
const sum = await client.send<number>('sum', { a: 1, b: 2 });
```

## Tùy chọn

`TcpOptions` (`{ host?, port?, retryAttempts?, retryDelay? }`):

| Tùy chọn | Kiểu | Mặc định | Mô tả |
|----------|------|----------|-------|
| `host` | string | server `'0.0.0.0'`, client `'localhost'` | Host server/remote |
| `port` | number | `3001` | Cổng server |
| `retryAttempts` | number | `3` | Số lần thử kết nối lại |
| `retryDelay` | number | `1000` | Độ trễ giữa các lần thử (ms) |

## Giao thức

Transport TCP dùng JSON phân tách bằng newline: mỗi frame là một dòng `JSON.stringify({ pattern, data, id })` kết thúc bằng `\n`; phản hồi là `{ response, err, id }\n`.
