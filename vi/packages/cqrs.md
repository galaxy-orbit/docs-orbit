# @galaxy-stack/orbit-cqrs

CQRS (Command Query Responsibility Segregation) cho Orbit, mô phỏng `@nestjs/cqrs` nhưng dùng async/await thay vì RxJS.

- Decorator `@CommandHandler()`, `@QueryHandler()`, `@EventsHandler()`
- `CommandBus`, `QueryBus`, `EventBus` tự động khám phá qua DI
- `EventPublisher` + `AggregateRoot` với `apply()`, `getUncommittedEvents()`, `commit()`
- `UnhandledExceptionBus` để chuyển tiếp lỗi từ bus
- Module toàn cục `CqrsModule.forRoot()` / `forRootAsync()`

## Cài đặt

```bash
bun add @galaxy-stack/orbit-cqrs @galaxy-stack/orbit-core @galaxy-stack/orbit-common
```

Cần nạp `reflect-metadata` một lần khi khởi động (Orbit core tự nạp khi import).

## Bắt đầu nhanh

```typescript
import { Module, Controller, Post, Body, Get, Param } from '@galaxy-stack/orbit-core';
import {
  CqrsModule, CommandBus, QueryBus, EventBus,
  CommandHandler, QueryHandler, EventsHandler,
  type ICommand, type IQuery, type IEvent,
  type ICommandHandler, type IQueryHandler, type IEventHandler,
} from '@galaxy-stack/orbit-cqrs';

// ---- tin nhắn ----
export class CreateUser implements ICommand {
  constructor(public readonly email: string) {}
}
export class GetUser implements IQuery {
  constructor(public readonly id: number) {}
}
export class UserCreated implements IEvent {
  constructor(public readonly id: number, public readonly email: string) {}
}

// ---- handler (tự khám phá từ DI) ----
@CommandHandler(CreateUser)
export class CreateUserHandler implements ICommandHandler<CreateUser, { id: number }> {
  constructor(private readonly users: UsersService, private readonly eventBus: EventBus) {}
  async execute(command: CreateUser) {
    const user = await this.users.create(command.email);
    await this.eventBus.publish(new UserCreated(user.id, user.email));
    return { id: user.id };
  }
}

@QueryHandler(GetUser)
export class GetUserHandler implements IQueryHandler<GetUser, User | null> {
  constructor(private readonly users: UsersService) {}
  execute(query: GetUser) { return this.users.findById(query.id); }
}

@EventsHandler(UserCreated)
export class SendWelcomeEmail implements IEventHandler<UserCreated> {
  constructor(private readonly mail: MailService) {}
  async handle(event: UserCreated) { await this.mail.sendWelcome(event.email); }
}

// ---- controller ----
@Controller('users')
export class UsersController {
  constructor(private readonly commandBus: CommandBus, private readonly queryBus: QueryBus) {}

  @Post()
  create(@Body() body: { email: string }) {
    return this.commandBus.execute(new CreateUser(body.email));
  }

  @Get(':id')
  get(@Param('id') id: string) {
    return this.queryBus.execute(new GetUser(Number(id)));
  }
}

@Module({
  imports: [CqrsModule.forRoot()],
  controllers: [UsersController],
  providers: [UsersService, CreateUserHandler, GetUserHandler, SendWelcomeEmail, MailService],
})
export class AppModule {}
```

Handler là provider Orbit thông thường: đăng ký trong module sở hữu tính năng. Ở lần dispatch đầu tiên, explorer quét container DI tìm class có decorator handler và resolve qua container, nên constructor injection (service, `EventBus`, `CommandBus`, …) hoạt động ngay.

## Decorator

| Decorator | Gắn vào | Tác dụng |
|---|---|---|
| `@CommandHandler(CommandClass, { id? })` | class hoặc method | Định tuyến command của lớp đó tới `execute()` hoặc method được trang trí. |
| `@QueryHandler(QueryClass, { id? })` | class hoặc method | Định tuyến query tới `execute()` hoặc method được trang trí. |
| `@EventsHandler(...EventClasses)` | class hoặc method | Gọi `handle(event)` (hoặc method được trang trí) cho mọi lớp sự kiện được liệt kê. |

### Handler cấp phương thức

Decorator có thể đặt trên method của provider; method đó được gọi thay vì `execute()`/`handle()`:

```typescript
@Injectable()
export class UsersProjection {
  @EventsHandler(UserCreated, UserUpdated)
  async onUserChanged(event: UserCreated | UserUpdated) { /* ... */ }
}
```

### Bộ phân biệt (discriminator)

Thêm `id` vào decorator và `commandId` / `queryId` vào instance tin nhắn để chọn giữa nhiều handler cùng lớp:

```typescript
@CommandHandler(SyncUsers, { id: 'full' }) class FullSync { /* ... */ }
@CommandHandler(SyncUsers, { id: 'delta' }) class DeltaSync { /* ... */ }

await commandBus.execute(Object.assign(new SyncUsers(), { commandId: 'delta' }));
```

## Các Bus

### CommandBus / QueryBus

```typescript
await commandBus.execute<TResult>(new CreateUser('a@b.c'));
await queryBus.execute<TResult>(new GetUser(1));
```

- Không có handler → `CommandHandlerNotFoundException` / `QueryHandlerNotFoundException` (kèm `commandName` / `queryName`).
- Handler thiếu `execute()` → `InvalidCommandHandlerException` / `InvalidQueryHandlerException`.
- Đăng ký thủ công (test hoặc không qua DI): `bus.register([HandlerClass, handlerInstance])` hoặc `CqrsModule.forRoot({ handlers: [...] })`.
- `bus.hasHandler(MessageClass)` cho biết đã có dispatcher (sau lần khám phá/đăng ký đầu).
- `bus.reset()` xoá binding đã cache.

### EventBus

```typescript
await eventBus.publish(new UserCreated(1, 'a@b.c'));
await eventBus.publishAll([new UserCreated(1, 'a'), new UserDeleted(1)]);
await eventBus.handlerCount(UserCreated);
```

Handler sự kiện chạy tuần tự và được await theo thứ tự khám phá. Lỗi được chuyển tới `UnhandledExceptionBus` khi có listener; nếu không, lời gọi publish reject (bọc trong `UnhandledEventException`).

### UnhandledExceptionBus

```typescript
const unhandled = await app.getContainer().resolve(UnhandledExceptionBus);
const off = unhandled.subscribe((error) => logger.error(error));
```

`subscribe(listener)` trả hàm huỷ đăng ký; `hasListeners()` và `publish(error)` cũng có sẵn.

## EventPublisher + AggregateRoot

```typescript
class Order extends AggregateRoot {
  private status = 'new';
  constructor(public readonly id: string) { super(); }
  confirm() {
    this.status = 'confirmed';
    this.apply(new OrderConfirmed(this.id));
  }
}

const order = eventPublisher.mergeObjectContext(new Order('o-1'));
order.confirm();
await order.publishAll(order.getUncommittedEvents());
order.commit();

// Hoặc gộp publish/publishAll vào lớp:
const ContextualOrder = eventPublisher.mergeClassContext(Order);
const o2 = new ContextualOrder('o-2');
```

API `AggregateRoot`: `apply(event)`, `getUncommittedEvents()` (trả bản sao), `hasUncommittedEvents()`, `commit()`.

## Module

```typescript
CqrsModule.forRoot({ handlers?: any[], global?: boolean })  // global: true mặc định
CqrsModule.forRootAsync({ imports?, inject?, useFactory, global? })
```

Provider được export: `CQRS_MODULE_OPTIONS`, `ExplorerService`, `UnhandledExceptionBus`, `CommandBus`, `QueryBus`, `EventBus`, `EventPublisher`.

## Ghi chú chuyển từ NestJS

| NestJS | Orbit |
|---|---|
| `@nestjs/cqrs` | `@galaxy-stack/orbit-cqrs` |
| `CommandBus.execute` trả `Observable` | trả `Promise` (dùng `await`) |
| `ModuleRef` resolve DI | `Container` của Orbit (tự inject) |
| Saga (`@Saga()`) | Không có — ghép sự kiện bằng `EventBus` / `EventPublisher` |
| `EventPublisher` với RxJS `Subject` | Chỉ dispatch async trong tiến trình |
| `UnhandledExceptionBus` | Dựa trên listener `subscribe()` / `publish()` |

Aggregate root không kế thừa mixin riêng của Nest; dùng `EventPublisher.mergeObjectContext()` / `mergeClassContext()` như trên.

## Xuất khẩu

```typescript
export {
  CqrsModule,
  CommandBus,
  QueryBus,
  EventBus,
  EventPublisher,
  UnhandledExceptionBus,
  ExplorerService,
  AggregateRoot,
  CommandHandler,
  QueryHandler,
  EventsHandler,
  CqrsError,
  CommandHandlerNotFoundException,
  QueryHandlerNotFoundException,
  UnhandledEventException,
  InvalidCommandHandlerException,
  InvalidQueryHandlerException,
  InvalidEventHandlerException,
  CQRS_MODULE_OPTIONS,
  type ICommand,
  type IQuery,
  type IEvent,
  type ICommandHandler,
  type IQueryHandler,
  type IEventHandler,
  type CqrsModuleOptions,
  type CqrsModuleAsyncOptions,
};
```
