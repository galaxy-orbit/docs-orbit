# @galaxy-stack/orbit-microservices-grpc

gRPC transport with HTTP/2 and length-prefixed JSON message framing.

## Installation

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-grpc
```

## Features

- HTTP/2 via `node:http2` (`createServer` / `createSecureServer`)
- gRPC message framing (5-byte length-prefixed frames)
- JSON serialization (protobuf-style framing; payloads are JSON-encoded)
- Unary and streaming calls
- Standard gRPC status codes
- TLS with `credentials: { key, cert, ca? }`

## Proto Definition

The transport does not load `.proto` files at runtime; method paths derive from `package`, service and method names. Keep a `.proto` for your own tooling and match the names:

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

## Server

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

Handlers are registered with `addHandler(pattern, handler)` where `pattern` is `'Service/Method'`, `{ service, method }` or `{ service, rpc }` (the shape produced by `@GrpcMethod(service, method)`). The server mounts each at `/{package}.{service}/{method}` and invokes `handler(data, metadata)`.

### Handler Decorator

```typescript
import { GrpcMethod } from '@galaxy-stack/orbit-microservices';

export class UsersController {
  @GrpcMethod('UsersService', 'FindOne')
  findOne(data: { id: number }) {
    return { id: data.id, name: 'John Doe' };
  }
}
```

`@GrpcMethod(service?, method?)` stores `{ service, rpc }` pattern metadata (retrievable via `PATTERN_METADATA`); bind it to a server with `server.bindHandlers(controllerInstance)`. `@GrpcStreamMethod` is an alias of `@GrpcMethod`.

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

// Or instantiate the client directly:
import { GrpcClient } from '@galaxy-stack/orbit-microservices-grpc';
const client = new GrpcClient({ host: 'localhost', port: 50051, package: 'users' });
const user = await client.send('UsersService/FindOne', { id: 1 });
```

There is no `ClientGrpc.getService()` — call `ClientProxy.send(pattern, data)` / `emit(pattern, data)` (or `GrpcClient.send`) with a `'Service/Method'` string or `{ service, method }` object.

## Options

`GrpcServerOptions` / `GrpcClientOptions`:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `host` | string | server `'0.0.0.0'`, client `'localhost'` | Bind/remote host |
| `port` | number | `50051` | Port |
| `package` | string | `'orbit'` | gRPC package prefix |
| `insecure` | boolean | `true` | Use plain HTTP/2 (`false` enables TLS) |
| `credentials` | `{ key, cert, ca? }` | - | TLS key/cert (paths or buffers) |
| `protoPath` / `protoLoader` | string \| string[] / object | - | Accepted for option compatibility; methods are registered via handlers |
| `maxSendMessageLength` | number | `4 MB` | Maximum send message size |
| `maxReceiveMessageLength` | number | `4 MB` | Maximum receive message size |
| `requestTimeout` | number | `30000` | Request timeout (ms, client) |
| `keepalive` | `{ time?, timeout?, permitWithoutCalls? }` | - | HTTP/2 keepalive (client) |
