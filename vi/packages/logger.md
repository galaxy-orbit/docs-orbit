# @galaxy-stack/orbit-logger

Module ghi log có cấu trúc cho framework Orbit.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-logger
```

## Thiết lập

```typescript
import { Module } from '@galaxy-stack/orbit-common';
import {
  LoggerModule,
  ConsoleTransport,
  FileTransport,
  JsonFormatter,
} from '@galaxy-stack/orbit-logger';

@Module({
  imports: [
    LoggerModule.forRoot({
      level: 'info',
      formatter: new JsonFormatter(),
      transports: [
        new ConsoleTransport(),
        new FileTransport({ filename: 'app.log', maxSize: 10 * 1024 * 1024, maxFiles: 5 }),
      ],
      timestampFormat: 'iso',
      correlationIdHeader: 'x-correlation-id',
    }),
  ],
})
export class AppModule {}
```

`LoggerModule.forRoot(options?)` toàn cục theo mặc định (`global: true`, tắt bằng `global: false`) và cung cấp/export `LoggerService` + `LOGGER_OPTIONS`. `LoggerModule.forRootAsync({ useFactory, inject?, global? })` dựng options từ DI. `LoggerModule.forFeature(context)` cung cấp và export `LOGGER_<context>` — một `LoggerService` con mang context đó; dùng với `@Inject('LOGGER_UsersService')` hoặc đơn giản là `logger.child('UsersService')`. `@InjectLogger(context)` là helper metadata; inject `LoggerService` là đường đi đáng tin cậy.

## Sử dụng LoggerService

```typescript
import { Injectable } from '@galaxy-stack/orbit-common';
import { LoggerService } from '@galaxy-stack/orbit-logger';

@Injectable()
export class UsersService {
  constructor(private readonly logger: LoggerService) {}

  async createUser(data: CreateUserDto) {
    this.logger.info('Đang tạo người dùng', { email: data.email });

    try {
      const user = await this.usersRepo.create(data);
      this.logger.info('Người dùng đã tạo', { userId: user.id });
      return user;
    } catch (error) {
      this.logger.error('Không thể tạo người dùng', error as Error, { email: data.email });
      throw error;
    }
  }
}
```

`LoggerService` cũng có thể được khởi tạo trực tiếp: `new LoggerService({ context: 'UsersService', level: 'debug' })`. Phương thức: `trace`, `debug`, `info`, `warn`, `error(message, error?, data?)`, `fatal(message, error?, data?)`, `log(level, message, data?, error?)`, `child(context, correlationId?)`, `setContext(context)` (chainable), `setCorrelationId(id)` (chainable), `startTimer()`, `time(label, fn)`. Không có lớp `Logger` trong package này — dùng `LoggerService`; package riêng `@galaxy-stack/orbit-observability` có `Logger` nhẹ kèm helper tương quan.

## Mức độ Log

```typescript
this.logger.trace('Thông tin trace chi tiết');
this.logger.debug('Thông tin debug');
this.logger.info('Thông tin chung');
this.logger.warn('Thông báo cảnh báo');
this.logger.error('Lỗi xảy ra', error);          // Error hoặc object dữ liệu
this.logger.fatal('Lỗi nghiêm trọng', error);

// Overload mức chung:
this.logger.log('info', 'Đơn hàng đã xử lý', { orderId: order.id });
```

`LogLevel` gồm `'trace' | 'debug' | 'info' | 'warn' | 'error' | 'fatal'`.

## Ghi log có cấu trúc

```typescript
this.logger.info('Đơn hàng đã xử lý', {
  orderId: order.id,
  userId: order.userId,
  total: order.total,
  processingTime: Date.now() - startTime,
});
```

## Ngữ cảnh, logger con & ID tương quan

```typescript
const requestLogger = this.logger.child('Request', correlationId);
requestLogger.setContext('OrdersService');
this.logger.setCorrelationId(request.headers.get('x-correlation-id') ?? '');
```

## Tùy chọn cấu hình

```typescript
LoggerModule.forRoot({
  level: 'info',                     // Mức log tối thiểu
  context: 'App',                    // Tên ngữ cảnh mặc định
  formatter: new JsonFormatter(),    // JsonFormatter | PrettyFormatter | { format(entry) } tùy chỉnh
  transports: [new ConsoleTransport()], // Instance LogTransport ({ log(entry, formatted) })
  correlationIdHeader: 'x-correlation-id',
  timestampFormat: 'iso',            // 'iso' | 'unix' | 'locale'
  prettyPrint: true,                 // Dùng PrettyFormatter khi không truyền formatter (mặc định: true)
  colorize: true,                    // Tô màu đầu ra pretty
  buffer: true,                      // Đẩy entry vào LogBuffer của devtools (false để tắt)
})
```

## Transport tùy chỉnh

```typescript
import { ConsoleTransport, FileTransport } from '@galaxy-stack/orbit-logger';

LoggerModule.forRoot({
  transports: [
    new ConsoleTransport(),
    new FileTransport({
      filename: 'app.log',
      maxSize: 10 * 1024 * 1024, // byte (mặc định 10 MB)
      maxFiles: 5,
    }),
  ],
});
```

## Decorator phương thức & Middleware

```typescript
import { Log } from '@galaxy-stack/orbit-logger';

@Log({ level: 'info', logArgs: true, logDuration: true })
async processOrder(orderId: string) { /* ... */ }
```

`@Log({ level, message, logArgs, logResult, logDuration })` bọc một phương thức và yêu cầu `this.logger` trên instance. `RequestLoggerMiddleware` là middleware kiểu fetch `use(req, next)` khởi tạo với `(logger, options?)`; `createRequestLoggerMiddleware(logger, options?)` trả về hàm `(req, next)` cho `app.use()`. `RequestLoggerOptions`: `{ level?, skip?(req), correlationIdHeader?, logRequestBody?, logResponseBody?, excludePaths?, redactHeaders?, redactBodyFields?, maxBodyLength? }`. `LogBuffer`, `getGlobalLogBuffer()`, `setGlobalLogBuffer()` phục vụ trình xem log của devtools (`buffer: true` mặc định; `buffer: false` tắt; truyền instance `LogBuffer` để tùy biến).

## Định dạng đầu ra JSON

```json
{
  "level": "info",
  "message": "Người dùng đã tạo",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "context": "UsersService",
  "data": { "userId": 123 }
}
```

## Xuất khẩu

```typescript
export {
  LoggerModule,
  LoggerService,
  ConsoleTransport,
  FileTransport,
  JsonFormatter,
  PrettyFormatter,
  Log,
  InjectLogger,
  RequestLoggerMiddleware,
  createRequestLoggerMiddleware,
  LogBuffer,
  getGlobalLogBuffer,
  setGlobalLogBuffer,
  LOGGER_OPTIONS,
  LOG_LEVELS,
};
```
