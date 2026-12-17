# Giao thức TCP

Giao thức TCP gốc cho giao tiếp microservices.

## Thiết lập máy chủ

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
}, true); // true = event handler (không phản hồi)

await server.listen();
```

## Trình xử lý tin nhắn

Các decorator ghi metadata; gắn chúng vào server bằng `server.bindHandlers(instance)` (protected) hoặc thêm thủ công bằng `addHandler`:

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

## Thiết lập khách hàng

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

## Gửi tin nhắn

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

`send(pattern, data)` trả về `Promise<T>` trực tiếp (không có `.toPromise()`); `emit` là fire-and-forget.
