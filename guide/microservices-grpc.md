# gRPC Transport

gRPC protocol over HTTP/2 with JSON message framing.

## Proto Definition

The transport does not load `.proto` files at runtime; method paths are derived from `package`, service name and method. Keep `.proto` for your tooling and match the names:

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

## Server Setup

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

## Service Implementation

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

`@GrpcMethod(service?, method?)` records pattern metadata `{ service, rpc }`; `@GrpcStreamMethod` is its alias. Handlers are invoked by the server with `(data, metadata)`.

## Client Configuration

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

## Using the gRPC Client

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

There is no `ClientGrpc.getService()` — call `send('Service/Method', data)` or `emit(pattern, data)` directly with a `'Service/Method'` string or a `{ service, method }` object.

See [@galaxy-stack/orbit-microservices-grpc](/packages/microservices-grpc).
