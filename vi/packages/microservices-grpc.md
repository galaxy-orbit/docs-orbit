# @galaxy-stack/orbit-microservices-grpc

gRPC transport trên HTTP/2 thật (`node:http2`) với đóng khung gRPC chuẩn, mã trạng thái chuẩn và tuỳ chọn tuần tự hoá **protobuf** (`protoPath`), fallback sang payload JSON khi không cung cấp định nghĩa `.proto`.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-grpc
```

## Tính năng

- HTTP/2 qua `node:http2` (`createServer` / `createSecureServer`)
- Đóng khung tin nhắn gRPC (frame 5 byte tiền tố độ dài)
- Tuần tự hoá protobuf thật khi cung cấp `protoPath` (`protoLoader` cấu hình cách parse; protobufjs); fallback JSON (`application/grpc+json`) nếu không
- Kiểu message resolve theo từng service/method từ định nghĩa service trong `.proto`
- Content type `application/grpc+proto`, `grpc-status` / `grpc-message`, mã trạng thái gRPC chuẩn
- Cuộc gọi unary request/response (một frame request, một frame response; `@GrpcStreamMethod` là alias metadata của `@GrpcMethod`, không phải giao thức streaming riêng)
- TLS với `credentials: { key, cert, ca? }`

## Định nghĩa Proto

Truyền `protoPath` (một đường dẫn hoặc mảng đường dẫn) để nạp định nghĩa `.proto` lúc khởi động bằng protobufjs: kiểu message request/response được resolve theo từng service/method, handler vẫn nhận/trả object JS thường, và frame được mã hoá protobuf với `content-type: application/grpc+proto`. Không có `protoPath` thì transport dùng payload JSON trong khung gRPC (`application/grpc+json`) và đường dẫn method suy ra từ `package`, service và method:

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

## Serializer, lỗi và xuất khẩu

Truyền `serializer` để bỏ qua protobuf và JSON bằng `GrpcSerializer` riêng (`contentType`, `init`/`resolveMethod` tùy chọn, `encode(data, context)`, `decode(bytes, context)`); transport vẫn lo HTTP/2, codec frame gRPC 5 byte, header, trailer và mã trạng thái (serializer chỉ chuyển message bytes ↔ giá trị JS và có thể cung cấp đường dẫn chuẩn/cờ streaming qua `resolveMethod`). `GrpcServer`/`GrpcClient` expose `getSerializer()` và `getContentType()`. Server và client ánh xạ lỗi sang gRPC status: `INVALID_ARGUMENT` (3) cho frame/payload sai hoặc content-type sai, `RESOURCE_EXHAUSTED` (8) cho message quá lớn, `UNIMPLEMENTED` (12) cho method không tồn tại, frame nén hoặc RPC streaming, `INTERNAL` (13) cho handler ném lỗi và response encode lỗi. `protobufjs` là dependency thường (`^8.8.1`); package khai báo `sideEffects: ["./dist/index.js", "./src/index.ts"]`.

`GrpcProtoError` (có `code` và `grpcStatus` tùy chọn) bao các trường hợp: file `.proto` thiếu/hỏng, parse lỗi, service không resolve được/mơ hồ, thiếu method/kiểu, payload không hợp lệ, message quá lớn, frame sai và RPC streaming. Lỗi khi bind handler hoặc nạp `.proto` làm `server.listen()` fail fast; lỗi protobuf lúc chạy handler ánh xạ sang gRPC status tương ứng (`INVALID_ARGUMENT`, `INTERNAL`, `RESOURCE_EXHAUSTED`, `UNIMPLEMENTED`).

Có thể dùng trực tiếp các helper nạp proto: `loadGrpcProto({ protoPath, protoLoader?, package? })`, `resolveGrpcProtoMethod(definition, service, method, package?)`, `normalizeGrpcProtoPaths`, `normalizeGrpcProtoLoaderOptions`, `frameGrpcMessage`, `unframeGrpcMessage`, `DEFAULT_PROTO_LOADER_OPTIONS`; kiểu `GrpcProtoOptions`, `GrpcProtoDefinition`, `GrpcProtoMethod`, `GrpcProtoLoaderOptions`, `GrpcSerializer`, `GrpcSerializerContext`, `GrpcFrameOptions`, `GrpcProtoErrorCode`, `GrpcLongType`, `GrpcEnumType`, `GrpcBytesType`.

Mặc định `protoLoader`: `{ keepCase: true, longs: 'String', enums: 'String', defaults: true, oneofs: true, bytes: 'String' }` cùng `includeDirs` tùy chọn. Số nguyên 64-bit decode thành chuỗi, enum thành tên và bytes thành base64 trừ khi đổi (`longs: 'BigInt' | 'Number'`, `enums: 'Number'`, `bytes: 'Array'`).

## Tùy chọn

`GrpcServerOptions` / `GrpcClientOptions`:

| Tùy chọn | Kiểu | Mặc định | Mô tả |
|----------|------|----------|-------|
| `host` | string | server `'0.0.0.0'`, client `'localhost'` | Host bind/remote |
| `port` | number | `50051` | Cổng |
| `package` | string | `'orbit'` | Tiền tố package gRPC |
| `insecure` | boolean | `true` | Dùng HTTP/2 thường (`false` bật TLS) |
| `credentials` | `{ key, cert, ca? }` | - | Key/cert TLS (đường dẫn hoặc buffer) |
| `protoPath` / `protoLoader` | string \| string[] / `GrpcProtoLoaderOptions` | - | File `.proto` để tuần tự hoá protobuf thật; `protoLoader` đặt tham số parse/chuyển đổi. Bỏ qua để dùng fallback JSON |
| `serializer` | `GrpcSerializer` | - | Serializer tùy chỉnh thay `protoPath` và fallback JSON |
| `maxSendMessageLength` | number | `4 MB` | Kích thước tin nhắn gửi tối đa |
| `maxReceiveMessageLength` | number | `4 MB` | Kích thước tin nhắn nhận tối đa |
| `requestTimeout` | number | `30000` | Timeout yêu cầu (ms, client) |
| `keepalive` | `{ time?, timeout?, permitWithoutCalls? }` | - | Keepalive HTTP/2 (client) |
