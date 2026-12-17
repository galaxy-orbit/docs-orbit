# Ghi nhật ký

Ghi nhật ký có cấu trúc với `@galaxy-stack/orbit-logger`.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-logger
```

## Thiết lập

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { LoggerModule, JsonFormatter, ConsoleTransport } from '@galaxy-stack/orbit-logger';

@Module({
  imports: [
    LoggerModule.forRoot({
      level: 'info',
      context: 'App',
      formatter: new JsonFormatter(),
      transports: [new ConsoleTransport()],
    }),
  ],
})
export class AppModule {}
```

`LoggerModule.forRoot(options?)` / `forRootAsync({ useFactory, inject?, global? })` cung cấp và export `LoggerService`. `LoggerModule.forFeature(context)` cung cấp `LOGGER_<context>` là một `LoggerService` con đã đặt context. `LoggerModule` toàn cục theo mặc định (`global: true`).

`LoggerOptions`: `{ level?, context?, formatter?, transports?, correlationIdHeader?, timestampFormat?, prettyPrint?, colorize?, buffer? }`. `formatter: new JsonFormatter()` cho JSON; `new PrettyFormatter()` cho bản in người đọc được (mặc định); `transports` là mảng instance transport (`ConsoleTransport`, `FileTransport`).

## Sử dụng LoggerService

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { LoggerService } from '@galaxy-stack/orbit-logger';

@Injectable()
export class UserService {
  private readonly logger: LoggerService;

  constructor(logger: LoggerService) {
    this.logger = logger.child('UserService');
  }

  createUser(data: CreateUserDto) {
    this.logger.info('Đang tạo người dùng', { email: data.email });

    try {
      const user = this.userRepository.create(data);
      this.logger.info('Người dùng đã được tạo', { userId: user.id });
      return user;
    } catch (error) {
      this.logger.error('Không thể tạo người dùng', error as Error);
      throw error;
    }
  }
}
```

Phương thức `LoggerService`: `trace`, `debug`, `info`, `warn`, `error(message, error?, data?)`, `fatal(message, error?, data?)`, `log(level, message, data?, error?)`, `child(context, correlationId?)`, `setContext(context)`, `setCorrelationId(id)`, `startTimer()`, `time(label, fn)`.

Không có lớp `Logger` trong `orbit-logger` — hãy inject `LoggerService` (hoặc dùng `this.logger.child(...)`). Có thể dùng decorator `@Log({ level, message, logArgs, logResult, logDuration })` (cần `this.logger` trên instance) và `@InjectLogger(context)`.

## Cấp độ nhật ký

`LogLevel` là chuỗi: `'trace' | 'debug' | 'info' | 'warn' | 'error' | 'fatal'` (ánh xạ số 0–5 trong `LOG_LEVELS`).

```typescript
this.logger.trace('Thông báo chi tiết');
this.logger.debug('Thông báo gỡ lỗi');
this.logger.info('Thông báo thông tin');
this.logger.warn('Cảnh báo');
this.logger.error('Lỗi', error);
this.logger.fatal('Lỗi nghiêm trọng', error);
```

## Ghi nhật ký có cấu trúc

```typescript
this.logger.info('Đơn hàng đã xử lý', {
  orderId: order.id,
  userId: order.userId,
  total: order.total,
  processingTime: Date.now() - startTime,
});
```

Đầu ra với `JsonFormatter`:

```json
{
  "level": "info",
  "message": "Đơn hàng đã xử lý",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "context": "OrderService",
  "data": {
    "orderId": "ord_123",
    "userId": "usr_456",
    "total": 99.99,
    "processingTime": 45
  }
}
```

## Tùy chọn cấu hình

```typescript
LoggerModule.forRoot({
  level: 'info',                    // Cấp độ nhật ký tối thiểu
  context: 'App',                   // Ngữ cảnh mặc định
  timestampFormat: 'iso',           // 'iso' | 'unix' | 'locale'
  formatter: new JsonFormatter(),   // hoặc new PrettyFormatter()
  transports: [new ConsoleTransport()],
  correlationIdHeader: 'x-request-id',
  buffer: true,                     // mặc định true (ring buffer cho devtools); false để tắt
})
```

## Truyền tải tệp

```typescript
import { FileTransport } from '@galaxy-stack/orbit-logger';

LoggerModule.forRoot({
  transports: [
    new ConsoleTransport(),
    new FileTransport({
      filename: 'app.log',
      maxSize: 10 * 1024 * 1024, // 10 MB
      maxFiles: 5,               // Giữ 5 tệp xoay vòng
    }),
  ],
})
```

`FileTransport` gom log theo buffer và flush mỗi giây hoặc sau 100 dòng; dùng `transport.close()` để flush và dừng timer khi tắt.

## Middleware ghi nhật ký yêu cầu

`RequestLoggerMiddleware` là middleware fetch-style (`use(req, next)`) có thể đăng ký trên app:

```typescript
import { LoggerModule, RequestLoggerMiddleware } from '@galaxy-stack/orbit-logger';
import { LoggerService } from '@galaxy-stack/orbit-logger';

const app = await BunFactory.create(AppModule);
const logger = await app.getContainer().resolve(LoggerService);
app.use(new RequestLoggerMiddleware(logger, {
  level: 'info',
  excludePaths: ['/health', '/metrics'],
  redactHeaders: ['authorization', 'cookie'],
}));
```

Nếu bạn tự viết middleware log, dùng `MiddlewareFunction` của core:

```typescript
import type { MiddlewareFunction } from '@galaxy-stack/orbit-core';
import type { LoggerService } from '@galaxy-stack/orbit-logger';

export function loggingMiddleware(logger: LoggerService): MiddlewareFunction {
  return async (request, next) => {
    const start = Date.now();
    const response = await next();
    logger.info(`${request.method} ${request.url}`, {
      status: response.status,
      duration: Date.now() - start,
    });
    return response;
  };
}
```

## Ghi nhật ký lỗi

`ExceptionFilter` của core nhận `ExecutionContext` của pipeline (có `switchToHttp()`). Kiểu `ArgumentsHost` cũng được `@galaxy-stack/orbit-common` export nếu bạn muốn dùng kiểu đó:

```typescript
import { Catch, type ExceptionFilter, type ExecutionContext } from '@galaxy-stack/orbit-core';
import { LoggerService } from '@galaxy-stack/orbit-logger';

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  constructor(private readonly logger: LoggerService) {}

  catch(exception: unknown, host: ExecutionContext) {
    const request = host.switchToHttp().getRequest<Request>();
    this.logger.error(
      `Ngoại lệ trên ${request.method} ${request.url}`,
      exception instanceof Error ? exception : new Error(String(exception)),
    );
  }
}
```

## Ghi nhật ký dựa trên môi trường

```typescript
const isProduction = process.env.NODE_ENV === 'production';

LoggerModule.forRoot({
  level: isProduction ? 'warn' : 'debug',
  prettyPrint: !isProduction,
});
```

## Tiêm LoggerService

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { LoggerService } from '@galaxy-stack/orbit-logger';

@Injectable()
export class AppService {
  constructor(private readonly logger: LoggerService) {}

  doSomething() {
    this.logger.info('Đang thực hiện một việc gì đó', { context: 'AppService' });
  }
}
```

## Xem thêm

- [Truy vết](/vi/guide/tracing) - Truy vết phân tán
- [Số liệu](/vi/guide/metrics) - Số liệu Prometheus
- [@galaxy-stack/orbit-logger](/vi/packages/logger) - Tài liệu tham khảo API

## Log Buffer + Live Tail (devtools)

Từ logger 0.3.0, mọi `LoggerService` đẩy entry vào một ring buffer chung trong bộ nhớ (mặc định 5000 dòng). Devtools đọc từ buffer này:

- `GET /__devtools/api/logs?level=&q=&requestId=&sinceMs=&limit=` — lịch sử có filter
- `GET /__devtools/api/logs/stream` — SSE live tail

Tắt bằng `LoggerModule.forRoot({ buffer: false })` hoặc truyền buffer instance riêng. `child()` kế thừa buffer của cha. Dashboard tiêu thụ các endpoint này nằm ở [hướng dẫn Dashboard](/vi/guide/dashboard) và `apps/dashboard` trong repo packages (`bun run dev:dashboard`).
