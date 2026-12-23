# Provider

Provider là khái niệm cơ bản trong hệ thống tiêm phụ thuộc của Orbit. Service, repository, factory và helper đều có thể là provider.

## Service cơ bản

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
export class UserService {
  private users: User[] = [];

  findAll(): User[] {
    return this.users;
  }

  findOne(id: string): User | undefined {
    return this.users.find(u => u.id === id);
  }

  create(data: CreateUserDto): User {
    const user = { id: crypto.randomUUID(), ...data };
    this.users.push(user);
    return user;
  }
}
```

## Kiểu Provider

### Class Provider

```typescript
@Module({
  providers: [UserService], // Viết tắt
})
export class UserModule {}

// Tương đương với:
@Module({
  providers: [
    {
      provide: UserService,
      useClass: UserService,
    },
  ],
})
export class UserModule {}
```

### Value Provider

```typescript
@Module({
  providers: [
    {
      provide: 'CONFIG',
      useValue: {
        apiUrl: 'https://api.example.com',
        timeout: 5000,
      },
    },
  ],
})
export class AppModule {}
```

### Factory Provider

```typescript
@Module({
  providers: [
    {
      provide: 'DATABASE_CONNECTION',
      useFactory: async (config: ConfigService) => {
        return await createConnection(config.get('DATABASE_URL'));
      },
      inject: [ConfigService],
    },
  ],
})
export class DatabaseModule {}
```

### Provider hiện có (Alias)

```typescript
@Module({
  providers: [
    UserService,
    {
      provide: 'AliasedUserService',
      useExisting: UserService,
    },
  ],
})
export class UserModule {}
```

## Phạm vi tiêm

### Singleton (Mặc định)

Một instance được chia sẻ trên toàn ứng dụng:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
export class ConfigService {}
```

### Phạm vi Yêu cầu

Provider mới cho mỗi request scope (container chạy mỗi yêu cầu trong `container.runWithRequestScope(fn)` khi app có provider scope request/transient hoặc route có enhancer, với request truy cập qua token `REQUEST`):

```typescript
import { Injectable, Inject, Scope, REQUEST } from '@galaxy-stack/orbit-core';

@Injectable({ scope: Scope.REQUEST })
export class RequestContextService {
  constructor(@Inject(REQUEST) private request: Request) {}
}
```

Ngoài request scope, provider `Scope.REQUEST` được tạo mới mỗi lần resolve.

### Phạm vi Tạm thời

Instance mới mỗi lần được tiêm:

```typescript
@Injectable({ scope: Scope.TRANSIENT })
export class LoggerService {}
```

## Phụ thuộc tùy chọn

```typescript
import { Injectable, Optional } from '@galaxy-stack/orbit-core';

@Injectable()
export class UserService {
  constructor(
    @Optional() private logger?: LoggerService
  ) {}
}
```

## Token tiêm tùy chỉnh

`InjectionToken<T>` là **kiểu** TypeScript (`string | symbol | Type<T> | Abstract<T>`) — không có `new InjectionToken()`. Hãy dùng chuỗi hoặc `Symbol()`:

```typescript
// tokens.ts
export const DATABASE_CONNECTION = Symbol('DATABASE_CONNECTION');

// module.ts
@Module({
  providers: [
    {
      provide: DATABASE_CONNECTION,
      useFactory: () => createConnection(),
    },
  ],
})
export class DatabaseModule {}

// service.ts
@Injectable()
export class UserRepository {
  constructor(
    @Inject(DATABASE_CONNECTION) private db: Connection
  ) {}
}
```

## Phụ thuộc vòng tròn

`forwardRef()` được module scanner xử lý cho **imports của module** và được container xử lý cho **phụ thuộc vòng tròn giữa provider** (tham số constructor hoặc thuộc tính class): `@Inject(forwardRef(() => OtherService))` phá vòng và cả hai provider nhận cùng instance singleton (`a.b === b && b.a === a`). Property injection dùng `@Inject(forwardRef(() => OtherService)) field!: OtherService` (với `@Optional()` để lại `undefined` khi thiếu). Vòng lặp không có cạnh `forwardRef()` nào vẫn ném `Circular dependency detected: A -> B -> A`, nên thiếu `forwardRef()` sẽ lỗi rõ ràng thay vì tạo provider dựng dở. `forwardRef` được export từ `@galaxy-stack/orbit-core` (chuẩn) và `@galaxy-stack/orbit-common`.
