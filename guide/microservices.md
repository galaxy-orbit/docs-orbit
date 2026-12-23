# Microservices

Orbit supports 6 microservice transports, all implemented natively without external dependencies.

## Transports Overview

| Transport | Package | Native implementation |
|-----------|---------|-----------------------|
| TCP | `@galaxy-stack/orbit-microservices-tcp` | Newline-delimited JSON over Bun TCP |
| Redis | `@galaxy-stack/orbit-microservices-redis` | RESP + Pub/Sub |
| NATS | `@galaxy-stack/orbit-microservices-nats` | Text protocol + queue groups/wildcards |
| RabbitMQ | `@galaxy-stack/orbit-microservices-rmq` | AMQP 0-9-1 |
| Kafka | `@galaxy-stack/orbit-microservices-kafka` | Binary protocol + consumer groups |
| gRPC | `@galaxy-stack/orbit-microservices-grpc` | HTTP/2 + message framing |

Each transport package exports a `<Name>Server` and `<Name>Client` class (e.g. `TcpServer`/`TcpClient`) and registers itself in the transport registry when imported.

## Creating a Microservice

`MicroserviceFactory.create({ transport, options })` creates a server for a registered transport:

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

const server = MicroserviceFactory.create({
  transport: Transport.TCP,
  options: {
    host: '0.0.0.0',
    port: 4000,
  },
});

server.addHandler('sum', async (data: { a: number; b: number }) => data.a + data.b);
await server.listen();
console.log('Microservice running on port', server.getPort());
```

The base `Server` class provides `addHandler(pattern, handler, isEventHandler?)`, `getHandlers()`, `getHandlerByPattern(pattern)`; each transport implements `listen(callback?)` and `close()`.

## Message Patterns

Decorators live in `@galaxy-stack/orbit-microservices` and record pattern metadata on the class; wire them to a server with `server.bindHandlers(instance)` (protected — use from a subclass or `addHandler`):

```typescript
import { MessagePattern, EventPattern, Payload, Ctx } from '@galaxy-stack/orbit-microservices';

export class MathHandler {
  @MessagePattern('sum')
  sum(@Payload() data: { a: number; b: number }) {
    return data.a + data.b;
  }

  @EventPattern('user.created')
  handleUserCreated(@Payload() data: { userId: string }, @Ctx() context: any) {
    console.log('User created:', data.userId, context.getPattern());
  }
}
```

The `MessageContext` passed to handlers exposes `getPattern()`, `getData<T>()` and `getArgs()`.

## Client Proxy

### Sending Messages

`ClientProxy.send(pattern, data)` returns `Promise<T>` and `ClientProxy.emit(pattern, data)` is fire-and-forget:

```typescript
import { Injectable, Inject } from '@galaxy-stack/orbit-core';
import { ClientProxy } from '@galaxy-stack/orbit-microservices';

@Injectable()
export class MathService {
  constructor(
    @Inject('MATH_SERVICE') private client: ClientProxy,
  ) {}

  async sum(a: number, b: number): Promise<number> {
    return this.client.send<number>('sum', { a, b });
  }

  emitEvent(data: any): void {
    this.client.emit('user.created', data);
  }
}
```

### Registering Clients

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'MATH_SERVICE',
        transport: Transport.TCP,
        options: {
          host: 'localhost',
          port: 4000,
        },
      },
    ]),
  ],
})
export class AppModule {}
```

`ClientsModule.registerAsync([{ name, useFactory, inject? }])` is also available; `useFactory` returns `{ transport?, options? }`.

## Transport-Specific Features

### Redis Pub/Sub

```typescript
import { RedisServer, RedisClient } from '@galaxy-stack/orbit-microservices-redis';

const server = new RedisServer({ host: 'localhost', port: 6379 });
const client = new RedisClient({ host: 'localhost', port: 6379 });
```

### NATS Queue Groups

```typescript
import { NatsServer } from '@galaxy-stack/orbit-microservices-nats';

const server = new NatsServer({
  servers: ['nats://localhost:4222'],
  queue: 'my-queue-group',
});
```

### Kafka Consumer Groups

```typescript
import { KafkaServer } from '@galaxy-stack/orbit-microservices-kafka';

const server = new KafkaServer({
  brokers: ['localhost:9092'],
  groupId: 'my-consumer-group',
  clientId: 'my-client',
});
```

### RabbitMQ

```typescript
import { RmqServer } from '@galaxy-stack/orbit-microservices-rmq';

const server = new RmqServer({
  host: 'localhost',
  port: 5672,
  username: 'guest',
  password: 'guest',
  queue: 'my-queue',
  noAck: false,
});
```

### gRPC

```typescript
import { GrpcServer, GrpcClient } from '@galaxy-stack/orbit-microservices-grpc';

const server = new GrpcServer({
  host: '0.0.0.0',
  port: 50051,
  package: 'users',
  protoPath: './proto/users.proto', // real protobuf; omit for JSON framing
  insecure: true,
});
server.addHandler('UsersService/FindOne', async (data: { id: number }) => ({ id: data.id }));
const client = new GrpcClient({ host: 'localhost', port: 50051, package: 'users', protoPath: './proto/users.proto' });
await client.send('UsersService/FindOne', { id: 1 });
```

See [gRPC transport](/guide/microservices-grpc) for protobuf definitions, HTTP/2 details and the JSON fallback.

> There is no `Transport` class or `createMicroservice`/`connectMicroservice` on core — use `MicroserviceFactory` or each transport package's server/client classes directly.
