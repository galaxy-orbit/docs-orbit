# Đăng ký GraphQL

Cập nhật thời gian thực qua đăng ký WebSocket trong Orbit GraphQL.

## Thiết lập

`GraphQLModule.forRoot` không có tùy chọn `subscriptions`; schema hỗ trợ subscription và bạn gắn WebSocket server bằng `createSubscriptionServer`:

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { GraphQLModule } from '@galaxy-stack/orbit-graphql';

@Module({
  imports: [
    GraphQLModule.forRoot({
      path: '/graphql',
      resolvers: [NotificationsResolver],
    }),
  ],
})
export class AppModule {}
```

## WebSocket server

`createSubscriptionServer({ schema, context?, onConnect?, onDisconnect?, keepAlive? })` tạo `GraphQLWebSocketServer`; gọi `server.handleConnection(socket, request)` khi client kết nối (giao thức `graphql-ws`-style: `connection_init`, `start`, `stop`, `connection_terminate`):

```typescript
import { createSubscriptionServer } from '@galaxy-stack/orbit-graphql';

const app = await OrbitFactory.create(AppModule);
const schema = await app.getContainer().resolve(GRAPHQL_SCHEMA);
const subscriptionServer = createSubscriptionServer({
  schema,
  context: async ({ request, socket }) => ({ request }),
  onConnect: async (params) => ({ user: params?.user }),
  keepAlive: 30000,
});

// Trong handler Bun WebSocket của bạn:
// subscriptionServer.handleConnection(ws, request);
```

`schema` có thể lấy từ `app.getContainer().resolve(GRAPHQL_SCHEMA)` hoặc qua `GraphQLHandler.getSchema()`. Các tùy chọn: `schema` (bắt buộc), `context({ request, socket })`, `onConnect(connectionParams)`, `onDisconnect(context)`, `keepAlive` (ms). `withFilter(asyncIteratorFn, filterFn)` cũng được export để lọc iterator kiểu GraphQL.

## Đăng ký cơ bản

```typescript
import { Resolver, Subscription, Args, PubSub } from '@galaxy-stack/orbit-graphql';

const pubSub = new PubSub();

@Resolver()
export class NotificationsResolver {
  @Subscription(() => Notification, {
    name: 'messageAdded',
    resolve: (payload) => payload.messageAdded,
  })
  messageAdded() {
    return pubSub.asyncIterator('MESSAGE_ADDED');
  }
}
```

`@Subscription('messageAdded', { ... })` ghi tên field là `messageAdded`; khi không truyền `typeFn`, kiểu field mặc định là `String` — nên truyền `() => Notification`.

## Xuất bản sự kiện

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
export class MessagesService {
  constructor(private readonly pubSub: PubSub) {}

  async createMessage(data: CreateMessageDto) {
    const message = await this.messagesRepo.create(data);
    await this.pubSub.publish('MESSAGE_ADDED', { messageAdded: message });
    return message;
  }
}
```

`PubSub.publish(triggerName, payload)` trả về Promise; `subscribe(triggerName, handler)` trả về id; `unsubscribe(id)`; `asyncIterator(triggers)`.

## Đăng ký được lọc

```typescript
@Subscription(() => Message, {
  name: 'messageAdded',
  filter: (payload, variables) => {
    return payload.messageAdded.channelId === variables.channelId;
  },
})
messageAdded(@Args('channelId') channelId: string) {
  return pubSub.asyncIterator('MESSAGE_ADDED');
}
```

`filter(payload, variables, context, info)` chạy cho từng payload; `resolve(payload, args, context, info)` biến đổi payload. Guard và interceptor chạy khi subscription bắt đầu (xem [Guard và interceptor GraphQL](/vi/guide/graphql#guard-va-interceptor)): provider `APP_GUARD` toàn cục, `guards` cấp module, `@UseGuards()` và `@Throttle()` trên resolver cũng áp dụng cho field subscription. Với kết nối WebSocket, trả context có `request` từ `onConnect` để guard auth/throttler đọc được header:

```typescript
const ws = new GraphQLWebSocketServer({
  schema: handler.getSchema(),
  onConnect: (params: any) => ({
    request: new Request('ws://localhost/graphql', {
      headers: { authorization: params?.authorization ?? '' },
    }),
  }),
});
```

`filter` vẫn có thể xem `context.user` để lọc từng payload.

## Kết nối khách hàng

```typescript
import { createClient } from 'graphql-ws';

const client = createClient({
  url: 'ws://localhost:3000/graphql',
});

client.subscribe(
  {
    query: `subscription { messageAdded { id content } }`,
  },
  {
    next: (data) => console.log(data),
    error: (err) => console.error(err),
    complete: () => console.log('xong'),
  },
);
```
