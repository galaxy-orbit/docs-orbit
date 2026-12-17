# @galaxy-stack/orbit-microservices-tcp

Native TCP transport for microservices — full implementation without external dependencies.

## Installation

```bash
bun add @galaxy-stack/orbit-microservices @galaxy-stack/orbit-microservices-tcp
```

## Features

- Newline-delimited JSON protocol over Bun native TCP (`Bun.listen` / `Bun.connect`)
- Request/response pattern and event pattern (fire-and-forget)
- Automatic reconnection with retry attempts
- Client and server classes registered via `registerTransport(Transport.TCP, ...)`

## Server

Importing the transport package registers it. Create a server through `MicroserviceFactory` or instantiate `TcpServer` directly:

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

const server = MicroserviceFactory.create({
  transport: Transport.TCP,
  options: { host: '0.0.0.0', port: 3001 },
});

server.addHandler('sum', async (data: { a: number; b: number }) => data.a + data.b);
await server.listen();
console.log('TCP microservice listening on', server.getHost(), server.getPort());
```

`TcpServer` methods: `addHandler(pattern, handler, isEventHandler?)`, `listen(callback?)`, `close()`, `getHost()`, `getPort()`.

## Client

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'TCP_SERVICE',
        transport: Transport.TCP,
        options: {
          host: 'localhost',
          port: 3001,
        },
      },
    ]),
  ],
})
export class AppModule {}

// Or instantiate the client class directly:
import { TcpClient } from '@galaxy-stack/orbit-microservices-tcp';
const client = new TcpClient({ host: 'localhost', port: 3001 });
const sum = await client.send<number>('sum', { a: 1, b: 2 });
```

## Options

`TcpOptions` (`{ host?, port?, retryAttempts?, retryDelay? }`):

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `host` | string | server `'0.0.0.0'`, client `'localhost'` | Server/remote host |
| `port` | number | `3001` | Server port |
| `retryAttempts` | number | `3` | Reconnection attempts |
| `retryDelay` | number | `1000` | Delay between retries (ms) |

## Protocol

TCP transport uses newline-delimited JSON: each frame is one `JSON.stringify({ pattern, data, id })` line terminated by `\n`; responses are `{ response, err, id }\n`.
