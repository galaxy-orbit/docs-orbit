# GraphQL Subscriptions

Real-time updates via WebSocket subscriptions in Orbit GraphQL.

## Setup

`GraphQLModule.forRoot` has no `subscriptions` option; the schema supports subscriptions and you attach a WebSocket server with `createSubscriptionServer`:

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

`createSubscriptionServer({ schema, context?, onConnect?, onDisconnect?, keepAlive? })` creates a `GraphQLWebSocketServer`; call `server.handleConnection(socket, request)` when a client connects (graphql-ws-style protocol: `connection_init`, `start`, `stop`, `connection_terminate`):

```typescript
import { createSubscriptionServer, GRAPHQL_SCHEMA } from '@galaxy-stack/orbit-graphql';

const app = await OrbitFactory.create(AppModule);
const schema = await app.getContainer().resolve(GRAPHQL_SCHEMA);
const subscriptionServer = createSubscriptionServer({
  schema,
  context: async ({ request, socket }) => ({ request }),
  onConnect: async (params) => ({ user: params?.user }),
  keepAlive: 30000,
});

// In your Bun WebSocket handler:
// subscriptionServer.handleConnection(ws, request);
```

`schema` can come from `app.getContainer().resolve(GRAPHQL_SCHEMA)` or from `GraphQLHandler.getSchema()`. Options: `schema` (required), `context({ request, socket })`, `onConnect(connectionParams)`, `onDisconnect(context)`, `keepAlive` (ms). `withFilter(asyncIteratorFn, filterFn)` is also exported to filter GraphQL-style iterators.

## Basic Subscription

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

`@Subscription(() => Notification, { ... })` sets the field type from the type function; when no type function is passed, the field type defaults to `String` — always pass `() => Notification`.

## Publishing Events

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

`PubSub.publish(triggerName, payload)` returns a Promise; `subscribe(triggerName, handler)` returns an id; `unsubscribe(id)`; `asyncIterator(triggers)`.

## Filtered Subscriptions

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

`filter(payload, variables, context, info)` runs for each payload; `resolve(payload, args, context, info)` transforms the payload. Guards and interceptors run when the subscription starts (see [GraphQL guards and interceptors](/guide/graphql#guards-and-interceptors)): global `APP_GUARD` providers, module `guards`, resolver `@UseGuards()` and `@Throttle()` apply to subscription fields too. For WebSocket connections, return a context with a `request` from `onConnect` so auth/throttler guards can read the headers:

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

`filter` can still inspect `context.user` for per-payload filtering.

## Client Connection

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
    complete: () => console.log('done'),
  },
);
```

`graphql-ws` is an optional client library, not an Orbit dependency.
