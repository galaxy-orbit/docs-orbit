# Decorator Có thể tiêm

Decorator cho tiêm phụ thuộc. Import từ `@galaxy-stack/orbit-core` hoặc `@galaxy-stack/orbit-common` — cả hai dùng chung metadata.

## @Injectable

Đánh dấu class là provider có thể tiêm. `@Injectable()` không bắt buộc với provider nằm trong mảng `providers` của module (container resolve class theo yêu cầu), nhưng cần thiết cho class được inject mà không đăng ký, và nó mang tùy chọn scope.

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
export class UsersService {
  findAll() {
    return [];
  }
}
```

### Tùy chọn Phạm vi

```typescript
import { Injectable, Scope } from '@galaxy-stack/orbit-core';

@Injectable({ scope: Scope.DEFAULT })   // singleton (mặc định) — một instance mỗi ứng dụng
export class SingletonService {}

@Injectable({ scope: Scope.REQUEST })   // một instance mỗi phạm vi yêu cầu
export class RequestScopedService {}

@Injectable({ scope: Scope.TRANSIENT }) // instance mới mỗi lần resolve
export class TransientService {}
```

Provider `DEFAULT` phụ thuộc (trực tiếp hoặc gián tiếp) vào provider phạm vi `REQUEST` sẽ tự động được resolve theo phạm vi yêu cầu. Xem [Tiêm phụ thuộc](/vi/guide/dependency-injection) cho phạm vi yêu cầu và token `REQUEST`.

## @Inject

Tiêm provider theo token (class, chuỗi hoặc symbol). Không có `@Inject`, container dùng kiểu tham số constructor do `emitDecoratorMetadata` phát ra.

```typescript
import { Injectable, Inject } from '@galaxy-stack/orbit-core';

@Injectable()
export class UsersService {
  constructor(
    @Inject('DATABASE_CONNECTION') private db: DatabaseConnection,
    @Inject(ConfigService) private config: ConfigService,
  ) {}
}
```

## @Optional

Đánh dấu phụ thuộc là tùy chọn. Nếu thiếu token (hoặc factory lỗi), container inject `undefined` thay vì ném lỗi.

```typescript
import { Optional, Inject, Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
export class NotificationService {
  constructor(
    @Optional() @Inject('EMAIL_SERVICE') private emailService?: EmailService,
  ) {}

  notify(message: string) {
    if (this.emailService) {
      this.emailService.send(message);
    }
  }
}
```

## Token tiêm tùy chỉnh

`InjectionToken<T>` là **kiểu** TypeScript (`string | symbol | Type<T> | Abstract<T>`), không phải class — không có `new InjectionToken()`. Hãy dùng chuỗi hoặc `Symbol()`:

```typescript
import { Module, Injectable, Inject, type InjectionToken } from '@galaxy-stack/orbit-core';

export const CONFIG: InjectionToken<AppConfig> = Symbol('CONFIG');
export const LOGGER: InjectionToken<Logger> = Symbol('LOGGER');

@Module({
  providers: [
    { provide: CONFIG, useValue: { apiUrl: 'https://api.example.com' } },
    { provide: LOGGER, useFactory: () => new ConsoleLogger() },
  ],
})
export class AppModule {}

@Injectable()
export class ApiService {
  constructor(
    @Inject(CONFIG) private config: AppConfig,
    @Inject(LOGGER) private logger: Logger,
  ) {}
}
```

## Tham chiếu chuyển tiếp

`forwardRef()` được module scanner xử lý cho **imports của module**. Container DI **không** resolve `forwardRef(() => Service)` trong constructor injector — inject forward reference như phụ thuộc provider sẽ lỗi hoặc nhận chính wrapper. Phụ thuộc vòng tròn giữa provider được báo `Circular dependency detected: A -> B -> A`. Hãy phá vòng bằng factory provider, phụ thuộc `@Optional()`, hoặc service trung gian:

```typescript
import { forwardRef } from '@galaxy-stack/orbit-core';

@Module({
  imports: [forwardRef(() => PostModule)],
})
export class UserModule {}
```
