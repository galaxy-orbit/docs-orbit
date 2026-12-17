# @galaxy-stack/orbit-logger

Structured logging module for Orbit framework.

## Installation

```bash
bun add @galaxy-stack/orbit-logger
```

## Setup

```typescript
import { Module } from '@galaxy-stack/orbit-core';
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

`LoggerModule.forRoot(options?)` is global by default (`global: true`, override with `global: false`) and provides/exports `LoggerService` + `LOGGER_OPTIONS`. `LoggerModule.forRootAsync({ useFactory, inject?, global? })` builds options from DI. `LoggerModule.forFeature(context)` provides `LOGGER_<context>` — a child `LoggerService` with that context — and exports it; use it with `@Inject('LOGGER_UsersService')` or simply `logger.child('UsersService')`. `@InjectLogger(context)` is a metadata helper; injecting `LoggerService` is the reliable path.

## Using LoggerService

```typescript
import { Injectable } from '@galaxy-stack/orbit-common';
import { LoggerService } from '@galaxy-stack/orbit-logger';

@Injectable()
export class UsersService {
  constructor(private readonly logger: LoggerService) {}

  async createUser(data: CreateUserDto) {
    this.logger.info('Creating user', { email: data.email });

    try {
      const user = await this.usersRepo.create(data);
      this.logger.info('User created', { userId: user.id });
      return user;
    } catch (error) {
      this.logger.error('Failed to create user', error as Error, { email: data.email });
      throw error;
    }
  }
}
```

`LoggerService` can also be constructed directly: `new LoggerService({ context: 'UsersService', level: 'debug' })`. Methods: `trace`, `debug`, `info`, `warn`, `error(message, error?, data?)`, `fatal(message, error?, data?)`, `log(level, message, data?, error?)`, `child(context, correlationId?)`, `setContext(context)` (chainable), `setCorrelationId(id)` (chainable), `startTimer()`, `time(label, fn)`. There is no `Logger` class in this package — use `LoggerService`; the separate `@galaxy-stack/orbit-observability` package has a lightweight `Logger` with correlation helpers.

## Log Levels

```typescript
this.logger.trace('Detailed trace info');
this.logger.debug('Debug information');
this.logger.info('General information');
this.logger.warn('Warning message');
this.logger.error('Error occurred', error);          // Error instance or data object
this.logger.fatal('Critical failure', error);

// Generic level overload:
this.logger.log('info', 'Order processed', { orderId: order.id });
```

`LogLevel` is `'trace' | 'debug' | 'info' | 'warn' | 'error' | 'fatal'`.

## Structured Logging

```typescript
this.logger.info('Order processed', {
  orderId: order.id,
  userId: order.userId,
  total: order.total,
  processingTime: Date.now() - startTime,
});
```

## Context, Child Loggers & Correlation IDs

```typescript
const requestLogger = this.logger.child('Request', correlationId);
requestLogger.setContext('OrdersService');
this.logger.setCorrelationId(request.headers.get('x-correlation-id') ?? '');
```

## Configuration Options

```typescript
LoggerModule.forRoot({
  level: 'info',                     // Minimum log level
  context: 'App',                    // Default context name
  formatter: new JsonFormatter(),    // JsonFormatter | PrettyFormatter | custom { format(entry) }
  transports: [new ConsoleTransport()], // LogTransport instances ({ log(entry, formatted) })
  correlationIdHeader: 'x-correlation-id',
  timestampFormat: 'iso',            // 'iso' | 'unix' | 'locale'
  prettyPrint: true,                 // Use PrettyFormatter when no formatter given (default: true)
  colorize: true,                    // Colorize pretty output
  buffer: true,                      // Push entries into the devtools LogBuffer (false disables)
})
```

## Custom Transports

```typescript
import { ConsoleTransport, FileTransport } from '@galaxy-stack/orbit-logger';

LoggerModule.forRoot({
  transports: [
    new ConsoleTransport(),
    new FileTransport({
      filename: 'app.log',
      maxSize: 10 * 1024 * 1024, // bytes (default 10 MB)
      maxFiles: 5,
    }),
  ],
});
```

## Method Decorator & Middleware

```typescript
import { Log } from '@galaxy-stack/orbit-logger';

@Log({ level: 'info', logArgs: true, logDuration: true })
async processOrder(orderId: string) { /* ... */ }
```

`@Log({ level, message, logArgs, logResult, logDuration })` wraps a method and requires `this.logger` on the instance. `RequestLoggerMiddleware` is fetch-style middleware `use(req, next)` constructed with `(logger, options?)`; `createRequestLoggerMiddleware(logger, options?)` returns a `(req, next)` function for `app.use()`. `RequestLoggerOptions`: `{ level?, skip?(req), correlationIdHeader?, logRequestBody?, logResponseBody?, excludePaths?, redactHeaders?, redactBodyFields?, maxBodyLength? }`. `LogBuffer`, `getGlobalLogBuffer()`, `setGlobalLogBuffer()` back the devtools log viewer (`buffer: true` by default; `buffer: false` disables; pass a `LogBuffer` instance for a custom one).

## JSON Output Format

```json
{
  "level": "info",
  "message": "User created",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "context": "UsersService",
  "data": { "userId": 123 }
}
```

## Exports

```typescript
export {
  LoggerModule,
  LoggerService,
  ConsoleTransport,
  FileTransport,
  JsonFormatter,
  PrettyFormatter,
  Log,
  getLogMetadata,
  InjectLogger,
  getInjectLoggerMetadata,
  RequestLoggerMiddleware,
  createRequestLoggerMiddleware,
  LogBuffer,
  getGlobalLogBuffer,
  setGlobalLogBuffer,
  LOGGER_OPTIONS,
  LOG_LEVELS,
  type LogLevel,
  type LogEntry,
  type LogFormatter,
  type LogTransport,
  type LoggerOptions,
  type LoggerModuleOptions,
  type LoggerModuleAsyncOptions,
  type LogOptions,
  type RequestLoggerOptions,
  type FileTransportOptions,
  type LogBufferQuery,
  type LogListener,
};
```
