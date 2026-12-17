# @galaxy-stack/orbit-microservices-grpc

gRPC transport với HTTP/2 và đóng khung tin nhắn JSON có tiền tố độ dài.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-grpc
```

## Tính năng

- HTTP/2 qua `node:http2` (`createServer` / `createSecureServer`)
- Đóng khung tin nhắn gRPC (frame 5 byte tiền tố độ dài)
- Tuần tự hóa JSON (đóng khung kiểu protobuf; payload mã hóa JSON)
- Cuộc gọi đơn và streaming
- Mã trạng thái gRPC tiêu chuẩn
- TLS với `credentials: { key, cert, ca? }`

## Định nghĩa Proto

Transport không nạp file `.proto` lúc chạy; đường dẫn method suy ra từ `package`, tên service và method. Giữ `.proto` cho công cụ của bạn và khớp tên:

```protobuf
// users.proto
syntax = "proto3";

package users;

service UsersService {
  rpc FindOne (UserById) returns (User);
  rpc Create (CreateUserRequest) returns (User);
}

message UserById { int32 id = 1; }
message User { int32 id = 1; string name = 2; }
message CreateUserRequest { string name = 1; string email = 2; }
```

## Máy chủ

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-grpc';

const server = MicroserviceFactory.create({
  transport: Transport.GRPC,
  options: {
    package: 'users',
    host: '0.0.0.0',
    port: 50051,
    insecure: true,
  },
});

server.addHandler('UsersService/FindOne', async (data: { id: number }) => ({
  id: data.id,
  name: 'John Doe',
}));
await server.listen();
```

Handler được đăng ký bằng `addHandler(pattern, handler)` với `pattern` là `'Service/Method'`, `{ service, method }` hoặc `{ service, rpc }` (dạng do `@GrpcMethod(service, method)` tạo ra). Server gắn mỗi handler tại `/{package}.{service}/{method}` và gọi `handler(data, metadata)`.

### Decorator Handler

```typescript
import { GrpcMethod } from '@galaxy-stack/orbit-microservices';

export class UsersController {
  @GrpcMethod('UsersService', 'FindOne')
  findOne(data: { id: number }) {
    return { id: data.id, name: 'John Doe' };
  }
}
```

`@GrpcMethod(service?, method?)` lưu metadata pattern `{ service, rpc }` (lấy qua `PATTERN_METADATA`); gắn vào server bằng `server.bindHandlers(controllerInstance)`. `@GrpcStreamMethod` là alias của `@GrpcMethod`.

## Client

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-grpc';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'GRPC_SERVICE',
        transport: Transport.GRPC,
        options: {
          host: 'localhost',
          port: 50051,
          package: 'users',
          insecure: true,
        },
      },
    ]),
  ],
})
export class AppModule {}

// Hoặc khởi tạo trực tiếp lớp client:
import { GrpcClient } from '@galaxy-stack/orbit-microservices-grpc';
const client = new GrpcClient({ host: 'localhost', port: 50051, package: 'users' });
const user = await client.send('UsersService/FindOne', { id: 1 });
```

Không có `ClientGrpc.getService()` — hãy gọi `ClientProxy.send(pattern, data)` / `emit(pattern, data)` (hoặc `GrpcClient.send`) với chuỗi `'Service/Method'` hoặc object `{ service, method }`.

## Tùy chọn

`GrpcServerOptions` / `GrpcClientOptions`:

| Tùy chọn | Kiểu | Mặc định | Mô tả |
|----------|------|----------|-------|
| `host` | string | server `'0.0.0.0'`, client `'localhost'` | Host bind/remote |
| `port` | number | `50051` | Cổng |
| `package` | string | `'orbit'` | Tiền tố package gRPC |
| `insecure` | boolean | `true` | Dùng HTTP/2 thường (`false` bật TLS) |
| `credentials` | `{ key, cert, ca? }` | - | Key/cert TLS (đường dẫn hoặc buffer) |
| `protoPath` / `protoLoader` | string \| string[] / object | - | Chấp nhận để tương thích tùy chọn; method đăng ký qua handler |
| `maxSendMessageLength` | number | `4 MB` | Kích thước tin nhắn gửi tối đa |
| `maxReceiveMessageLength` | number | `4 MB` | Kích thước tin nhắn nhận tối đa |
| `requestTimeout` | number | `30000` | Timeout yêu cầu (ms, client) |
| `keepalive` | `{ time?, timeout?, permitWithoutCalls? }` | - | Keepalive HTTP/2 (client) |
