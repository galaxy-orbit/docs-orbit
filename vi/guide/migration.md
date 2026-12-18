# Di chuyển từ NestJS

Orbit cung cấp công cụ di chuyển để giúp bạn chuyển đổi từ các dự án NestJS.

## Di chuyển tự động

### Phân tích dự án của bạn

Đầu tiên, phân tích dự án của bạn để kiểm tra tính tương thích:

```bash
orbit migrate analyze ./my-nestjs-app
```

Lệnh này sẽ hiển thị:
- Các phụ thuộc của NestJS và các tương đương trong Orbit
- Các file TypeScript cần cập nhật
- Các mục cần xem xét thủ công

### Chạy di chuyển

Di chuyển dự án của bạn:

```bash
# Xem trước thay đổi (chạy thử)
orbit migrate ./my-nestjs-app --dry-run

# Áp dụng thay đổi
orbit migrate ./my-nestjs-app
```

Công cụ di chuyển sẽ:
- Cập nhật import từ `@nestjs/*` sang `@galaxy-stack/orbit-*` (`@nestjs/common` tách thành core + common)
- Viết lại `NestFactory.create` thành `OrbitFactory.create` (đổi tên import và bỏ tham số generic); `NestFactory.createMicroservice` / `createApplicationContext` được báo kèm thay thế thật (`MicroserviceFactory.create`, hoặc `OrbitFactory.create` + `app.close()`)
- Viết lại `bcrypt.hash`/`bcrypt.compare` thành `Bun.password.hash`/`Bun.password.verify` và `AuthGuard('jwt')` thành `JwtAuthGuard` do DI cung cấp từ `@galaxy-stack/orbit-auth`
- Cập nhật `package.json` (thêm `@galaxy-stack/orbit-*` + `reflect-metadata`, bỏ `@nestjs/cli`/`@nestjs/schematics`, đổi `@nestjs/testing` sang `@galaxy-stack/orbit-testing`) và `src/main.ts`
- Sao lưu file đã sửa thành `<file>.bak` (tắt bằng `--skip-backup`)

Công cụ **không** viết lại module, controller, DTO hay code database, và không có tùy chọn `--skip-git`. Hãy chạy `orbit migrate analyze ./my-nestjs-app` trước.

### Chỉ cập nhật nhập

Nếu bạn muốn chỉ cập nhật phần nhập:

```bash
orbit migrate imports ./my-nestjs-app
```

## Ánh xạ nhập

| NestJS | Orbit |
|--------|-----------|
| `@nestjs/common` | `@galaxy-stack/orbit-common` |
| `@nestjs/core` | `@galaxy-stack/orbit-core` |
| `@nestjs/config` | `@galaxy-stack/orbit-config` |
| `@nestjs/graphql` | `@galaxy-stack/orbit-graphql` |
| `@nestjs/microservices` | `@galaxy-stack/orbit-microservices` |
| `@nestjs/websockets` | `@galaxy-stack/orbit-websockets` |
| `@nestjs/schedule` | `@galaxy-stack/orbit-schedule` |
| `@nestjs/terminus` | `@galaxy-stack/orbit-terminus` |
| `@nestjs/throttler` | `@galaxy-stack/orbit-throttler` |
| `@nestjs/jwt` | `@galaxy-stack/orbit-auth` |
| `@nestjs/passport` | `@galaxy-stack/orbit-auth` |
| `@nestjs/cache-manager` | `@galaxy-stack/orbit-cache` |
| `@nestjs/swagger` | `@galaxy-stack/orbit-swagger` (helper mapped-type `PartialType`/`PickType`/`OmitType`/`IntersectionType` → `@galaxy-stack/orbit-mapped-types`) |
| `@nestjs/cqrs` | `@galaxy-stack/orbit-cqrs` |
| `@nestjs/mapped-types` | `@galaxy-stack/orbit-mapped-types` |
| `@nestjs/testing` | `@galaxy-stack/orbit-testing` |
| `@nestjs/platform-express` | `@galaxy-stack/orbit-platform-bun` |
| `@nestjs/platform-fastify` | `@galaxy-stack/orbit-platform-bun` |

## Di chuyển thủ công

### Cơ sở dữ liệu (TypeORM → Drizzle)

Orbit sử dụng Drizzle ORM thay vì TypeORM:

```typescript
// Trước (TypeORM)
import { Entity, Column, PrimaryGeneratedColumn } from 'typeorm';

@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;
}

// Sau (Drizzle + entity của orbit-database)
import { Entity, Column, PrimaryGeneratedColumn } from '@galaxy-stack/orbit-database';

@Entity('users')
export class User {
  @PrimaryGeneratedColumn('increment')
  id!: number;

  @Column()
  name!: string;
}
```

Mẫu Repository:

```typescript
// Trước (TypeORM)
@InjectRepository(User)
private userRepository: Repository<User>

// Sau (Orbit)
import { InjectRepository, Repository } from '@galaxy-stack/orbit-database';

constructor(@InjectRepository(User) private userRepository: Repository<User>) {}

async findAll() {
  return this.userRepository.findAll();
}
```

`@InjectRepository(User)` của Orbit là decorator cho **tham số constructor**: nó ghi token DI `REPOSITORY_User` mà `DatabaseModule.forFeature([User], tableMap)` cung cấp, nên dạng constructor của NestJS vẫn chạy sau khi viết lại import. Các cách tương đương: `@Inject('REPOSITORY_User')` hoặc inject `DATA_SOURCE` rồi gọi `dataSource.getRepository(User)`. `@InjectRepository` gắn trên property chỉ ghi `REPOSITORY_METADATA` để reflection; dùng `@Inject(getRepositoryToken(Entity))` nếu cần nối property thủ công.

### Xác thực (Passport → @galaxy-stack/orbit-auth)

```typescript
// Trước (Passport)
@UseGuards(AuthGuard('jwt'))

// Sau — JwtAuthGuard đọc JWT cấu hình trong AuthModule.forRoot
import { UseGuards } from '@galaxy-stack/orbit-core';
import { JwtAuthGuard } from '@galaxy-stack/orbit-auth';

@UseGuards(JwtAuthGuard)
```

`AuthGuard` và `JwtAuthGuard` đều được `AuthModule.forRoot({ jwt: { secret }, guard: { extractToken?, validateUser? } })` cung cấp và export. `JwtAuthGuard` khởi tạo độc lập được (`new JwtAuthGuard({ secret })`). Công cụ di chuyển đổi `AuthGuard('jwt')` thành `JwtAuthGuard` do DI cung cấp (đổi tên import `AuthGuard` nếu không còn dùng) và cảnh báo cấu hình `AuthModule.forRoot`; `JwtAuthGuard` ném `UnauthorizedException`/`ForbiddenException` và pipeline core tự map thành 401/403, không cần filter. Strategy không phải JWT được cảnh báo cần guard tự viết.

Dịch vụ JWT:

```typescript
// Trước
import { JwtService } from '@nestjs/jwt';

// Sau
import { JwtService } from '@galaxy-stack/orbit-auth';
```

### Băm mật khẩu (bcrypt → Bun.password)

```typescript
// Trước
import * as bcrypt from 'bcrypt';
const hash = await bcrypt.hash(password, 10);
const isValid = await bcrypt.compare(password, hash);

// Sau (native Bun, hoặc dùng PasswordService của orbit-auth)
const hash = await Bun.password.hash(password);
const isValid = await Bun.password.verify(password, hash);
```

### Xác thực (class-validator → Zod)

```typescript
// Trước
import { IsEmail, MinLength } from 'class-validator';

class CreateUserDto {
  @IsEmail()
  email: string;

  @MinLength(8)
  password: string;
}

// Sau
import { z } from 'zod';

const CreateUserSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

type CreateUserDto = z.infer<typeof CreateUserSchema>;
```

### CQRS (saga NestJS → @galaxy-stack/orbit-cqrs)

CQRS của Orbit 0.2.0 có sẵn saga và luồng sự kiện RxJS, nên code CQRS của NestJS giữ nguyên dạng:

```typescript
// Trước (NestJS)
import { Injectable } from '@nestjs/common';
import { Saga, ofType, IEvent } from '@nestjs/cqrs';
import { Observable, map } from 'rxjs';

@Injectable()
export class OrderSaga {
  @Saga()
  orderCreated = (events$: Observable<IEvent>) =>
    events$.pipe(ofType(OrderCreated), map((e) => new RequestApproval(e.orderId)));
}

// Sau (Orbit) — cùng decorator và operator
import { Injectable } from '@galaxy-stack/orbit-core';
import { Saga, ofType, type IEvent } from '@galaxy-stack/orbit-cqrs';
import { Observable, map } from 'rxjs';
```

Thay đổi cần áp dụng:

- Đăng ký class saga làm provider trong module import `CqrsModule.forRoot()` (hoặc truyền trong `CqrsModule.forRoot({ sagas: [...] })`); nó phải là singleton (scope mặc định) — host scope request/transient ném `UnsupportedSagaScopeException`.
- `CommandBus.execute()` / `QueryBus.execute()` trả `Promise` — thêm `await`.
- `EventBus` vẫn await được (`await eventBus.publish(event)`) và cũng là RxJS `Observable<IEvent>`; `publish()` await handler `@EventsHandler` trước khi resolve, còn command do saga phát ra chạy bất đồng bộ.
- Listener của `UnhandledExceptionBus` nhận chính `Error` (không bọc `{ cause, exception }`); không có listener thì lỗi saga/command được log và `publish()` vẫn reject với lỗi của handler.
- `rxjs ^7.8.2` được cài làm phụ thuộc trực tiếp của `@galaxy-stack/orbit-cqrs`.

### Bootstrap

```typescript
// Trước
import { NestFactory } from '@nestjs/core';
import { NestExpressApplication } from '@nestjs/platform-express';

const app = await NestFactory.create<NestExpressApplication>(AppModule);

// Sau
import { BunFactory } from '@galaxy-stack/orbit-core';

const app = await BunFactory.create(AppModule);
```

## Các bước sau khi di chuyển

1. Cài đặt các phụ thuộc:
   ```bash
   bun install
   ```

2. Cập nhật cấu hình TypeScript nếu cần:
   ```json
   {
     "compilerOptions": {
       "target": "ESNext",
       "module": "ESNext",
       "moduleResolution": "bundler",
       "experimentalDecorators": true,
       "emitDecoratorMetadata": true
     }
   }
   ```

3. Khởi động máy chủ phát triển:
   ```bash
   bun run dev
   ```

4. Chạy kiểm thử:
   ```bash
   bun test
   ```

## Ghi chú về tính tương thích

### Tương thích tốt
- Hệ thống module (`@Module`)
- Controllers và định tuyến
- Tiêm phụ thuộc
- Guards, Pipes, Interceptors
- Bộ lọc ngoại lệ
- CQRS (`@CommandHandler`, `@QueryHandler`, `@EventsHandler`, `@Saga()` + `ofType()`, bus, `EventPublisher`/`AggregateRoot`)
- GraphQL resolvers
- Không có tích hợp sẵn cho microservice/WebSocket/schedule/health-check vào HTTP app của `OrbitFactory` — dùng `MicroserviceFactory.create()` từ `@galaxy-stack/orbit-microservices`, và `WebSocketsModule`, `ScheduleModule`, `TerminusModule` riêng

### Yêu cầu cập nhật thủ công
- TypeORM/Mongoose → Drizzle
- Chiến lược Passport → Orbit guards
- bcrypt → Bun.password
- class-validator → Zod
- Các tính năng đặc thù nền tảng

### Không được hỗ trợ
- Nest CLI schematics (dùng `orbit generate` của Orbit CLI chỉ chạy Bun)
- Nest DevTools (dùng `@galaxy-stack/orbit-devtools`)
- Đóng gói module là tùy chọn (`strictModuleBoundaries: true` kiểm tra imports/exports lúc bootstrap; mặc định vẫn một container dùng chung). API versioning được hỗ trợ (`app.enableVersioning()` + `@Controller({ version })`/`@Version()`, ngữ nghĩa NestJS); chỉ thiếu `setGlobalPrefix()` và lọc route theo Host — xem [Phiên bản API](/vi/guide/versioning#khac-biet-so-voi-nestjs)