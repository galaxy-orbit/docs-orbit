# TCP Transport

Native TCP transport for microservices communication.

## Server Setup

```typescript
import { MicroserviceFactory, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

const server = MicroserviceFactory.create({
  transport: Transport.TCP,
  options: {
    host: '0.0.0.0',
    port: 3001,
  },
});

server.addHandler('users.findOne', async (data: { id: number }) => {
  return usersService.findById(data.id);
});
server.addHandler('users.created', async (user: any) => {
  await emailService.sendWelcome(user.email);
}, true); // true = event handler (no response)

await server.listen();
```

## Message Handlers

Decorators record metadata; wire them to the server with `server.bindHandlers(instance)` (protected) or add them manually with `addHandler`:

```typescript
import { MessagePattern, EventPattern, Payload } from '@galaxy-stack/orbit-microservices';

export class UsersHandler {
  @MessagePattern('users.findOne')
  async findUser(@Payload() data: { id: number }) {
    return this.usersService.findById(data.id);
  }

  @EventPattern('users.created')
  async handleUserCreated(@Payload() user: User) {
    await this.emailService.sendWelcome(user.email);
  }
}
```

## Client Setup

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ClientsModule, Transport } from '@galaxy-stack/orbit-microservices';
import '@galaxy-stack/orbit-microservices-tcp';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'USERS_SERVICE',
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
```

## Sending Messages

```typescript
import { Injectable, Inject } from '@galaxy-stack/orbit-core';
import { ClientProxy } from '@galaxy-stack/orbit-microservices';

@Injectable()
export class OrdersService {
  constructor(@Inject('USERS_SERVICE') private client: ClientProxy) {}

  async getUser(id: number) {
    return this.client.send('users.findOne', { id });
  }

  async notifyUserCreated(user: User) {
    this.client.emit('users.created', user);
  }
}
```

`send(pattern, data)` returns `Promise<T>` directly (no `.toPromise()`); `emit` is fire-and-forget.

See [@galaxy-stack/orbit-microservices-tcp](/packages/microservices-tcp) for options and the wire protocol.
