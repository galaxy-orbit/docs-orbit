# Giao thức gRPC

gRPC trên **HTTP/2** thật (`node:http2`) với đóng khung gRPC chuẩn, mã trạng thái chuẩn và tuỳ chọn **protobuf** để tuần tự hoá message. Khi cung cấp định nghĩa `.proto` qua `protoPath` (`protoLoader` chỉ cấu hình cách parse), message request/response được mã hoá protobuf theo từng service/method (`application/grpc+proto`); không có `protoPath` thì transport fallback sang JSON (`application/grpc+json`), nên vẫn dùng được với handler thường.

## Định nghĩa Proto

Với `protoPath` (một đường dẫn hoặc danh sách đường dẫn), transport nạp định nghĩa lúc khởi động bằng [protobufjs](https://protobufjs.github.io/protobuf.js/) và resolve kiểu message request/response của từng RPC từ định nghĩa service:

```protobuf
// users.proto
syntax = "proto3";

package users;

service UsersService {
  rpc FindOne (UserById) returns (User);
  rpc Create (CreateUserRequest) returns (User);
}

message UserById { int32 id = 1; }
message User { int32 id = 1; string name = 2; string email = 3; }
message CreateUserRequest { string name = 1; string email = 2; }
```

```typescript
const server = MicroserviceFactory.create({
  transport: Transport.GRPC,
  options: {
    host: '0.0.0.0',
    port: 50051,
    package: 'users',
    protoPath: './proto/users.proto', // mã hoá protobuf thật
    insecure: true,
  },
});
```

- `protoPath` là đường dẫn (hoặc mảng đường dẫn) tới file `.proto` (tương đối theo cwd hoặc tuyệt đối); `protoLoader` ánh xạ sang tham số parse/chuyển đổi của protobufjs. Mặc định: `{ keepCase: true, longs: 'String', enums: 'String', defaults: true, oneofs: true, bytes: 'String', includeDirs?: string[] }` (số nguyên 64-bit về dạng chuỗi, enum về tên, bytes về base64; truyền `longs: 'BigInt' | 'Number'`, `enums: 'Number'`, `bytes: 'Array'` để đổi). Câu `import` trong `.proto` được resolve tương đối với file đang import; `includeDirs` thêm thư mục tìm kiếm cho các import không tương đối.
- Mỗi `rpc` trong service resolve kiểu request (decode trước handler) và kiểu response (encode sau handler); handler vẫn nhận/trả object JS thường. Service được resolve theo `<package>.<Service>` trước, rồi theo full name, rồi theo khớp hậu tố trong các service đã nạp (khớp duy nhất thắng, nhiều khớp báo lỗi mơ hồ); service/method/kiểu thiếu hoặc mơ hồ ném `GrpcProtoError` với thông báo rõ ràng và gRPC status tương ứng (`UNIMPLEMENTED`/`INVALID_ARGUMENT`/`INTERNAL`). Payload gửi đi được kiểm tra trước khi encode (sai kiểu, tên enum không hợp lệ, message quá lớn → `GrpcProtoError`).
- Frame trên đường truyền là frame gRPC có tiền tố độ dài (`[cờ nén][độ dài 4 byte][message]`) với `content-type: application/grpc+proto`; trạng thái đi trong `grpc-status` / `grpc-message` (header hoặc trailer tuỳ trường hợp) và mã trạng thái chuẩn được ánh xạ.
- **Serializer tùy chỉnh:** truyền `serializer` (`GrpcSerializer`: `{ contentType, init?, resolveMethod?, encode(data, context), decode(bytes, context) }`) để thay hoàn toàn protobuf và JSON — transport vẫn lo HTTP/2, codec frame gRPC 5 byte, header, trailer và mã trạng thái (serializer chỉ chuyển message bytes ↔ giá trị JS, và có thể cung cấp đường dẫn chuẩn/cờ streaming qua `resolveMethod`).
- Khi không có `protoPath` (`protoLoader` không có tác dụng nếu thiếu nó) và không cấu hình serializer, transport dùng payload JSON trong cùng khung gRPC với `application/grpc+json` — đường dẫn method vẫn suy ra từ `package`, service và method, nên server và client vẫn chạy không cần file `.proto`.
- **Phạm vi unary:** tuần tự hoá protobuf áp cho cuộc gọi unary request/response (một frame request, một frame response). `@GrpcStreamMethod` là alias của `@GrpcMethod` (chỉ metadata pattern); RPC server-streaming/client-streaming chưa được cài — đăng ký handler cho RPC streaming trong `.proto` sẽ lỗi lúc `listen()` với `GrpcProtoError` (`STREAMING_UNSUPPORTED`, gRPC status `UNIMPLEMENTED`), service/method không tồn tại cũng lỗi lúc `listen()` (file `.proto` thiếu/hỏng fail fast lúc `listen()`).

## Thiết lập máy chủ

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-grpc';

const server = MicroserviceFactory.create({
  transport: Transport.GRPC,
  options: {
    host: '0.0.0.0',
    port: 50051,
    package: 'users',
    protoPath: './proto/users.proto',
    insecure: true,
  },
});

server.addHandler('UsersService/FindOne', async (data: { id: number }) => {
  return usersService.findById(data.id);
});
server.addHandler('UsersService/Create', async (data: { name: string; email: string }) => {
  return usersService.create(data);
});

await server.listen();
```

`addHandler(pattern, handler)` nhận `'Service/Method'`, `{ service, method }` hoặc `{ service, rpc }` (dạng mà `@GrpcMethod(service, method)` ghi lại). Server mount mỗi handler tại `/{package}.{service}/{method}` và gọi `handler(data, metadata)`.

## Triển khai dịch vụ

```typescript
import { GrpcMethod, GrpcStreamMethod } from '@galaxy-stack/orbit-microservices';

export class UsersGrpcController {
  @GrpcMethod('UsersService', 'FindOne')
  findOne(data: { id: number }) {
    return this.usersService.findById(data.id);
  }

  @GrpcMethod('UsersService', 'Create')
  create(data: { name: string; email: string }) {
    return this.usersService.create(data);
  }

  @GrpcStreamMethod('UsersService', 'FindAll')
  findAll(data: any) {
    // Unary trong transport này: @GrpcStreamMethod là alias metadata của @GrpcMethod
    return this.usersService.findAll();
  }
}
```

`@GrpcMethod(service?, method?)` ghi metadata pattern `{ service, rpc }`; `@GrpcStreamMethod` là alias. Gắn handler đã decorate vào server bằng `server.bindHandlers(instance)`.

## Cấu hình client

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-grpc';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'USERS_PACKAGE',
        transport: Transport.GRPC,
        options: {
          host: 'localhost',
          port: 50051,
          package: 'users',
          protoPath: './proto/users.proto',
          insecure: true,
        },
      },
    ]),
  ],
})
export class AppModule {}
```

Truyền cùng `protoPath` ở client để encode/decode message protobuf; không có thì client dùng fallback JSON. `ClientsModule.registerAsync` hoạt động như các transport khác.

## Dùng client gRPC

```typescript
import { Injectable, Inject, OnModuleInit } from '@galaxy-stack/orbit-core';
import { ClientProxy } from '@galaxy-stack/orbit-microservices';

@Injectable()
export class ApiGateway implements OnModuleInit {
  constructor(@Inject('USERS_PACKAGE') private client: ClientProxy) {}

  async onModuleInit() {
    await this.client.connect();
  }

  async getUser(id: number) {
    return this.client.send('UsersService/FindOne', { id });
  }
}
```

Không có `ClientGrpc.getService()` — gọi trực tiếp `send('Service/Method', data)` hoặc `emit(pattern, data)` với chuỗi `'Service/Method'` hoặc object `{ service, method }`.

## Lỗi và mã trạng thái

Lỗi protobuf ném `GrpcProtoError` (`code`, `grpcStatus` tùy chọn) và ánh xạ sang gRPC status chuẩn:

| Tình huống | gRPC status |
|---|---|
| Frame gRPC sai, payload protobuf hỏng, content-type sai | `INVALID_ARGUMENT` (3) |
| Message lớn hơn `maxReceiveMessageLength` / `maxSendMessageLength` | `RESOURCE_EXHAUSTED` (8) |
| Service/method không tồn tại, frame nén, RPC streaming | `UNIMPLEMENTED` (12) |
| Handler ném lỗi, response không encode được | `INTERNAL` (13) |

`GrpcProtoError.code` phân biệt `INVALID_PROTO_PATH`, `INVALID_PROTO_LOADER_OPTIONS`, `PROTO_NOT_FOUND`, `PROTO_PARSE_FAILED`, `SERVICE_NOT_FOUND`, `SERVICE_AMBIGUOUS`, `METHOD_NOT_FOUND`, `TYPE_NOT_FOUND`, `STREAMING_UNSUPPORTED`, `PROTO_ENCODE_FAILED`, `PROTO_DECODE_FAILED`, `MESSAGE_TOO_LARGE`, `GRPC_FRAME_INVALID` và `GRPC_COMPRESSION_UNSUPPORTED`. Server fail fast lúc `listen()` với file `.proto` thiếu/hỏng, service/method không tồn tại trong handler đã đăng ký, service mơ hồ và handler RPC streaming; client nạp và kiểm tra `.proto` lúc `connect()`/`send` đầu tiên, từ chối payload không hợp lệ hoặc request quá lớn (`MESSAGE_TOO_LARGE`) trước khi gửi. Lỗi `encode`/`decode` của serializer tùy chỉnh ánh xạ tương tự.

## Tuỳ chọn

| Tuỳ chọn | Kiểu | Mặc định | Mô tả |
|---|---|---|---|
| `host` | string | server `'0.0.0.0'`, client `'localhost'` | Host bind/remote |
| `port` | number | `50051` | Cổng |
| `package` | string | `'orbit'` | Tiền tố package gRPC |
| `insecure` | boolean | `true` | HTTP/2 thường (`false` bật TLS) |
| `credentials` | `{ key, cert, ca? }` | - | Key/cert TLS (đường dẫn hoặc buffer) |
| `protoPath` | string \| string[] | - | File `.proto` để mã hoá protobuf thật; bỏ qua để dùng fallback JSON |
| `protoLoader` | `GrpcProtoLoaderOptions` | `{ keepCase: true, longs: 'String', enums: 'String', defaults: true, oneofs: true, bytes: 'String' }` | Tham số parse/chuyển đổi protobufjs (`includeDirs` thêm đường dẫn tìm import) |
| `serializer` | `GrpcSerializer` | - | Serializer tùy chỉnh thay `protoPath` và fallback JSON |
| `maxSendMessageLength` | number | `4 MB` | Kích thước message gửi tối đa |
| `maxReceiveMessageLength` | number | `4 MB` | Kích thước message nhận tối đa |
| `requestTimeout` | number | `30000` | Timeout request (ms, client) |
| `keepalive` | `{ time?, timeout?, permitWithoutCalls? }` | - | Keepalive HTTP/2 (client) |

Xem [@galaxy-stack/orbit-microservices-grpc](/vi/packages/microservices-grpc) cho danh sách tuỳ chọn và export đầy đủ.
