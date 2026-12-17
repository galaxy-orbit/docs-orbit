# @galaxy-stack/orbit-microservices

Base package for microservice communication.

## Installation

```bash
bun add @galaxy-stack/orbit-microservices

# Choose transport(s)
bun add @galaxy-stack/orbit-microservices-tcp
bun add @galaxy-stack/orbit-microservices-redis
bun add @galaxy-stack/orbit-microservices-nats
bun add @galaxy-stack/orbit-microservices-rmq
bun add @galaxy-stack/orbit-microservices-kafka
bun add @galaxy-stack/orbit-microservices-grpc
```

## Available Transports

| Package | Transport | Server / Client classes | Protocol |
|---------|-----------|-------------------------|----------|
| `@galaxy-stack/orbit-microservices-tcp` | `Transport.TCP` | `TcpServer` / `TcpClient` | Newline-delimited JSON over TCP |
| `@galaxy-stack/orbit-microservices-redis` | `Transport.REDIS` | `RedisServer` / `RedisClient` | RESP + Pub/Sub |
| `@galaxy-stack/orbit-microservices-nats` | `Transport.NATS` | `NatsServer` / `NatsClient` | NATS text protocol |
| `@galaxy-stack/orbit-microservices-rmq` | `Transport.RMQ` | `RmqServer` / `RmqClient` | AMQP 0-9-1 |
| `@galaxy-stack/orbit-microservices-kafka` | `Transport.KAFKA` | `KafkaServer` / `KafkaClient` | Kafka binary protocol |
| `@galaxy-stack/orbit-microservices-grpc` | `Transport.GRPC` | `GrpcServer` / `GrpcClient` | HTTP/2 + gRPC framing |

Each transport package registers itself when imported (`registerTransport`) and exports its server and client classes. `getTransport(transport)` returns the registered `{ server, client }` pair.

## Creating a Microservice Server

Import the transport package for its registration side effect, then create a server with `MicroserviceFactory.create()` (or instantiate the server class directly):

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

async function bootstrap() {
  const server = MicroserviceFactory.create({
    transport: Transport.TCP,
    options: { host: '0.0.0.0', port: 4000 },
  });

  server.addHandler('sum', async (data: { a: number; b: number }) => data.a + data.b);
  server.addHandler('user.created', async (data: { userId: string }) => {
    console.log('User created:', data.userId);
  }, true); // isEventHandler = true

  await server.listen();
}
```

`Server` (abstract base) exposes `addHandler(pattern, handler, isEventHandler?)`, `getHandlers()`, `getHandlerByPattern(pattern)`, `listen(callback?)`, `close()`. Handler signature is `(data, context?)`; the context is a `MessageContext` with `getPattern()`, `getData()`, and `getArgs()`. Subclasses can call `bindHandlers(instance)` (protected) to register methods decorated with `@MessagePattern` / `@EventPattern` from a controller instance.

## Message Handlers

### Request-Response

```typescript
import { MessagePattern, Payload } from '@galaxy-stack/orbit-microservices';

export class MathController {
  @MessagePattern('sum')
  sum(data: { a: number; b: number }) {
    return data.a + data.b;
  }

  @MessagePattern({ cmd: 'multiply' })
  multiply(data: { a: number; b: number }) {
    return data.a * data.b;
  }
}
```

`@MessagePattern(pattern)` and `@EventPattern(pattern)` store pattern metadata on the controller class (retrievable via the `PATTERN_METADATA` symbol). Patterns can be strings or objects.

### Event-Based

```typescript
import { EventPattern, Ctx, MessageContext } from '@galaxy-stack/orbit-microservices';

export class NotificationController {
  @EventPattern('user.created')
  handleUserCreated(data: { userId: string }) {
    console.log('User created:', data.userId);
  }

  @EventPattern('order.*')
  handleOrderEvents(data: any, @Ctx() context: MessageContext) {
    console.log('Order event:', context.getPattern());
  }
}
```

`@Payload(property?)` and `@Ctx()` are parameter metadata decorators (for frameworks that resolve handler arguments); the built-in `Server.handleMessage()` invokes handlers as `handler(data, context)`.

## Client Proxy

### Registration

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

`ClientsModule.register(registrations)` provides each client under its `name` token; `ClientsModule.registerAsync({ name, useFactory, inject?, transport? })` is also available.

### Sending Messages

```typescript
import { Injectable, Inject } from '@galaxy-stack/orbit-core';
import { ClientProxy } from '@galaxy-stack/orbit-microservices';

@Injectable()
export class MathService {
  constructor(
    @Inject('MATH_SERVICE') private client: ClientProxy,
  ) {}

  async sum(a: number, b: number): Promise<number> {
    return this.client.send('sum', { a, b });
  }

  emitEvent(data: any): void {
    this.client.emit('user.created', data);
  }
}
```

`ClientProxy` methods: `send<TResult>(pattern, data)` (request/response, lazily connects), `emit(pattern, data)` (fire-and-forget), `connect()`, `close()`.

## Context

```typescript
import { MessageContext } from '@galaxy-stack/orbit-microservices';

function handler(data: any, ctx: MessageContext) {
  console.log('Pattern:', ctx.getPattern());
  console.log('Data:', ctx.getData());
}
```

## Hybrid Application

There is no `app.connectMicroservice()` API — run the HTTP app and the microservice server side by side:

```typescript
import { BunFactory } from '@galaxy-stack/orbit-core';
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

const app = await BunFactory.create(AppModule);

const tcpServer = MicroserviceFactory.create({
  transport: Transport.TCP,
  options: { host: '0.0.0.0', port: 4000 },
});
tcpServer.addHandler('ping', async () => 'pong');
await tcpServer.listen();

await app.listen(3000);
```

## Transports & Client Options

- TCP (`TcpClient` / `TcpServer`): `{ host?, port?, retryAttempts?, retryDelay? }` — newline-delimited JSON packets (`{ pattern, data, id }`).
- Redis (`RedisClient` / `RedisServer`): `{ host?, port?, password?, db?, wildcards?, serializer?, retryAttempts?, retryDelay? }` — request/reply over Redis Pub/Sub.
- NATS (`NatsClient` / `NatsServer`): `{ host?, port?, servers?, user?, pass?, token?, queue?, maxReconnectAttempts?, reconnectTimeWait? }`.
- RabbitMQ (`RmqClient` / `RmqServer`): `{ urls?, host?, port?, username?, password?, vhost?, queue?, queueOptions?, prefetchCount?, noAck?, persistent?, requeue? }`.
- Kafka (`KafkaClient` / `KafkaServer`): `{ brokers?, clientId?, groupId?, sessionTimeout?, heartbeatInterval?, autoCommit?, autoCommitInterval? }`.

Serialization is JSON by default (some transports accept custom `serializer`/`deserializer` or `serializer: { serialize, deserialize }` options); there is no separate `JsonSerializer` class.

## Exports

```typescript
export {
  ClientsModule,
  ClientProxy,
  MicroserviceFactory,
  Server,
  MessagePattern,
  EventPattern,
  GrpcMethod,
  GrpcStreamMethod,
  Payload,
  Ctx,
  Client,
  Transport,
  registerTransport,
  getTransport,
};
```
