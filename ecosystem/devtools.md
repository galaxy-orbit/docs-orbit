# Devtools

Developer tooling for Orbit: a `DevtoolsDashboard` with an embedded HTML UI, a JSON/SSE API for the React dashboard in `apps/dashboard`, request telemetry, and pretty error formatting/typed errors.

## Overview

`@galaxy-stack/orbit-devtools` has two parts:

1. **`DevtoolsDashboard`** — created with `createDevtools(config?)`. It subscribes to core request telemetry (`onRequestTelemetry()`), keeps request/error/status-code statistics, pushes metrics history, and serves both a self-contained HTML dashboard and `/api/*` endpoints through `createHandler()`.
2. **Error utilities** — `formatError`, `formatErrorToString`, `prettyPrintError`, `createErrorMiddleware` and typed errors (`BetterError`, `ValidationError`, `NotFoundError`, `UnauthorizedError`, `ForbiddenError`, `ConflictError`).

The embedded UI has tabs **Overview**, **Routes**, **DI Graph**, **Modules**, **Metrics**. The React SPA in `apps/dashboard` (Vite + React + ECharts) consumes `/api/data`, `/api/logs` and `/api/logs/stream`; see the [Dashboard guide](/guide/dashboard).

## Setup

```typescript
import { BunFactory } from '@galaxy-stack/orbit-core';
import { createDevtools } from '@galaxy-stack/orbit-devtools';

const app = await BunFactory.create(AppModule);

const devtools = createDevtools({
  title: 'My App Devtools',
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

// Mount the handler as fetch middleware under the devtools prefix
app.use(async (request, next) => {
  if (new URL(request.url).pathname.startsWith('/__devtools')) {
    return devtools.createHandler()(request);
  }
  return next();
});

await app.listen(3000);
```

Open `http://localhost:3000/__devtools`. Creating the dashboard automatically subscribes to request telemetry emitted by `BunFactory.create()` / `OrbitFactory.create()`; logs come from the global logger buffer (`LoggerModule.forRoot({ buffer: true })`, the default).

## Configuration

```typescript
createDevtools({
  title: 'My Devtools',       // Dashboard title (default 'Orbit Devtools')
  port: 9229,                  // Metadata only — the handler is served by your Orbit app
  path: '/__devtools',         // Mount path (default '/__devtools')
  theme: 'auto',               // 'light' | 'dark' | 'auto'
  refreshInterval: 1000,       // UI polling interval in ms
  auth: {
    enabled: true,             // HTTP Basic auth enforced by createHandler()
    username: 'admin',
    password: 'secret',
  },
});
```

## Providing Data

### Routes

```typescript
devtools.setRoutes([
  { method: 'GET', path: '/users', controller: 'UserController', handler: 'findAll', guards: ['AuthGuard'], pipes: ['ValidationPipe'] },
  { method: 'POST', path: '/users', controller: 'UserController', handler: 'create', guards: ['AuthGuard'], pipes: ['ValidationPipe'], interceptors: ['LoggingInterceptor'] },
]);
```

`RouteInfo`: `{ method, path, controller, handler, guards?, pipes?, interceptors? }`.

### Providers

```typescript
devtools.setProviders([
  { name: 'UserService', scope: 'singleton', dependencies: ['UserRepository', 'CacheService'], module: 'UserModule' },
  { name: 'RequestLogger', scope: 'request', dependencies: ['REQUEST'], module: 'AppModule' },
]);
```

`ProviderInfo`: `{ name, scope: 'singleton' | 'request' | 'transient', dependencies, module }`.

### Modules

```typescript
devtools.setModules([
  { name: 'AppModule', controllers: ['AppController'], providers: ['AppService'], imports: ['UserModule'], exports: [] },
  { name: 'UserModule', controllers: ['UserController'], providers: ['UserService', 'UserRepository'], imports: [], exports: ['UserService'] },
]);
```

`setModules()` also rebuilds the module **topology** (nodes for modules/controllers/providers and edges for imports, exports, controller and provider wiring) served at `/api/topology`.

### Container, event bus and GraphQL

```typescript
devtools.setContainer(app.getContainer()); // resolves EventBus (if installed) and GraphQLHandler for the schema graph
devtools.setEventBusWiring([{ event: 'user.created', handlers: [{ handler: 'SendWelcomeEmail.handle' }] }]);
devtools.setGraphQLSchemaGraph({ nodes: [], edges: [] });
```

### Real-time Metrics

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

`pushMetrics` stamps `timestamp` and keeps up to 60 snapshots (`metrics` in `DashboardData`).

### Telemetry and manual records

Per-route stats, status-code buckets (`2xx`/`3xx`/`4xx`/`5xx`) and error groups are filled automatically from telemetry when the app is created with `BunFactory.create()`. You can also call `devtools.recordRequest({ method, path }, status, durationMs)` and `devtools.recordError({ name, message, stack? })` directly.

## Endpoints

| Endpoint | Returns |
|---|---|
| `GET <path>` | Embedded HTML dashboard |
| `GET <path>/api/data` | `DashboardData`: routes, providers, modules, metrics, routeStats, statusCodes, errorGroups, topology |
| `GET <path>/api/modules` | Module list |
| `GET <path>/api/event-bus` | Event-bus wiring |
| `GET <path>/api/graphql/schema-graph` | GraphQL schema graph |
| `GET <path>/api/topology` | Topology nodes/edges |
| `GET <path>/api/schema` | Data schema |
| `GET <path>/api/requests` | Request log (`requests()`) |
| `GET <path>/api/errors` | Grouped errors |
| `GET <path>/api/logs` | Log buffer query (`level`, `q`, `requestId`, `sinceMs`, `limit`) |
| `GET <path>/api/logs/stream` | SSE log stream |

`GET <path>/api/data` shape:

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

Other accessors on `DevtoolsDashboard`: `statusCodes()`, `requests()`, `generateHtml()`, `createHandler()`. (`pushMetrics`, `recordRequest`, `recordError`, `setRoutes`, `setProviders`, `setModules`, `setContainer`, `setEventWiring`, `setEventBusWiring`, `setGraphQLSchemaGraph`.)

## Security

In production:

1. Disable devtools completely, or
2. Enable Basic auth (`auth.enabled` — enforced by `createHandler()`, returns 401 JSON when unauthorized), and
3. Restrict to an internal network.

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

## Error Formatting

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

// Format one error (stack frames + source context)
const formatted = await formatError(error, { contextLines: 2, includeSource: true });
console.log(formatErrorToString(formatted));

// Print a pretty report
await prettyPrintError(error);

// Fetch middleware: catches downstream errors and returns JSON
app.use(createErrorMiddleware());
```

`createErrorMiddleware(options?)` catches errors thrown by `next()`, prints them, and responds with JSON `{ statusCode, message, error, code?, stack?, help? }` — `stack`/`help` are omitted when `NODE_ENV=production`. The status is `error.status || error.statusCode || 500`.

Built-in errors (all extend `BetterError`, which carries `statusCode`, optional `code` and `context`, and `toJSON()`):

```typescript
throw new BetterError('Something failed', 'MY_CODE', { detail: 1 }); // 500
throw new ValidationError('Validation failed', { email: ['Invalid email format'] }); // 400
throw new NotFoundError('User', '123'); // 404 — "User with id 123 not found"
throw new UnauthorizedError('Token expired'); // 401
throw new ForbiddenError('Insufficient permissions'); // 403
throw new ConflictError('Email already exists', 'user'); // 409
```

## Exports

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
