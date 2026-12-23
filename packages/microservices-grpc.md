# @galaxy-stack/orbit-microservices-grpc

gRPC transport over real HTTP/2 (`node:http2`) with standard gRPC framing, status codes and optional **protobuf** message serialization (`protoPath`), falling back to JSON payloads when no `.proto` definition is supplied.

## Installation

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-grpc
```

## Features

- HTTP/2 via `node:http2` (`createServer` / `createSecureServer`)
- gRPC message framing (5-byte length-prefixed frames)
- Real protobuf serialization when `protoPath` is provided (`protoLoader` configures parsing; protobufjs); JSON fallback (`application/grpc+json`) otherwise
- Message types resolved per service/method from the `.proto` service definition
- `application/grpc+proto` content type, `grpc-status` / `grpc-message`, standard gRPC status codes
- Unary request/response calls (one request frame, one response frame; `@GrpcStreamMethod` is a metadata alias of `@GrpcMethod`, not a separate wire protocol)
- TLS with `credentials: { key, cert, ca? }`

## Proto Definition

Pass `protoPath` (a file path or array of paths) to load `.proto` definitions at startup with protobufjs: request/response message types are resolved per service/method, handlers still receive/return plain JS objects, and frames are protobuf-encoded with `content-type: application/grpc+proto`. Without `protoPath` the transport keeps JSON payloads in gRPC framing (`application/grpc+json`) and method paths derive from `package`, service and method names:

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

## Serializer, errors and exports

Pass `serializer` to bypass protobuf and JSON with your own `GrpcSerializer` (`contentType`, optional `init`/`resolveMethod`, `encode(data, context)`, `decode(bytes, context)`); the transport still owns HTTP/2, the 5-byte gRPC frame codec, headers, trailers and status codes (a serializer only converts message bytes ↔ JS values and may supply canonical paths/streaming flags via `resolveMethod`). `GrpcServer`/`GrpcClient` expose `getSerializer()` and `getContentType()`. Server and client map errors to gRPC statuses: `INVALID_ARGUMENT` (3) for malformed frames/payloads or bad content type, `RESOURCE_EXHAUSTED` (8) for oversized messages, `UNIMPLEMENTED` (12) for unknown methods, compressed frames or streaming RPCs, `INTERNAL` (13) for handler throws and response encode failures. `protobufjs` is a regular dependency (`^8.8.1`); the package declares `sideEffects: ["./dist/index.js", "./src/index.ts"]`.

`GrpcProtoError` (with `code` and optional `grpcStatus`) covers missing/invalid `.proto` files, parse failures, unresolved/ambiguous services, missing methods/types, invalid payloads, oversized messages, invalid frames and streaming RPCs. Errors thrown while binding handlers or loading `.proto` files fail `server.listen()` fast; handler-time protobuf errors map to the matching gRPC status (`INVALID_ARGUMENT`, `INTERNAL`, `RESOURCE_EXHAUSTED`, `UNIMPLEMENTED`).

Loading is available directly too: `loadGrpcProto({ protoPath, protoLoader?, package? })`, `resolveGrpcProtoMethod(definition, service, method, package?)`, `normalizeGrpcProtoPaths`, `normalizeGrpcProtoLoaderOptions`, `frameGrpcMessage`, `unframeGrpcMessage`, `DEFAULT_PROTO_LOADER_OPTIONS`; types `GrpcProtoOptions`, `GrpcProtoDefinition`, `GrpcProtoMethod`, `GrpcProtoLoaderOptions`, `GrpcSerializer`, `GrpcSerializerContext`, `GrpcFrameOptions`, `GrpcProtoErrorCode`, `GrpcLongType`, `GrpcEnumType`, `GrpcBytesType`.

`protoLoader` defaults: `{ keepCase: true, longs: 'String', enums: 'String', defaults: true, oneofs: true, bytes: 'String' }` plus optional `includeDirs`. 64-bit integers decode as strings, enums as names and bytes as base64 unless changed (`longs: 'BigInt' | 'Number'`, `enums: 'Number'`, `bytes: 'Array'`).

## Options

`GrpcServerOptions` / `GrpcClientOptions`:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `host` | string | server `'0.0.0.0'`, client `'localhost'` | Bind/remote host |
| `port` | number | `50051` | Port |
| `package` | string | `'orbit'` | gRPC package prefix |
| `insecure` | boolean | `true` | Use plain HTTP/2 (`false` enables TLS) |
| `credentials` | `{ key, cert, ca? }` | - | TLS key/cert (paths or buffers) |
| `protoPath` / `protoLoader` | string \| string[] / `GrpcProtoLoaderOptions` | - | `.proto` file(s) for real protobuf serialization; `protoLoader` sets parse/conversion options. Omit for the JSON fallback |
| `serializer` | `GrpcSerializer` | - | Custom message serializer overriding `protoPath` and the JSON fallback |
| `maxSendMessageLength` | number | `4 MB` | Maximum send message size |
| `maxReceiveMessageLength` | number | `4 MB` | Maximum receive message size |
| `requestTimeout` | number | `30000` | Request timeout (ms, client) |
| `keepalive` | `{ time?, timeout?, permitWithoutCalls? }` | - | HTTP/2 keepalive (client) |
