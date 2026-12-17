# @galaxy-stack/orbit-microservices-redis

Redis pub/sub transport with a complete RESP protocol implementation.

## Installation

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-redis
```

## Features

- Complete RESP protocol encoder/decoder (`RespParser`, `RespEncoder`)
- Pub/Sub with automatic reconnection
- Separate pub/sub connections
- Request/response pattern via reply channels and event pattern via pub/sub

## Server

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-redis';

const server = MicroserviceFactory.create({
  transport: Transport.REDIS,
  options: {
    host: 'localhost',
    port: 6379,
    password: process.env.REDIS_PASSWORD,
  },
});

server.addHandler('sum', async (data: { a: number; b: number }) => data.a + data.b);
await server.listen();
```

`RedisServer` methods: `addHandler`, `listen(callback?)`, `close()`, getters `listening` and `subscribedPatterns`.

## Client

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-redis';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'REDIS_SERVICE',
        transport: Transport.REDIS,
        options: {
          host: 'localhost',
          port: 6379,
        },
      },
    ]),
  ],
})
export class AppModule {}

// Or instantiate the client directly:
import { RedisClient } from '@galaxy-stack/orbit-microservices-redis';
const client = new RedisClient({ host: 'localhost', port: 6379, password: 'secret' });
const total = await client.send<number>('calculate_total', { items: [] });
```

## Options

`RedisServerOptions` / `RedisClientOptions` (extend `RedisConnectionOptions`):

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `host` | string | `'localhost'` | Redis host |
| `port` | number | `6379` | Redis port |
| `password` | string | - | Redis password |
| `db` | number | `0` | Database index |
| `retryAttempts` | number | `10` | Reconnection attempts |
| `retryDelay` | number | `1000` | Delay between retries (ms) |
| `connectTimeout` | number | - | Connection timeout (ms) |
| `commandTimeout` | number | - | Command timeout (ms) |
| `keepAlive` | boolean | - | TCP keep-alive |
| `wildcards` | boolean | `false` | (server) enable wildcard pattern subscriptions |
| `requestTimeout` | number | `30000` | (client) request timeout (ms) |
| `serializer` | `{ serialize, deserialize }` | JSON | Custom payload serializer |

## RESP Protocol

The package exports the RESP building blocks: `RespParser`, `RespEncoder`, `parsePubSubMessage`, `RedisConnection` and types `RespValue`, `PubSubMessage`.
