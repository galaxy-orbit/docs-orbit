# @galaxy-stack/orbit-cqrs

CQRS (Command Query Responsibility Segregation) cho Orbit, mô phỏng `@nestjs/cqrs`: bus command/query dùng async/await, `EventBus` và saga dựa trên RxJS, cùng khám phá DI tự động.

- Decorator `@CommandHandler()`, `@QueryHandler()`, `@EventsHandler()`
- `CommandBus`, `QueryBus`, `EventBus` tự động khám phá qua DI
- `@Saga()` + `ofType()` — luồng sự kiện sống lâu, phát ra command (RxJS)
- `EventPublisher` + `AggregateRoot` với `apply()`, `getUncommittedEvents()`, `commit()`
- `UnhandledExceptionBus` để chuyển tiếp lỗi từ bus
- Module toàn cục `CqrsModule.forRoot()` / `forRootAsync()`

## Cài đặt

```bash
bun add @galaxy-stack/orbit-cqrs @galaxy-stack/orbit-core @galaxy-stack/orbit-common rxjs
```

`rxjs ^7.8.2` là phụ thuộc trực tiếp của `@galaxy-stack/orbit-cqrs` và là nền tảng cho `EventBus`, `ofType()` và luồng `@Saga()`. Cần nạp `reflect-metadata` một lần khi khởi động (Orbit core tự nạp khi import).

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
| `@Saga()` | method hoặc property | Đánh dấu saga: hàm nhận luồng sự kiện (`Observable<IEvent>`) và trả về `Observable` command. Xem [Saga](#saga). |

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

`EventBus` cũng là một RxJS `Observable<IEvent>` (`EventBus extends ObservableBus<IEvent>`): mỗi lần `publish()` đẩy sự kiện vào `Subject` nội bộ, nên bạn có thể subscribe thủ công hoặc pipe sự kiện qua các operator như `ofType()`:

```typescript
import { ofType, EventBus } from '@galaxy-stack/orbit-cqrs';

eventBus.pipe(ofType(UserCreated)).subscribe((event) => {
  console.log('user created', event.id);
});
```

`ofType(...eventClasses)` lọc bằng `instanceof` gốc và thu hẹp kiểu sự kiện, nên kết hợp được với mọi operator RxJS (`map`, `filter`, `mergeMap`, `bufferTime`, …).

### UnhandledExceptionBus

```typescript
const unhandled = await app.getContainer().resolve(UnhandledExceptionBus);
const off = unhandled.subscribe((error) => logger.error(error));
```

`subscribe(listener)` trả hàm huỷ đăng ký; `hasListeners()` và `publish(error)` cũng có sẵn.

## Saga

Saga lắng nghe luồng sự kiện và biến sự kiện đáng chú ý thành command. Trang trí method hoặc property arrow-function của provider bằng `@Saga()`; host phải là provider singleton (scope mặc định) để subscription sống suốt vòng đời ứng dụng:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { Saga, ofType, type IEvent } from '@galaxy-stack/orbit-cqrs';
import { Observable, map, filter } from 'rxjs';

@Injectable()
export class OrderSaga {
  @Saga()
  orderCreated = (events$: Observable<IEvent>) =>
    events$.pipe(
      ofType(OrderCreated),
      filter((event) => event.total > 100),
      map((event) => new RequestApproval(event.orderId))
    );

  @Saga()
  orderCancelled(events$: Observable<IEvent>) {
    return events$.pipe(
      ofType(OrderCancelled),
      map((event) => new NotifyCustomer(event.orderId))
    );
  }
}

@Module({
  imports: [CqrsModule.forRoot()],
  providers: [OrderStore, RequestApprovalHandler, NotifyCustomerHandler, OrderSaga],
})
export class AppModule {}
```

Cách saga chạy:

- **Khám phá** — saga được tự động khám phá từ provider DI (và từ `CqrsModule.forRoot({ sagas: [...] })`, các entry trong `handlers` mang metadata `@Saga()`, hoặc `eventBus.registerSagas([...])` tường minh). Việc khám phá diễn ra trong `onModuleInit` khi app khởi động và lazily ở lần `publish()` đầu tiên khi bus được resolve thủ công không qua `listen()`.
- **Luồng sự kiện** — mỗi saga được đăng ký sẽ được gọi với `EventBus` (một `Observable<IEvent>`) và phải trả về `Observable`. Trả về thứ khác sẽ ném `InvalidSagaException`.
- **Thực thi command** — giá trị truthy do stream trả về được xem là command (giá trị falsy như `null`/`undefined` bị bỏ qua) và được thực thi qua `CommandBus.execute()` theo thứ tự. Kết quả command không được phát lại; hãy dùng `@EventsHandler` / `@Saga()` riêng cho công việc tiếp theo.
- **Đăng ký** — `eventBus.registerSagas([...])` nhận wrapper kiểu Nest (`{ metatype, instance, isDependencyTreeStatic?() }`), class saga và instance saga. Host đã có sẵn instance được subscribe đồng bộ; host chỉ có class sẽ được resolve qua DI (promise trả về resolve khi đã subscribe xong). `eventBus.registerSaga(fn, context?)` đăng ký trực tiếp một hàm.
- **Lỗi** — lỗi của stream saga, hoặc lỗi của command do saga phát ra (kể cả command không có handler), được chuyển tới `UnhandledExceptionBus` khi có listener. Không có listener thì lỗi được log và stream saga vẫn được subscribe, nên saga lỗi không bao giờ làm sập việc publish sự kiện. Ngữ nghĩa lỗi của `@EventsHandler` không đổi: không có listener thì `publish()` reject.
- **Scope** — host saga phải là singleton tĩnh. Host scope request hoặc transient (kể cả provider phụ thuộc gián tiếp vào provider scope REQUEST) ném `UnsupportedSagaScopeException`. Khi khám phá tự động lazily, các host này được log và bỏ qua để phần còn lại của app tiếp tục chạy.
- **Vòng đời** — `EventBus.onModuleDestroy()` huỷ subscription của mọi luồng saga; `app.close()` dọn saga. Khám phá tự động tắt sau khi shutdown; `registerSaga()` / `registerSagas()` vẫn dùng tường minh được, và `eventBus.reset()` xoá handler/saga đã cache rồi subscribe lại ở lần publish kế tiếp.

Với unit test không có DI, gọi `eventBus.registerSaga(fn)` hoặc `eventBus.registerSagas([new MySaga()])` trực tiếp sau khi khởi tạo bus:

```typescript
const eventBus = new EventBus(new ExplorerService(undefined, { handlers: [...] }));
eventBus.registerSagas([new OrderSaga()]);
await eventBus.publish(new OrderCreated(1, 200));
```

Lưu ý: command do saga phát ra chạy bất đồng bộ so với lời gọi `publish()` đã kích hoạt nó (`publish()` resolve sau khi handler sự kiện xong, không chờ mọi command của saga). Trong HTTP handler, hãy chờ trạng thái mong đợi khi assert side effect của saga.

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
CqrsModule.forRoot({ handlers?: any[], sagas?: any[], global?: boolean })  // global: true mặc định
CqrsModule.forRootAsync({ imports?, inject?, useFactory, global? })
```

Provider được export: `CQRS_MODULE_OPTIONS`, `ExplorerService`, `UnhandledExceptionBus`, `CommandBus`, `QueryBus`, `EventBus`, `EventPublisher`. Export công khai còn có `ObservableBus`, `ofType`, `Saga`, `getSagaMetadata`, `SAGA_METADATA`, `ISaga`, `InvalidSagaException` và `UnsupportedSagaScopeException`.

## Ghi chú chuyển từ NestJS

| NestJS | Orbit |
|---|---|
| `@nestjs/cqrs` | `@galaxy-stack/orbit-cqrs` |
| `CommandBus.execute` trả `Observable` | trả `Promise` (dùng `await`) |
| `ModuleRef` resolve DI | `Container` của Orbit (tự inject) |
| `@Saga()` + `ofType()` | Có sẵn — cùng decorator và operator RxJS; instance host resolve từ DI của Orbit |
| `EventBus` là RxJS `Observable` | Có sẵn — `EventBus extends ObservableBus<IEvent>` |
| `EventPublisher` với RxJS `Subject` | Chỉ dispatch async trong tiến trình |
| `UnhandledExceptionBus` payload `{ cause, exception }` | Listener nhận chính `Error` (`subscribe()` / `publish()`) |
| Ngoại lệ host saga scope request | `UnsupportedSagaScopeException` (phát hiện scope REQUEST gián tiếp qua DI của Orbit) |

Aggregate root không kế thừa mixin riêng của Nest; dùng `EventPublisher.mergeObjectContext()` / `mergeClassContext()` như trên.

Khác biệt với saga của NestJS cần lưu ý:

- `EventBus.publish()` dispatch handler `@EventsHandler` và await chúng trước khi resolve, còn việc thực thi command của saga là bất đồng bộ. Publisher mặc định của NestJS phát vào subject đồng bộ; Orbit làm cả hai.
- Lỗi command của saga được báo một lần (CommandBus và EventBus dùng chung `UnhandledExceptionBus` và event bus chống trùng).
- Không có tùy chọn `rethrowUnhandled`: lỗi chưa xử lý luôn được chuyển tiếp khi có listener và được log nếu không.
- Host saga được resolve sớm trong lúc khám phá (`onModuleInit`), và mỗi method được trang trí chỉ được subscribe một lần cho mỗi instance host.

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
  Saga,
  getSagaMetadata,
  SAGA_METADATA,
  ObservableBus,
  ofType,
  CqrsError,
  CommandHandlerNotFoundException,
  QueryHandlerNotFoundException,
  UnhandledEventException,
  InvalidCommandHandlerException,
  InvalidQueryHandlerException,
  InvalidEventHandlerException,
  InvalidSagaException,
  UnsupportedSagaScopeException,
  CQRS_MODULE_OPTIONS,
  type ISaga,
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
