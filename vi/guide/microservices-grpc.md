# Giao thức gRPC

Giao thức gRPC trên HTTP/2 với đóng khung tin nhắn JSON.

## Định nghĩa Proto

Transport không nạp `.proto` lúc chạy; đường dẫn method suy ra từ `package`, tên service và method. Giữ `.proto` cho công cụ của bạn và khớp tên:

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
    return this.usersService.findAll();
  }
}
```

`@GrpcMethod(service?, method?)` ghi metadata pattern `{ service, rpc }`; `@GrpcStreamMethod` là alias của nó. Handler được server gọi với `(data, metadata)`.

## Cấu hình Client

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
          insecure: true,
        },
      },
    ]),
  ],
})
export class AppModule {}
```

## Sử dụng gRPC Client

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
