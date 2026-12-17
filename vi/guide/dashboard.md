# Dashboard

Orbit đi kèm **dashboard web** hiển thị thời gian thực routes, metrics, logs, topology module và dữ liệu devtools. Có hai UI, cùng dùng API của `@galaxy-stack/orbit-devtools`:

| UI | Vị trí | Là gì |
|---|---|---|
| Dashboard nhúng | Do `devtools.createHandler()` phục vụ tại `<path>` (mặc định `/__devtools`) | Một trang HTML tự chứa do `DevtoolsDashboard.generateHtml()` render; tab Overview, Routes, DI Graph, Modules, Metrics |
| Dashboard React | `apps/dashboard` trong repo packages (Vite + React + ECharts) | SPA riêng với stat card, biểu đồ thời gian RPS/latency/memory, SSE live log, bảng routes; dev server cổng 5174 proxy `/__devtools` tới app cổng 3000 |

Tài liệu tham khảo API đầy đủ (`DevtoolsDashboard` methods, endpoint, config, format lỗi, custom error) xem [Devtools](/vi/ecosystem/devtools).

## Bật devtools trong ứng dụng

```typescript
import { createDevtools } from '@galaxy-stack/orbit-devtools';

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

app.use(async (request, next) => {
  if (new URL(request.url).pathname.startsWith('/__devtools')) {
    return devtools.createHandler()(request);
  }
  return next();
});
```

Telemetry request được thu tự động: tạo dashboard sẽ subscribe `onRequestTelemetry()` từ `@galaxy-stack/orbit-core`, và `BunFactory.create()` / `OrbitFactory.create()` phát telemetry cho mọi request đã xử lý (method, path, status, duration, error). Log lấy từ ring buffer chung của `LoggerService` (`buffer: true` mặc định) qua `getGlobalLogBuffer()`.

Mở UI nhúng tại `http://localhost:3000/__devtools` (không cần Vite).

## Chạy dashboard React (chế độ phát triển)

```bash
# 1. chạy app Orbit đã gắn devtools ở cổng 3000
# 2. tại gốc repo packages:
cd apps/dashboard
bun install
bun run dev        # hoặc từ gốc repo: bun run dev:dashboard
```

Vite dev server chạy tại `http://localhost:5174`, proxy `/__devtools` tới `http://localhost:3000` (`vite.config.ts`). Nó tiêu thụ:

- `GET /__devtools/api/data` — routes, providers, modules, lịch sử metrics, status codes, thống kê request
- `GET /__devtools/api/logs?level=&q=&requestId=&sinceMs=&limit=`
- `GET /__devtools/api/logs/stream` (SSE)

Build SPA cho production bằng `bun run build:dashboard` (xuất ra `apps/dashboard/dist`); phục vụ từ host tĩnh hoặc mount cạnh API để SPA và `/__devtools` cùng origin.

## Cung cấp dữ liệu

Ngoài telemetry và log tự động, cấp thêm dữ liệu dashboard cần hiển thị:

```typescript
// Routes → GET /__devtools/api/data
devtools.setRoutes(app.getRoutes().map((r) => ({
  method: r.method,
  path: r.path,
  controller: r.controller.name,
  handler: r.methodName,
})));

// Đồ thị DI / module / topology
devtools.setProviders([...]); // ProviderInfo[]: name, scope, dependencies, module
devtools.setModules([...]);   // ModuleInfo[]: name, controllers, providers, imports, exports
devtools.setContainer(app.getContainer()); // cho phép tra GraphQL schema graph + event-bus wiring

// Event bus + GraphQL explorers
devtools.setEventBusWiring([...]);          // [{ event, handlers: [{ handler }] }]
devtools.setGraphQLSchemaGraph({ nodes: [], edges: [] });
```

Có thể đẩy snapshot metrics theo nhịp bất kỳ bằng `devtools.pushMetrics({ timestamp, requestsPerSecond, avgLatency, errorRate, activeConnections, memoryUsage, cpuUsage })` (`timestamp` tự thêm nếu thiếu). Thực tế thống kê theo route và bộ đếm status code đã tự điền từ telemetry request, nên chỉ cần `pushMetrics` nếu muốn có mẫu RPS/latency/memory tùy chỉnh trong lịch sử.

## Endpoint

| Endpoint | Trả về |
|---|---|
| `GET <path>` | Dashboard HTML nhúng (có thể bật Basic auth) |
| `GET <path>/api/data` | `DashboardData` tổng hợp (routes, providers, modules, metrics, routeStats, statusCodes, errorGroups, topology) |
| `GET <path>/api/modules` | Danh sách module |
| `GET <path>/api/event-bus` | Event-bus wiring |
| `GET <path>/api/graphql/schema-graph` | GraphQL schema graph (khi có `GraphQLHandler` và container) |
| `GET <path>/api/topology` | Node/edge topology module |
| `GET <path>/api/schema` | Schema dữ liệu |
| `GET <path>/api/requests` | Thống kê request theo route |
| `GET <path>/api/errors` | Lỗi đã nhóm |
| `GET <path>/api/logs` | Entry log trong buffer đã lọc (`level`, `q`, `requestId`, `sinceMs`, `limit`) |
| `GET <path>/api/logs/stream` | Stream SSE entry log |

Mọi API route tôn trọng `auth` khi bật (HTTP Basic; nếu không thì trả JSON 401).

## Khắc phục sự cố

**Dashboard trắng / không có dữ liệu:** kiểm tra devtools được mount đúng `path` đã cấu hình, middleware chạy trước route của bạn (hoặc ít nhất khớp tiền tố), và `target` trong `apps/dashboard/vite.config.ts` khớp cổng app.

**EventSource logs không kết nối:** proxy Vite chỉ hoạt động ở chế độ dev. Ở production hãy phục vụ SPA và `/__devtools` cùng một origin.

**Không có log:** xác nhận buffer logger đang bật (`LoggerModule.forRoot({ buffer: true })`, mặc định) và app dùng `LoggerService` từ `@galaxy-stack/orbit-logger`.

**Không có routes/providers/modules:** gọi `setRoutes()`, `setProviders()` và `setModules()` — telemetry một mình chỉ điền thống kê request, lỗi và topology dẫn xuất từ modules.

Xem thêm: [Devtools API reference](/vi/ecosystem/devtools), [Ghi nhật ký](/vi/guide/logging).
