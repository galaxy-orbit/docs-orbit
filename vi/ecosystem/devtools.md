# Devtools

Công cụ phát triển cho Orbit: `DevtoolsDashboard` với UI HTML nhúng, API JSON/SSE cho dashboard React trong `apps/dashboard`, telemetry request, cùng format lỗi đẹp và lỗi có kiểu.

## Tổng quan

`@galaxy-stack/orbit-devtools` gồm hai phần:

1. **`DevtoolsDashboard`** — tạo bằng `createDevtools(config?)`. Nó subscribe telemetry request của core (`onRequestTelemetry()`), giữ thống kê request/lỗi/status code, lịch sử metrics và phục vụ cả dashboard HTML tự chứa lẫn endpoint `/api/*` qua `createHandler()`.
2. **Tiện ích lỗi** — `formatError`, `formatErrorToString`, `prettyPrintError`, `createErrorMiddleware` và lỗi có kiểu (`BetterError`, `ValidationError`, `NotFoundError`, `UnauthorizedError`, `ForbiddenError`, `ConflictError`).

UI nhúng có các tab **Overview**, **Routes**, **DI Graph**, **Modules**, **Metrics**. SPA React trong `apps/dashboard` (Vite + React + ECharts) tiêu thụ `/api/data`, `/api/logs` và `/api/logs/stream`; xem [hướng dẫn Dashboard](/vi/guide/dashboard).

## Thiết lập

```typescript
import { BunFactory } from '@galaxy-stack/orbit-core';
import { createDevtools } from '@galaxy-stack/orbit-devtools';

const app = await BunFactory.create(AppModule);

const devtools = createDevtools({
  title: 'Devtools ứng dụng của tôi',
  path: '/__devtools',
  theme: 'auto',
  auth: { enabled: true, username: 'admin', password: process.env.DEVTOOLS_PASSWORD! },
});

devtools.setRoutes(app.getRoutes().map((r) => ({
  method: r.method,
  path: r.path,
  controller: r.controller.name,
  handler: r.methodName,
})));

// Gắn handler làm fetch middleware dưới tiền tố devtools
app.use(async (request, next) => {
  if (new URL(request.url).pathname.startsWith('/__devtools')) {
    return devtools.createHandler()(request);
  }
  return next();
});

await app.listen(3000);
```

Mở `http://localhost:3000/__devtools`. Tạo dashboard sẽ tự subscribe telemetry request do `BunFactory.create()` / `OrbitFactory.create()` phát ra; log lấy từ buffer logger toàn cục (`LoggerModule.forRoot({ buffer: true })`, mặc định).

## Cấu hình

```typescript
createDevtools({
  title: 'Devtools của tôi',   // Tiêu đề dashboard (mặc định 'Orbit Devtools')
  port: 9229,                  // Chỉ metadata — handler do app Orbit phục vụ
  path: '/__devtools',         // Đường dẫn mount (mặc định '/__devtools')
  theme: 'auto',               // 'light' | 'dark' | 'auto'
  refreshInterval: 1000,       // Chu kỳ polling UI (ms)
  auth: {
    enabled: true,             // HTTP Basic auth do createHandler() thực thi
    username: 'admin',
    password: 'secret',
  },
});
```

## Cung cấp dữ liệu

### Route

```typescript
devtools.setRoutes([
  { method: 'GET', path: '/users', controller: 'UserController', handler: 'findAll', guards: ['AuthGuard'], pipes: ['ValidationPipe'] },
  { method: 'POST', path: '/users', controller: 'UserController', handler: 'create', guards: ['AuthGuard'], pipes: ['ValidationPipe'], interceptors: ['LoggingInterceptor'] },
]);
```

`RouteInfo`: `{ method, path, controller, handler, guards?, pipes?, interceptors? }`.

### Provider

```typescript
devtools.setProviders([
  { name: 'UserService', scope: 'singleton', dependencies: ['UserRepository', 'CacheService'], module: 'UserModule' },
  { name: 'RequestLogger', scope: 'request', dependencies: ['REQUEST'], module: 'AppModule' },
]);
```

`ProviderInfo`: `{ name, scope: 'singleton' | 'request' | 'transient', dependencies, module }`.

### Module

```typescript
devtools.setModules([
  { name: 'AppModule', controllers: ['AppController'], providers: ['AppService'], imports: ['UserModule'], exports: [] },
  { name: 'UserModule', controllers: ['UserController'], providers: ['UserService', 'UserRepository'], imports: [], exports: ['UserService'] },
]);
```

`setModules()` cũng dựng lại **topology** module (node cho module/controller/provider và edge cho imports, exports, controller, provider) phục vụ tại `/api/topology`.

### Container, event bus và GraphQL

```typescript
devtools.setContainer(app.getContainer()); // resolve EventBus (nếu có) và GraphQLHandler cho schema graph
devtools.setEventBusWiring([{ event: 'user.created', handlers: [{ handler: 'SendWelcomeEmail.handle' }] }]);
devtools.setGraphQLSchemaGraph({ nodes: [], edges: [] });
```

### Metric thời gian thực

```typescript
setInterval(() => {
  devtools.pushMetrics({
    requestsPerSecond: calculateRPS(),
    avgLatency: calculateLatency(),
    errorRate: calculateErrorRate(),
    activeConnections: getActiveConnections(),
    memoryUsage: process.memoryUsage().heapUsed,
    cpuUsage: getCpuUsage(),
  });
}, 1000);
```

`pushMetrics` tự gắn `timestamp` và giữ tối đa 60 snapshot (`metrics` trong `DashboardData`).

### Telemetry và ghi thủ công

Thống kê theo route, bộ đếm status code (`2xx`/`3xx`/`4xx`/`5xx`) và nhóm lỗi được điền tự động từ telemetry khi app tạo bằng `BunFactory.create()`. Cũng có thể gọi trực tiếp `devtools.recordRequest({ method, path }, status, durationMs)` và `devtools.recordError({ name, message, stack? })`.

## Endpoint

| Endpoint | Trả về |
|---|---|
| `GET <path>` | Dashboard HTML nhúng |
| `GET <path>/api/data` | `DashboardData`: routes, providers, modules, metrics, routeStats, statusCodes, errorGroups, topology |
| `GET <path>/api/modules` | Danh sách module |
| `GET <path>/api/event-bus` | Event-bus wiring |
| `GET <path>/api/graphql/schema-graph` | GraphQL schema graph |
| `GET <path>/api/topology` | Node/edge topology |
| `GET <path>/api/schema` | Schema dữ liệu |
| `GET <path>/api/requests` | Request log (`requests()`) |
| `GET <path>/api/errors` | Lỗi đã nhóm |
| `GET <path>/api/logs` | Truy vấn log buffer (`level`, `q`, `requestId`, `sinceMs`, `limit`) |
| `GET <path>/api/logs/stream` | Stream SSE log |

Dạng của `GET <path>/api/data`:

```typescript
interface DashboardData {
  routes: RouteInfo[];
  providers: ProviderInfo[];
  modules: ModuleInfo[];
  metrics: MetricsSnapshot[];
  routeStats: RouteStat[];
  statusCodes: { '2xx': number; '3xx': number; '4xx': number; '5xx': number };
  errorGroups: ErrorGroup[];
  topology: { nodes: TopologyNode[]; edges: TopologyEdge[] };
}
```

Accessor khác trên `DevtoolsDashboard`: `statusCodes()`, `requests()`, `generateHtml()`, `createHandler()`. (Ngoài ra `pushMetrics`, `recordRequest`, `recordError`, `setRoutes`, `setProviders`, `setModules`, `setContainer`, `setEventWiring`, `setEventBusWiring`, `setGraphQLSchemaGraph`.)

## Bảo mật

Ở production:

1. Tắt hẳn devtools, hoặc
2. Bật Basic auth (`auth.enabled` — do `createHandler()` thực thi, trả JSON 401 khi không hợp lệ), và
3. Giới hạn trong mạng nội bộ.

```typescript
if (process.env.NODE_ENV !== 'production') {
  app.use(async (request, next) => {
    if (new URL(request.url).pathname.startsWith('/__devtools')) {
      return devtools.createHandler()(request);
    }
    return next();
  });
}
```

## Format lỗi

```typescript
import {
  formatError,
  formatErrorToString,
  prettyPrintError,
  createErrorMiddleware,
  BetterError,
  ValidationError,
  NotFoundError,
  UnauthorizedError,
  ForbiddenError,
  ConflictError,
} from '@galaxy-stack/orbit-devtools';

// Format một lỗi (stack frame + source context)
const formatted = await formatError(error, { contextLines: 2, includeSource: true });
console.log(formatErrorToString(formatted));

// In báo cáo đẹp
await prettyPrintError(error);

// Fetch middleware: bắt lỗi downstream và trả JSON
app.use(createErrorMiddleware());
```

`createErrorMiddleware(options?)` bắt lỗi ném từ `next()`, in ra và trả JSON `{ statusCode, message, error, code?, stack?, help? }` — `stack`/`help` bị bỏ khi `NODE_ENV=production`. Status là `error.status || error.statusCode || 500`.

Lỗi có sẵn (đều mở rộng `BetterError`, mang `statusCode`, `code`/`context` tùy chọn và `toJSON()`):

```typescript
throw new BetterError('Something failed', 'MY_CODE', { detail: 1 }); // 500
throw new ValidationError('Validation failed', { email: ['Invalid email format'] }); // 400
throw new NotFoundError('User', '123'); // 404 — "User with id 123 not found"
throw new UnauthorizedError('Token expired'); // 401
throw new ForbiddenError('Insufficient permissions'); // 403
throw new ConflictError('Email already exists', 'user'); // 409
```

## Xuất khẩu

```typescript
export {
  // Dashboard
  DevtoolsDashboard,
  createDevtools,
  type DashboardConfig,
  type DashboardData,
  type RouteInfo,
  type ProviderInfo,
  type ModuleInfo,
  type MetricsSnapshot,
  type RouteStat,
  type StatusCounts,
  type ErrorGroup,
  type Topology,
  type TopologyNode,
  type TopologyEdge,

  // Errors
  formatError,
  formatErrorToString,
  prettyPrintError,
  createErrorMiddleware,
  type ErrorFormatterOptions,
  type FormattedError,
  type StackFrame,
  type SourceContext,
  BetterError,
  ValidationError,
  NotFoundError,
  UnauthorizedError,
  ForbiddenError,
  ConflictError,
};
```
