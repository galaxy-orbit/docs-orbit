# Introduction

## What is Orbit?

Orbit is a progressive backend framework optimized for the [Bun](https://bun.sh) runtime. It follows NestJS-style patterns — modular architecture, decorator-based routing, and dependency injection — while leveraging Bun's native performance capabilities (`Bun.serve()`, `Bun.password`, native sockets).

The project is a set of repositories: the private monorepo `galaxy-orbit/packages` is the development workspace for **38 public `@galaxy-stack/orbit-*` packages** plus 2 private workspace packages (`orbit-docs`, `orbit-vscode`); each public package is published from its own public repository `galaxy-orbit/orbit-<name>` (see [Release & publishing](/guide/architecture#release-publishing)), and the CLI (`@galaxy-stack/orbit-cli`) and MCP server (`@galaxy-stack/orbit-mcp`) live in separate `orbit-cli` / `orbit-mcp` repositories. See [Architecture & Status](/guide/architecture) for the full package map and known limitations.

## Why Orbit?

### Native Bun Performance

Unlike frameworks that run on Node.js through adapters, Orbit is built for Bun:

- **`Bun.serve()`**: Native HTTP server without Express or Fastify overhead
- **`Bun.password`**: Built-in password hashing (Argon2id)
- **Native sockets**: Microservice transports use Bun's native TCP/WebSocket/HTTP primitives
- **`Bun.Transpiler` / `bun build`**: Fast TypeScript execution and bundling

### Familiar Patterns

If you've used NestJS, you'll feel at home:

```typescript
@Controller('users')
class UserController {
  constructor(private userService: UserService) {}

  @Get()
  findAll() {
    return this.userService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.userService.findOne(id);
  }

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.userService.create(dto);
  }
}
```

### Feature Set

- **Core**: Modules with transitive re-exports (`exports: [OtherModule]`), Controllers, Providers, DI Container (singleton/request/transient scopes, scope bubbling, `forwardRef()` circular DI for constructors and properties), global enhancers (`APP_*` and `useGlobal*`), `app.get(token)`/`app.resolve(token)`
- **Pipeline**: Middleware, Guards, Pipes, Interceptors, Exception Filters (Promise-based, `@Catch(...types)` matching)
- **HTTP**: Route/param decorators incl. host-based routing (`@Controller({ host })`, `@Get({ path, host })`, `@HostParam`), `@UploadedFile(s)`, `@Session`, `@Res()` response controller, `@Redirect`, `@Render`, `@Header`, `@HttpCode`, static assets, CORS, secure headers by default; `app.setGlobalPrefix(prefix, { exclude })` and NestJS v12 parameter decorator shorthand (`@Body(pipe)`, `@Body({ pipes, schema })`)
- **Validation**: Zod (v4 or v3) via `ValidationPipe` / `ZodValidationPipe` and transform decorators; DTO derivation via `@galaxy-stack/orbit-mapped-types`
- **CQRS**: `@galaxy-stack/orbit-cqrs` — CommandBus/QueryBus/EventBus, EventPublisher, AggregateRoot, `@Saga()` + `ofType()` (RxJS event stream; command/query buses async/await)
- **GraphQL**: Code-first schema, DataLoader, subscriptions, Federation v2
- **Database**: Drizzle ORM integration with Repository pattern, transactions and migrations
- **Microservices**: 6 transports (TCP, Redis, NATS, RabbitMQ, Kafka, gRPC over HTTP/2 with optional protobuf `.proto` definitions and a JSON fallback) implemented natively
- **WebSocket**: Gateways with `@SubscribeMessage`, `@WebSocketServer`, lifecycle hooks
- **Security**: JWT authentication, rate limiting (`@galaxy-stack/orbit-throttler`: named tiers, `blockDuration` blocking, IPv6 subnet grouping, array/async module options; memory/Redis storage), Helmet-style headers, CSRF, sanitization, API keys
- **Observability**: Tracing, Prometheus metrics, structured logging, health checks
- **DevTools**: CLI, VS Code extension, MCP server for AI agents, devtools dashboard + React dashboard, docs playground/SDK generator

## Architecture Overview

```text
HTTP Request ──▶ CORS ─▶ NestModule middleware ─▶ app.use() middleware
                    │
                    ▼
              Global guards ─▶ Controller guards ─▶ Method guards
                    │
                    ▼
              Global interceptors ─▶ Controller ─▶ Method ─▶ Handler
                    │                     (pipes wrap the handler:
                    ▼                      global → controller → method → inline)
              Exception filters (global → controller → method, @Catch matching)
```

Modules are compiled into a single shared DI container by default; controllers are discovered from every module and registered on the router. Pass `strictModuleBoundaries: true` to `OrbitFactory.create()` to validate imports/exports boundaries at bootstrap (see [Module boundaries](/guide/modules#module-boundaries)). See [Architecture & Status](/guide/architecture) for details and current limitations.

## Comparison with NestJS

| Feature | Orbit | NestJS |
|---------|-------|--------|
| Runtime | Bun (native) | Node.js |
| HTTP Server | `Bun.serve()` | Express/Fastify |
| Module System | ✅ (shared container; opt-in `strictModuleBoundaries` validation) | ✅ (encapsulated) |
| Dependency Injection | ✅ + scope bubbling | ✅ |
| Decorators | ✅ | ✅ |
| Guards/Pipes/Interceptors/Filters | ✅ Promise-based | ✅ RxJS-based |
| Microservices | 6 native transports | External libs |
| GraphQL | ✅ | ✅ |
| WebSocket | ✅ | ✅ |
| CLI / MCP | ✅ (Bun-only CLI, stdio MCP, skills) | ✅ Nest CLI |
| CQRS | ✅ (@Saga() + ofType()) | ✅ (@nestjs/cqrs) |
| Versioning & prefix | ✅ (`enableVersioning()`: URI/Header/Media-type/Custom; `setGlobalPrefix(prefix, { exclude })`) | ✅ |
| Host-based routing | ✅ (`@Controller({ host })`, `@Get({ path, host })`, `@HostParam`; `:param` matches one label) | ✅ |
| Circular DI | ✅ (`@Inject(forwardRef(() => X))` in constructors and properties) | ✅ |
| Param decorator shorthand | ✅ (`@Body(pipe)`, `@Body({ pipes, schema })`) | ✅ (v12) |
| External Dependencies | Minimal | Many |

## Requirements

- **Bun** >= 1.0.0 (developed and tested on Bun 1.4.x)
- **TypeScript** >= 5.0.0 (for decorator metadata, enable `experimentalDecorators` and `emitDecoratorMetadata`; optional with Bun's transpiler but required for `tsc`)

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

## Next Steps

- [Quick Start](/guide/quick-start) — create your first application
- [Project Structure](/guide/project-structure) — how to organise a project
- [Architecture & Status](/guide/architecture) — package layers, runtimes, known limitations
- [Modules](/guide/modules), [Controllers](/guide/controllers), [Providers](/guide/providers)
