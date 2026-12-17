# Logging

Structured logging with `@galaxy-stack/orbit-logger`.

## Installation

```bash
bun add @galaxy-stack/orbit-logger
```

## Setup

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

`LoggerModule.forRoot(options?)` / `forRootAsync({ useFactory, inject?, global? })` provide and export `LoggerService`. `LoggerModule.forFeature(context)` provides `LOGGER_<context>` — a child `LoggerService` with the context set. `LoggerModule` is global by default (`global: true`).

`LoggerOptions`: `{ level?, context?, formatter?, transports?, correlationIdHeader?, timestampFormat?, prettyPrint?, colorize?, buffer? }`. `formatter: new JsonFormatter()` for JSON; `new PrettyFormatter()` for human-readable output (the default); `transports` is an array of transport instances (`ConsoleTransport`, `FileTransport`).

## Using LoggerService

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
    this.logger.info('Creating user', { email: data.email });

    try {
      const user = this.userRepository.create(data);
      this.logger.info('User created', { userId: user.id });
      return user;
    } catch (error) {
      this.logger.error('Failed to create user', error as Error);
      throw error;
    }
  }
}
```

`LoggerService` methods: `trace`, `debug`, `info`, `warn`, `error(message, error?, data?)`, `fatal(message, error?, data?)`, `log(level, message, data?, error?)`, `child(context, correlationId?)`, `setContext(context)`, `setCorrelationId(id)`, `startTimer()`, `time(label, fn)`.

There is no `Logger` class in `orbit-logger` — inject `LoggerService` (or use `this.logger.child(...)`). You can use `@Log({ level, message, logArgs, logResult, logDuration })` (requires `this.logger` on the instance) and `@InjectLogger(context)`.

## Log Levels

`LogLevel` is a string: `'trace' | 'debug' | 'info' | 'warn' | 'error' | 'fatal'` (mapped to 0–5 in `LOG_LEVELS`).

```typescript
this.logger.trace('Detailed trace info');
this.logger.debug('Debug information');
this.logger.info('General information');
this.logger.warn('Warning message');
this.logger.error('Error occurred', error);
this.logger.fatal('Critical failure', error);
```

## Structured Logging

```typescript
this.logger.info('Order processed', {
  orderId: order.id,
  userId: order.userId,
  total: order.total,
  processingTime: Date.now() - startTime,
});
```

Output with `JsonFormatter`:

```json
{
  "level": "info",
  "message": "Order processed",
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

## Configuration Options

```typescript
LoggerModule.forRoot({
  level: 'info',                    // Minimum log level
  context: 'App',                   // Default context name
  timestampFormat: 'iso',           // 'iso' | 'unix' | 'locale'
  formatter: new JsonFormatter(),   // or new PrettyFormatter()
  transports: [new ConsoleTransport()],
  correlationIdHeader: 'x-request-id',
  buffer: true,                     // default true (ring buffer for devtools); false disables
})
```

## File Transport

```typescript
import { FileTransport } from '@galaxy-stack/orbit-logger';

LoggerModule.forRoot({
  transports: [
    new ConsoleTransport(),
    new FileTransport({
      filename: 'app.log',
      maxSize: 10 * 1024 * 1024, // 10 MB
      maxFiles: 5,               // Keep 5 rotating files
    }),
  ],
})
```

`FileTransport` buffers log lines and flushes every second or after 100 lines; use `transport.close()` to flush and stop the timer on shutdown.

## Request Logging Middleware

`RequestLoggerMiddleware` is fetch-style middleware (`use(req, next)`) that can be registered on the app:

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

If you write your own logging middleware, use core's `MiddlewareFunction`:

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

## Error Logging

Core's `ExceptionFilter` receives the pipeline `ExecutionContext` (which has `switchToHttp()`). The `ArgumentsHost` type is also exported by `@galaxy-stack/orbit-common` if you prefer that type:

```typescript
import { Catch, type ExceptionFilter, type ExecutionContext } from '@galaxy-stack/orbit-core';
import { LoggerService } from '@galaxy-stack/orbit-logger';

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  constructor(private readonly logger: LoggerService) {}

  catch(exception: unknown, host: ExecutionContext) {
    const request = host.switchToHttp().getRequest<Request>();
    this.logger.error(
      `Exception on ${request.method} ${request.url}`,
      exception instanceof Error ? exception : new Error(String(exception)),
    );
  }
}
```

## Environment-Based Logging

```typescript
const isProduction = process.env.NODE_ENV === 'production';

LoggerModule.forRoot({
  level: isProduction ? 'warn' : 'debug',
  prettyPrint: !isProduction,
});
```

## Injecting LoggerService

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { LoggerService } from '@galaxy-stack/orbit-logger';

@Injectable()
export class AppService {
  constructor(private readonly logger: LoggerService) {}

  doSomething() {
    this.logger.info('Doing something', { context: 'AppService' });
  }
}
```

## See Also

- [Tracing](/guide/tracing) - Distributed tracing
- [Metrics](/guide/metrics) - Prometheus metrics
- [@galaxy-stack/orbit-logger](/packages/logger) - API Reference

## Log Buffer + Live Tail (devtools)

Since logger 0.3.0, every `LoggerService` pushes entries into a shared in-memory ring buffer (default capacity 5000). The devtools dashboard reads from it:

- `GET /__devtools/api/logs?level=&q=&requestId=&sinceMs=&limit=` — filtered history
- `GET /__devtools/api/logs/stream` — SSE live tail

Disable per-service with `LoggerModule.forRoot({ buffer: false })`, or supply a custom buffer instance. `child()` loggers inherit the parent buffer.

For the React dashboard that consumes these endpoints, see the [Dashboard guide](/guide/dashboard) and `apps/dashboard` in the packages repo (`bun run dev:dashboard`).
