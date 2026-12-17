# Dashboard

Orbit ships a **web dashboard** for real-time visibility into routes, metrics, logs, module topology and devtools data. There are two UIs, both driven by the `@galaxy-stack/orbit-devtools` API:

| UI | Location | What it is |
|---|---|---|
| Embedded dashboard | Served by `devtools.createHandler()` at `<path>` (default `/__devtools`) | Single self-contained HTML page rendered by `DevtoolsDashboard.generateHtml()`; tabs Overview, Routes, DI Graph, Modules, Metrics |
| React admin dashboard | `apps/dashboard` in the packages repo (Vite + React + ECharts) | Standalone SPA with stat cards, RPS/latency/memory time-series, SSE live log tail, routes table; dev server on port 5174 proxies `/__devtools` to your app on port 3000 |

For the full API reference (`DevtoolsDashboard` methods, endpoints, config, error formatting, custom errors), see [Devtools](/ecosystem/devtools).

## Enable devtools in your app

```typescript
import { createDevtools } from '@galaxy-stack/orbit-devtools';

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

app.use(async (request, next) => {
  if (new URL(request.url).pathname.startsWith('/__devtools')) {
    return devtools.createHandler()(request);
  }
  return next();
});
```

Request telemetry is collected automatically: creating the dashboard subscribes to `onRequestTelemetry()` from `@galaxy-stack/orbit-core`, and `BunFactory.create()` / `OrbitFactory.create()` emit telemetry for every handled request (method, path, status, duration, error). Logs come from the shared `LoggerService` ring buffer (`buffer: true` by default) via `getGlobalLogBuffer()`.

Open the embedded UI at `http://localhost:3000/__devtools` (no Vite needed).

## Run the React dashboard (development)

```bash
# 1. start your Orbit app with devtools mounted on :3000
# 2. in the packages repo root:
cd apps/dashboard
bun install
bun run dev        # or from the repo root: bun run dev:dashboard
```

The Vite dev server listens on `http://localhost:5174` and proxies `/__devtools` to `http://localhost:3000` (`vite.config.ts`). It consumes:

- `GET /__devtools/api/data` — routes, providers, modules, metrics history, status codes, request stats
- `GET /__devtools/api/logs?level=&q=&requestId=&sinceMs=&limit=`
- `GET /__devtools/api/logs/stream` (SSE)

Build the SPA for production with `bun run build:dashboard` (outputs `apps/dashboard/dist`); serve it from any static host or mount it next to your API so SPA and `/__devtools` share an origin.

## Providing data

Beyond the automatic telemetry and logs, feed the dashboard with whatever it should display:

```typescript
// Routes → GET /__devtools/api/data
devtools.setRoutes(app.getRoutes().map((r) => ({
  method: r.method,
  path: r.path,
  controller: r.controller.name,
  handler: r.methodName,
})));

// DI graph / modules / topology
devtools.setProviders([...]); // ProviderInfo[]: name, scope, dependencies, module
devtools.setModules([...]);   // ModuleInfo[]: name, controllers, providers, imports, exports
devtools.setContainer(app.getContainer()); // enables GraphQL schema graph + event-bus wiring lookup

// Event bus + GraphQL explorers
devtools.setEventBusWiring([...]);          // [{ event, handlers: [{ handler }] }]
devtools.setGraphQLSchemaGraph({ nodes: [], edges: [] });
```

Metrics snapshots can be pushed at any cadence with `devtools.pushMetrics({ timestamp, requestsPerSecond, avgLatency, errorRate, activeConnections, memoryUsage, cpuUsage })` (`timestamp` is added automatically if omitted). In practice the per-route stats and status-code counters are already filled from request telemetry, so you only need `pushMetrics` if you want custom RPS/latency/memory samples in the history.

## Endpoints

| Endpoint | Returns |
|---|---|
| `GET <path>` | Embedded HTML dashboard (with optional Basic auth) |
| `GET <path>/api/data` | Aggregate `DashboardData` (routes, providers, modules, metrics, routeStats, statusCodes, errorGroups, topology) |
| `GET <path>/api/modules` | Module list |
| `GET <path>/api/event-bus` | Event-bus wiring |
| `GET <path>/api/graphql/schema-graph` | GraphQL schema graph (when `GraphQLHandler` and a container are available) |
| `GET <path>/api/topology` | Module topology nodes/edges |
| `GET <path>/api/schema` | Data schema |
| `GET <path>/api/requests` | Per-route request statistics |
| `GET <path>/api/errors` | Grouped errors |
| `GET <path>/api/logs` | Filtered log buffer entries (`level`, `q`, `requestId`, `sinceMs`, `limit`) |
| `GET <path>/api/logs/stream` | SSE stream of log entries |

All API routes honour `auth` when enabled (HTTP Basic, 401 JSON otherwise).

## Troubleshooting

**Blank dashboard / no data:** check that devtools is mounted with the same `path` you configured, that the middleware runs before your routes (or at least matches the prefix), and that the React dashboard proxy target in `apps/dashboard/vite.config.ts` matches your app's port.

**EventSource logs not connecting:** the Vite proxy only works in dev. In production serve the SPA and `/__devtools` from the same origin.

**No log entries:** confirm the logger buffer is enabled (`LoggerModule.forRoot({ buffer: true })`, the default) and that the app uses `LoggerService` from `@galaxy-stack/orbit-logger`.

**No routes/providers/modules:** call `setRoutes()`, `setProviders()` and `setModules()` — telemetry alone only fills request stats, errors and topology derived from modules.

See also: [Devtools API reference](/ecosystem/devtools), [Logging](/guide/logging).
