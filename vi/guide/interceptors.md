# Interceptor

Interceptor bọc quanh bộ xử lý route: chúng có thể xem yêu cầu trước khi thực thi và chuyển đổi kết quả (hoặc bắt lỗi) sau đó. Interceptor của Orbit dùng **Promise** — `next.handle()` trả `Promise`, không phải `Observable` của RxJS. `NestInterceptor` là alias của `OrbitInterceptor` (và `GalaxyInterceptor` là alias tương thích ngược của cùng dạng).

## Interceptor cơ bản

```typescript
import { Injectable, type NestInterceptor, type ExecutionContext, type CallHandler } from '@galaxy-stack/orbit-core';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    const now = Date.now();
    const request = context.switchToHttp().getRequest<Request>();

    console.log(`[${request.method}] ${request.url} - Bắt đầu`);

    const result = await next.handle();

    console.log(`[${request.method}] ${request.url} - ${Date.now() - now}ms`);

    return result;
  }
}
```

## Sử dụng Interceptor

### Cấp độ Controller

```typescript
import { Controller, UseInterceptors } from '@galaxy-stack/orbit-core';

@Controller('users')
@UseInterceptors(LoggingInterceptor)
export class UserController {}
```

### Cấp độ Phương thức

```typescript
@Controller('users')
export class UserController {
  @Get()
  @UseInterceptors(LoggingInterceptor)
  findAll() {
    return [];
  }
}
```

### Interceptor toàn cục

```typescript
// 1. Provider APP_INTERCEPTOR (thu thập từ mọi module, resolve qua DI mỗi yêu cầu)
import { Module, APP_INTERCEPTOR } from '@galaxy-stack/orbit-core';

@Module({
  providers: [{ provide: APP_INTERCEPTOR, useClass: LoggingInterceptor }],
})
export class AppModule {}

// 2. Gọi trực tiếp
const app = await BunFactory.create(AppModule);
app.useGlobalInterceptors(new LoggingInterceptor());
await app.listen(3000);
```

Interceptor toàn cục là lớp ngoài cùng: provider `APP_INTERCEPTOR` trước (theo thứ tự thu thập), rồi instance `useGlobalInterceptors()`.

## Chuyển đổi phản hồi

```typescript
@Injectable()
export class TransformInterceptor implements NestInterceptor {
  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    const data = await next.handle();

    return {
      success: true,
      data,
      timestamp: new Date().toISOString(),
    };
  }
}
```

Bất cứ gì interceptor trả về sẽ trở thành kết quả handler và được pipeline serialize (`Response` truyền nguyên trạng; `null`/`undefined` cho ra `204`).

## Interceptor bộ nhớ đệm

Với cache thật, dùng `CacheInterceptor` của `@galaxy-stack/orbit-cache` (cần `CacheService` từ `CacheModule.register(...)`):

```typescript
import { Controller, Get, UseInterceptors } from '@galaxy-stack/orbit-core';
import { CacheInterceptor, CacheKey, CacheTTL } from '@galaxy-stack/orbit-cache';

@Controller('users')
@UseInterceptors(CacheInterceptor)
export class UserController {
  @Get()
  @CacheKey('users')
  @CacheTTL(60)
  findAll() {
    return this.usersService.findAll();
  }
}
```

Ví dụ bộ nhớ đệm tối giản trong bộ nhớ:

```typescript
@Injectable()
export class SimpleCacheInterceptor implements NestInterceptor {
  private cache = new Map<string, { data: any; expiry: number }>();

  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    const request = context.switchToHttp().getRequest<Request>();
    const key = request.url;

    const cached = this.cache.get(key);
    if (cached && cached.expiry > Date.now()) {
      return cached.data;
    }

    const data = await next.handle();
    this.cache.set(key, { data, expiry: Date.now() + 60000 });
    return data;
  }
}
```

## Interceptor thời gian chờ

```typescript
@Injectable()
export class TimeoutInterceptor implements NestInterceptor {
  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    const timeout = new Promise((_, reject) => {
      setTimeout(() => reject(new Error('Yêu cầu hết thời gian chờ')), 5000);
    });

    return Promise.race([next.handle(), timeout]);
  }
}
```

## Interceptor ánh xạ lỗi

```typescript
@Injectable()
export class ErrorMappingInterceptor implements NestInterceptor {
  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    try {
      return await next.handle();
    } catch (error: any) {
      if (error.code === 'P2025') {
        throw new NotFoundException('Tài nguyên không tìm thấy');
      }
      throw error;
    }
  }
}
```

Lỗi ném từ handler (hoặc từ interceptor) được pipeline bắt và chuyển cho bộ lọc ngoại lệ khớp kiểu; nếu không bộ lọc nào xử lý, chúng rơi về ánh xạ `HttpException` mặc định / `500`.

## Interceptor tuần tự hóa

```typescript
@Injectable()
export class ExcludeNullInterceptor implements NestInterceptor {
  async intercept(context: ExecutionContext, next: CallHandler): Promise<any> {
    const data = await next.handle();
    return this.removeNulls(data);
  }

  private removeNulls(obj: any): any {
    if (Array.isArray(obj)) {
      return obj.map((item) => this.removeNulls(item));
    }
    if (obj && typeof obj === 'object') {
      return Object.fromEntries(
        Object.entries(obj)
          .filter(([, v]) => v !== null)
          .map(([k, v]) => [k, this.removeNulls(v)]),
      );
    }
    return obj;
  }
}
```

## Thứ tự thực thi

1. Interceptor toàn cục — trước (provider `APP_INTERCEPTOR`, rồi `useGlobalInterceptors()`)
2. Interceptor controller — trước
3. Interceptor phương thức — trước
4. **Bộ xử lý route**
5. Interceptor phương thức — sau `await next.handle()`
6. Interceptor controller — sau
7. Interceptor toàn cục — sau

Pipeline dựng chuỗi theo `[...global, ...class, ...method]`; interceptor đầu tiên là lớp bọc ngoài cùng.
