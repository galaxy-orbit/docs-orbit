# gRPC Transport

gRPC over real **HTTP/2** (`node:http2`) with standard gRPC framing, status codes and optional **protobuf** message serialization. When a `.proto` definition is supplied via `protoPath` (`protoLoader` only configures how it is parsed), request and response messages are protobuf-encoded per service/method (`application/grpc+proto`); without `protoPath` the transport falls back to JSON messages (`application/grpc+json`), so it stays usable with plain handlers.

## Proto Definition

With `protoPath` (a file path or list of paths), the transport loads the definitions at startup with [protobufjs](https://protobufjs.github.io/protobuf.js/) and resolves each RPC's request/response message types from the service definition:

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
    protoPath: './proto/users.proto', // real protobuf encoding
    insecure: true,
  },
});
```

- `protoPath` is a path (or array of paths) to `.proto` files (relative to cwd or absolute); `protoLoader` maps to protobufjs parse/conversion options. Defaults: `{ keepCase: true, longs: 'String', enums: 'String', defaults: true, oneofs: true, bytes: 'String', includeDirs?: string[] }` (64-bit integers arrive as strings, enums as names, bytes as base64; pass `longs: 'BigInt' | 'Number'`, `enums: 'Number'`, `bytes: 'Array'` to change that). An `import` in a `.proto` resolves relative to the importing file; `includeDirs` adds extra search directories for imports that are not.
- Each `rpc` in the service resolves its request type (decoded before the handler) and response type (encoded after the handler); handlers still receive/return plain JS objects. Services resolve as `<package>.<Service>` first, then by full name, then by suffix among loaded services (a unique match wins, multiple matches raise an ambiguity error); ambiguous or missing services/methods/types throw `GrpcProtoError` with a descriptive message and a matching gRPC status (`UNIMPLEMENTED`/`INVALID_ARGUMENT`/`INTERNAL`). Outgoing payloads are validated before encoding (wrong types, invalid enum names, oversized messages → `GrpcProtoError`).
- Frames on the wire are gRPC length-prefixed frames (`[compressed flag][4-byte length][message]`) with `content-type: application/grpc+proto`; the status travels in `grpc-status` / `grpc-message` (headers or trailers as appropriate) and standard status codes are mapped.
- **Custom serializers:** pass `serializer` (`GrpcSerializer`: `{ contentType, init?, resolveMethod?, encode(data, context), decode(bytes, context) }`) to override protobuf and JSON entirely — the transport still handles HTTP/2, the 5-byte gRPC frame codec, headers, trailers and status codes (a serializer only converts message bytes ↔ JS values, and may supply canonical paths/streaming flags via `resolveMethod`).
- When no `protoPath` is provided (`protoLoader` has no effect on its own) and no serializer is configured, the transport uses JSON payloads inside the same gRPC framing with `application/grpc+json` — the method paths still derive from `package`, service and method names, so the server and client keep working without a `.proto` file.
- **Unary scope:** protobuf serialization covers unary request/response calls (one request frame, one response frame). `@GrpcStreamMethod` is an alias of `@GrpcMethod` (pattern metadata only); server-streaming/client-streaming RPCs are not implemented — registering a handler for a streaming RPC in the `.proto` fails at `listen()` with `GrpcProtoError` (`STREAMING_UNSUPPORTED`, gRPC status `UNIMPLEMENTED`), and unknown services/methods also fail at `listen()` (missing/invalid `.proto` files fail fast on `listen()` too).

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

`addHandler(pattern, handler)` accepts `'Service/Method'`, `{ service, method }` or `{ service, rpc }` (the shape `@GrpcMethod(service, method)` records). The server mounts each handler at `/{package}.{service}/{method}` and invokes `handler(data, metadata)`.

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
    // Unary in this transport: @GrpcStreamMethod is a metadata alias of @GrpcMethod
    return this.usersService.findAll();
  }
}
```

`@GrpcMethod(service?, method?)` records pattern metadata `{ service, rpc }`; `@GrpcStreamMethod` is its alias. Bind decorated handlers to a server with `server.bindHandlers(instance)`.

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
          protoPath: './proto/users.proto',
          insecure: true,
        },
      },
    ]),
  ],
})
export class AppModule {}
```

Pass the same `protoPath` on the client to encode/decode protobuf messages; without it the client uses the JSON fallback. `ClientsModule.registerAsync` works as for other transports.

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

## Errors and status codes

Protobuf failures throw `GrpcProtoError` (`code`, optional `grpcStatus`) and map to standard gRPC statuses:

| Situation | gRPC status |
|---|---|
| Malformed gRPC frame, malformed protobuf payload, bad content type | `INVALID_ARGUMENT` (3) |
| Message larger than `maxReceiveMessageLength` / `maxSendMessageLength` | `RESOURCE_EXHAUSTED` (8) |
| Unknown service/method, compressed frames, streaming RPCs | `UNIMPLEMENTED` (12) |
| Handler throws, response cannot be encoded | `INTERNAL` (13) |

`GrpcProtoError.code` distinguishes `INVALID_PROTO_PATH`, `INVALID_PROTO_LOADER_OPTIONS`, `PROTO_NOT_FOUND`, `PROTO_PARSE_FAILED`, `SERVICE_NOT_FOUND`, `SERVICE_AMBIGUOUS`, `METHOD_NOT_FOUND`, `TYPE_NOT_FOUND`, `STREAMING_UNSUPPORTED`, `PROTO_ENCODE_FAILED`, `PROTO_DECODE_FAILED`, `MESSAGE_TOO_LARGE`, `GRPC_FRAME_INVALID` and `GRPC_COMPRESSION_UNSUPPORTED`. The server fails fast on `listen()` for missing/invalid `.proto` files, unknown services/methods among registered handlers, ambiguous services and streaming RPC handlers; the client loads and validates `.proto` on `connect()`/first `send` and rejects invalid payloads or oversized requests (`MESSAGE_TOO_LARGE`) before sending. A custom serializer's `encode`/`decode` errors map the same way.

## Options

| Option | Type | Default | Description |
|---|---|---|---|
| `host` | string | server `'0.0.0.0'`, client `'localhost'` | Bind/remote host |
| `port` | number | `50051` | Port |
| `package` | string | `'orbit'` | gRPC package prefix |
| `insecure` | boolean | `true` | Plain HTTP/2 (`false` enables TLS) |
| `credentials` | `{ key, cert, ca? }` | - | TLS key/cert (paths or buffers) |
| `protoPath` | string \| string[] | - | `.proto` file(s) for real protobuf serialization; omit for JSON fallback |
| `protoLoader` | `GrpcProtoLoaderOptions` | `{ keepCase: true, longs: 'String', enums: 'String', defaults: true, oneofs: true, bytes: 'String' }` | protobufjs parse/conversion options (`includeDirs` adds import search paths) |
| `serializer` | `GrpcSerializer` | - | Custom message serializer overriding `protoPath` and the JSON fallback |
| `maxSendMessageLength` | number | `4 MB` | Maximum send message size |
| `maxReceiveMessageLength` | number | `4 MB` | Maximum receive message size |
| `requestTimeout` | number | `30000` | Request timeout (ms, client) |
| `keepalive` | `{ time?, timeout?, permitWithoutCalls? }` | - | HTTP/2 keepalive (client) |

See [@galaxy-stack/orbit-microservices-grpc](/packages/microservices-grpc) for the full option and export reference.
