# @galaxy-stack/orbit-microservices-kafka

Kafka transport with consumer groups and partition assignment.

## Installation

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-kafka
```

## Features

- Complete Kafka binary protocol (`KafkaEncoder`, `KafkaDecoder`, `KafkaProtocol`)
- Consumer group protocol (JoinGroup / SyncGroup / Heartbeat / LeaveGroup)
- Range partition assignment
- Fetch and Produce operations
- Offset management with auto-commit
- Multi-broker connection with metadata refresh

## Server

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-kafka';

const server = MicroserviceFactory.create({
  transport: Transport.KAFKA,
  options: {
    brokers: ['localhost:9092'],
    clientId: 'my-consumer',
    groupId: 'my-group',
    heartbeatInterval: 3000,
    autoCommit: true,
  },
});

server.addHandler('math/Sum', async (data: { a: number; b: number }) => data.a + data.b);
await server.listen();
```

The server maps each pattern to a request topic `orbit-rpc-<pattern with "/" → "-">` (e.g. `math/Sum` → `orbit-rpc-math-Sum`), fetches RPC records with the consumer group, replies on the reply topic, and commits offsets (unless `autoCommit: false`). Register event patterns with `addHandler(pattern, handler, true)`; they consume from `orbit-event-<pattern>` without waiting for a reply.

## Client

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-kafka';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'KAFKA_SERVICE',
        transport: Transport.KAFKA,
        options: {
          brokers: ['localhost:9092'],
          clientId: 'my-producer',
        },
      },
    ]),
  ],
})
export class AppModule {}

// Or instantiate the client directly:
import { KafkaClient } from '@galaxy-stack/orbit-microservices-kafka';
const client = new KafkaClient({ brokers: ['localhost:9092'], clientId: 'my-producer' });
const sum = await client.send<number>('math/Sum', { a: 1, b: 2 });
```

## Options

`KafkaServerOptions` / `KafkaClientOptions`:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `brokers` | string[] | `['localhost:9092']` | Kafka broker addresses |
| `clientId` | string | `'orbit-server'` / `'orbit-client'` | Client id |
| `groupId` | string | `'orbit-group'` | Consumer group (server) |
| `sessionTimeout` | number | `30000` | Session timeout (ms, server) |
| `heartbeatInterval` | number | `3000` | Heartbeat interval (ms, server) |
| `autoCommit` | boolean | `true` | Auto-commit offsets (server) |
| `autoCommitInterval` | number | `5000` | Auto-commit interval (ms, server) |
| `acks` | number | `-1` | Produce acks (client) |
| `timeout` | number | `30000` | Request timeout (ms, client) |
| `compression` | string | `'none'` | Produce compression |
| `serializer` / `deserializer` | function | JSON | Custom payload codec |

There is no `client.getService()` API — call `ClientProxy.send(pattern, data)` / `emit(pattern, data)` (or `KafkaClient.send`) directly with a `service/Method` string or `{ service, method }` object.
