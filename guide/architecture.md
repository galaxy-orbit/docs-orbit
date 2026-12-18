# Architecture & Status

This page describes how Orbit is put together today: repository layout, package layers, runtime support, and the known limitations that are intentional or still on the roadmap.

## Repositories

Orbit is a monorepo-of-repos: `galaxy-orbit/packages` is the private development workspace, and every public package is published from its own public repository (`galaxy-orbit/orbit-<name>`). See [Release & publishing](#release-publishing) for how a release is cut.

| Repository | Contents |
|---|---|
| `galaxy-orbit/packages` (private) | Development monorepo: 38 public `@galaxy-stack/orbit-*` packages + 2 private workspace packages (`@galaxy-stack/orbit-docs`, `orbit-vscode`), plus the React dashboard app (`apps/dashboard`) and the benchmark suite (`benchmarks/`). Runs CI only (`ci.yml`) — no publish workflow |
| `galaxy-orbit/orbit-<name>` (public, one per package) | Standalone publish source for each public package (e.g. `orbit-core`, `orbit-cache`, `orbit-graphql`); `.github/workflows/publish.yml` publishes to npm via OIDC trusted publishing |
| `orbit-cli/` | `@galaxy-stack/orbit-cli` — Bun-only CLI (`orbit`): `new`, `generate`, `dev`, `build`, `test`, `migrate`, `info`; released from `galaxy-orbit/orbit-cli` |
| `orbit-mcp/` | `@galaxy-stack/orbit-mcp` — stdio MCP server (protocol `2025-03-26`), zero runtime deps, Bun or Node ≥ 18; ships `skills/orbit-framework/SKILL.md`; released from `galaxy-orbit/orbit-mcp` |
| `docs-orbit/` | This VitePress documentation site (English + Vietnamese); auto-deploys to Vercel on every push to `main` |

## Runtime support

| Runtime | Supported |
|---|---|
| Bun | Primary runtime — developed and tested on Bun 1.4.x; all packages target Bun |
| Node.js | Only the MCP server and pure-utility packages are tested under Node ≥ 18; the framework, CLI and scaffolded projects target Bun |

TypeScript decorator metadata requires `experimentalDecorators` and `emitDecoratorMetadata` when type-checking or compiling with `tsc`; Bun runs the same code without a separate build step.

## Package layers

### Core

| Package | Version | Role |
|---|---|---|
| `@galaxy-stack/orbit-core` | 0.3.2 | Application factory (`OrbitFactory`/`BunFactory`), DI container, module compiler, router (NestJS-compatible API versioning via `enableVersioning`), execution pipeline, HTTP decorators, resilience/cluster helpers |
| `@galaxy-stack/orbit-common` | 0.2.1 | Shared decorators, exceptions, pipes, execution contracts, security-header helpers (re-exported by core) |
| `@galaxy-stack/orbit-config` | 0.1.11 | `ConfigModule`/`ConfigService`, .env loading, profiles, namespaces, Zod validation |
| `@galaxy-stack/orbit-validation` | 0.1.12 | Zod validation pipes and transform decorators |
| `@galaxy-stack/orbit-platform-bun` | 0.1.12 | `BunAdapter` — the low-level `Bun.serve` adapter |
| `@galaxy-stack/orbit-mapped-types` | 0.2.0 | `PartialType`, `PickType`, `OmitType`, `IntersectionType` (variadic + array forms) with metadata/initializer inheritance |
| `@galaxy-stack/orbit-cqrs` | 0.2.0 | Command/Query/Event buses, `EventPublisher`, `AggregateRoot`, `@Saga()` + `ofType()` (RxJS-backed `EventBus`; command/query buses stay async/await) |

### Data & messaging

| Package | Version | Role |
|---|---|---|
| `@galaxy-stack/orbit-database` | 0.1.13 | `DatabaseModule`, `BunDataSource`, `Repository`/`DrizzleRepository`, Drizzle entities, transactions |
| `@galaxy-stack/orbit-cache` | 0.1.12 | Memory/Redis cache, `CacheInterceptor`, `@Cacheable`-style decorators |
| `@galaxy-stack/orbit-event-bus` | 0.7.2 | In-process event bus (`EventBusModule`, `@OnEvent`) |
| `@galaxy-stack/orbit-queue` | 0.9.2 | Job queues (memory/Redis drivers) |
| `@galaxy-stack/orbit-sse` | 0.6.2 | Server-Sent Events helper |
| `@galaxy-stack/orbit-http-client` | 0.5.2 | Typed HTTP client |
| `@galaxy-stack/orbit-i18n` | 0.6.2 | Internationalization |
| `@galaxy-stack/orbit-file-storage` | 0.6.2 | Local/S3-style file storage drivers |

### Microservices

| Package | Version | Transport |
|---|---|---|
| `@galaxy-stack/orbit-microservices` | 0.1.11 | Base classes (`MicroserviceFactory`, `Server`, `ClientProxy`, decorators, client registry) |
| `@galaxy-stack/orbit-microservices-tcp` | 0.1.10 | Newline-delimited JSON over Bun TCP |
| `@galaxy-stack/orbit-microservices-redis` | 0.1.10 | RESP + Pub/Sub |
| `@galaxy-stack/orbit-microservices-nats` | 0.1.10 | NATS text protocol, queue groups, wildcards |
| `@galaxy-stack/orbit-microservices-rmq` | 0.1.10 | AMQP 0-9-1 |
| `@galaxy-stack/orbit-microservices-kafka` | 0.1.10 | Kafka binary protocol, consumer groups |
| `@galaxy-stack/orbit-microservices-grpc` | 0.1.10 | HTTP/2 + gRPC framing |

### GraphQL & WebSocket

| Package | Version | Role |
|---|---|---|
| `@galaxy-stack/orbit-graphql` | 0.1.17 | Code-first schema builder, `GraphQLHandler`, DataLoader, subscriptions, security limits |
| `@galaxy-stack/orbit-graphql-federation` | 0.1.13 | Federation v2 subgraph helpers |
| `@galaxy-stack/orbit-websockets` | 0.1.11 | Gateways, `@SubscribeMessage`, `BunWebSocketAdapter`, `WebSocketsModule` |

### Security

| Package | Version | Role |
|---|---|---|
| `@galaxy-stack/orbit-auth` | 0.1.11 | JWT via `jose`, `JwtAuthGuard`, `CurrentUser`, password hashing with `Bun.password` |
| `@galaxy-stack/orbit-security` | 0.1.11 | CSRF, sanitization pipes, API keys, crypto helpers, rate-limit primitives |
| `@galaxy-stack/orbit-throttler` | 0.1.12 | `ThrottlerModule`, `ThrottlerGuard`, `@Throttle`, `@SkipThrottle`, Redis storage |

### Observability

| Package | Version | Role |
|---|---|---|
| `@galaxy-stack/orbit-logger` | 0.6.2 | `LoggerModule`/`LoggerService`, transports, formatters, log buffer, request logger middleware |
| `@galaxy-stack/orbit-observability` | 0.1.11 | `Tracer`, `MetricsRegistry`, correlation-aware `Logger` |
| `@galaxy-stack/orbit-telemetry` | 0.1.12 | Telemetry collection/reporting |
| `@galaxy-stack/orbit-terminus` | 0.1.11 | Health checks (memory, HTTP, database indicators) |

### Tooling & DX

| Package | Version | Role |
|---|---|---|
| `@galaxy-stack/orbit-schedule` | 0.1.11 | `@Cron`, `@Interval`, `@Timeout`, `SchedulerService` |
| `@galaxy-stack/orbit-swagger` | 0.1.12 | OpenAPI document builder, Swagger UI, decorators |
| `@galaxy-stack/orbit-docs` (private) | 0.1.0 | API playground and TypeScript SDK generator |
| `@galaxy-stack/orbit-devtools` | 0.9.2 | `DevtoolsDashboard` + error formatting/typed errors |
| `@galaxy-stack/orbit-runtime` | 0.1.11 | Bun runtime optimizations |
| `@galaxy-stack/orbit-compression` | 0.2.0 | HTTP response compression middleware (br/gzip/deflate via `node:zlib`, `Accept-Encoding` negotiation, buffered default + opt-in streaming) |
| `@galaxy-stack/orbit-testing` | 0.1.10 | `Test`, E2E helpers, snapshots, contracts, load testing |
| `orbit-vscode` (private) | 0.1.0 | VS Code snippets, autocomplete, diagnostics |

### Separate repositories

| Package | Version | Notes |
|---|---|---|
| `@galaxy-stack/orbit-cli` | 0.1.18 | Bun-only CLI; see [Orbit CLI](/ecosystem/cli) |
| `@galaxy-stack/orbit-mcp` | 0.4.4 | stdio MCP server + skill; see [MCP](/packages/mcp) |

## Release & publishing

A release starts in the monorepo and ends in each package's standalone repository — the monorepo is the development workspace and runs CI only.

1. **Describe the change** with a changeset in `packages/`: `bun run changeset` writes `.changeset/*.md`; commit it.
2. **Version the monorepo** with `bunx changeset version` (bumps versions, rewrites internal dependency ranges and each package's `CHANGELOG.md`), then commit.
3. **Sync each changed package to its standalone repository**: `bash scripts/sync-repo.sh <package-dir> push` (e.g. `sync-repo.sh common push`, then `sync-repo.sh core push`, then the dependents). The script clones or copies `galaxy-orbit/orbit-<name>`, overlays the monorepo package (keeping the standalone repo's `.github/`, `.changeset/` and `CHANGELOG.md`), ships `scripts/build-types.sh` and a paths-free `tsconfig.base.json`, rewrites `package.json` repository metadata to the standalone repo (required for npm provenance), commits `sync: <pkg>@<version> from orbit monorepo` and pushes `main`.
4. **The standalone repository publishes itself**: its `.github/workflows/publish.yml` runs on push to `main` (or `workflow_dispatch`), builds JS + declarations, runs `bunx changeset version` (normally a no-op, because versions were already bumped in the monorepo), checks that the package exists on npm, and publishes with `bunx changeset publish` using npm **OIDC trusted publishing** (`id-token: write`, `NPM_CONFIG_PROVENANCE: true`) — no `NPM_TOKEN` is required. Publish dependencies first (`common`, then `core`, then dependents). `sync-repo.sh` regenerates each standalone repo's `publish.yml`/`ci.yml` so the workflow stays current.

Notes:

- **The monorepo has no publish workflow.** `galaxy-orbit/packages` is private, so OIDC trusted publishing cannot authenticate from it; its only workflow is `ci.yml` (typecheck, build, unit tests + coverage, e2e). `publish.yml` lives in each standalone repository.
- **Brand-new package names** start with a one-time manual bootstrap: npm has no pending trusted-publisher registration for a package that does not exist yet, so the first release is published by hand (or via `npm stage publish` + maintainer approval) and the repository/workflow is then registered as a trusted publisher on npmjs.com. The standalone `publish.yml` detects a package that is not on npm yet (`npm view <pkg> version` fails), skips the publish step with a warning and resumes OIDC publishing once the package exists. `orbit-compression`, `orbit-cqrs` and `orbit-mapped-types` completed this bootstrap (0.1.0 manual; **0.1.1 and the current 0.2.0 line published by CI** with OIDC + npm provenance), so every later release of those packages uses the same OIDC flow as the older packages. The current published lines were all shipped through this pipeline with provenance attestations: `orbit-core` 0.3.2, `orbit-common` 0.2.1, `orbit-database` 0.1.13, `orbit-cqrs` 0.2.0, `orbit-compression` 0.2.0 and `orbit-mapped-types` 0.2.0 (verify with `npm view <pkg> dist.attestations`).
- **`orbit-cli` and `orbit-mcp`** are separate repositories with their own changeset-driven `publish.yml` (also OIDC trusted publishing); they run `bunx changeset version`, commit the bump back to `main`, and publish — `orbit-mcp` also rebuilds its `.mcpb` bundle before publishing.
- **This documentation site** (`galaxy-orbit/docs-orbit`) auto-deploys to Vercel on every push to `main`; see [Deploying the Docs to Vercel](/deploy-to-vercel).

## Request lifecycle (current implementation)

1. **Middleware** — CORS (from `OrbitFactory.create` options), then `NestModule.configure()` middleware, then `app.use()` middleware. Module middleware paths are normalized to start with `/`; controller-class `forRoutes()` expands to the controller's routes.
2. **Request scope** — every request runs inside `container.runWithRequestScope(...)` (`AsyncLocalStorage`); `REQUEST` is bound to the current Web `Request`.
3. **Guards** — global (`APP_GUARD` providers from every module first, then `useGlobalGuards`) → controller → method. First guard returning/failing `false`/throwing rejects.
4. **Interceptors** — global → controller → method; outermost runs first, handler is innermost. Promise-based: `intercept(context, next)`.
5. **Pipes** — global → controller → method → parameter-inline; each runs `transform(value, metadata)`. Validation pipes check `options.schema` or `metadata.metatype.schema` (the router now populates `metatype` from `design:paramtypes`, so DTO classes with `static schema` validate).
6. **Handler** — route/param decorators resolved; `@HttpCode`, `@Header`, `@Redirect`, `@Render` applied; `@Res()` buffers into `OrbitResponse` (returning a `Response` wins; returning `undefined` sends the buffered response or 204). An `OrbitResponse` is created for **every** request and exposed to guards/interceptors/filters via `context.getResponse()`; headers set there (e.g. rate-limit headers) are merged into the final response, including error responses.
7. **Exception filters** — when a guard/pipe/interceptor/handler throws: global → controller → method; `@Catch(...types)` matched with `instanceof` (empty `@Catch()` = catch-all); first matching filter that returns a value/`Response` wins; otherwise the default error response is sent.

## Known limitations

Most of these are tracked in the packages repo ROADMAP (`packages/ROADMAP.md`, "Known limitations"); the rest are documented design choices, not bugs in the docs:

- **Module boundaries are opt-in validation, not a rewritten container** — by default every module's providers are registered in one shared container (one instance per token, shared across modules like NestJS's shared-instance caveat), so a provider is resolvable from anywhere. Pass `OrbitFactory.create(AppModule, { strictModuleBoundaries: true })` to fail bootstrap with a `ModuleBoundaryError` when a provider/controller injects a token that is not declared locally, exported by its imports, provided by a global module, a framework token, or `@Optional()`. Re-exporting a whole module in `exports` is still not supported. See [Module boundaries](/guide/modules#module-boundaries).
- **API versioning is opt-in on the application, not automatic** — call `app.enableVersioning(options?)` before `listen()` to register/match versioned routes (`VersioningType.URI`/`HEADER`/`MEDIA_TYPE`/`CUSTOM`, `defaultVersion`, `prefix`, `@Controller({ version })`, `@Version()` with handler-level override, `VERSION_NEUTRAL`, `@Version(['1','2'])`). Without the call, route versions are ignored. The `VersioningManager`/`versioningManager` singleton and helper functions remain exported for custom wiring. There is no `setGlobalPrefix()` and `@Controller({ host })` is metadata only (no host-based route filtering). See [API Versioning](/guide/versioning).
- **CQRS is the one RxJS-backed package** — `@galaxy-stack/orbit-cqrs` 0.2.0 includes `@Saga()` and `ofType()` (`rxjs ^7.8.2` dependency): sagas are discovered from singleton DI providers, receive the `EventBus` as an `Observable<IEvent>`, and truthy emitted values are executed through `CommandBus.execute()` in order. Commands run asynchronously relative to `publish()`; saga/command errors go to `UnhandledExceptionBus` when it has listeners and are logged otherwise. Request/transient-scoped saga hosts throw `UnsupportedSagaScopeException`; command/query buses stay promise-based. See [CQRS](/packages/cqrs#sagas).
- **HTTP compression is opt-in, buffered by default with opt-in streaming** — core does not enable it by default; add `createCompressionMiddleware()` from `@galaxy-stack/orbit-compression` with `app.use()` (br/gzip/deflate, threshold, Vary). Buffered mode compresses the full body and sets `Content-Length`; pass `{ stream: true }` to pipe the response body through native zlib transforms instead (drops `Content-Length`, applies `threshold` only when the upstream declares a known `Content-Length`, and falls back to buffered when a custom `compress` function is supplied); see [Compression](/packages/compression#streaming-mode).
- **`forwardRef()` only for module imports** — constructor-level circular provider dependencies throw `Circular dependency detected: A -> B -> A`.
- **Inline parameter pipes require a field name first** — parameter decorators take `(data?, ...pipes)`, so write `@Body('field', pipe)` or `@UsePipes(...)` instead of `@Body(pipe)`.
- **GraphQL guards and interceptors run inside `GraphQLHandler`** (since `orbit-graphql` 0.1.17, with `orbit-core >= 0.3.1` for imperative app globals and request-scoped resolvers) — `APP_GUARD`/`APP_INTERCEPTOR`, `app.useGlobal*()`, module `guards`/`interceptors`, resolver `@UseGuards()`/`@UseInterceptors()` and Orbit parameter decorators apply to queries, mutations, `@ResolveField` and subscriptions. GraphQL failures still answer HTTP 200 with an `errors` array; see [GraphQL guards and interceptors](/guide/graphql#guards-and-interceptors).
- **Throttler has no extra NestJS options** — named/multiple tiers (`throttlers: [...]`), `@Throttle` `keyGenerator`, per-tier `getTracker`/`skipIf`/`ignoreUserAgents`, `@SkipThrottle({ tier: true })` and function-valued `limit`/`ttl` are supported; `blockDuration`, IPv6 subnet prefixes and the array-form module shorthand are not. See [Rate limiting](/guide/rate-limiting#named-multiple-limits).
- **Cache static keys are URL-scoped** — `@CacheKey('product')` on `GET /products/:id` stores under `product:GET:/products/1` (method + path + query); function keys are used verbatim. Contexts without a Web `Request` in `getArgs()` keep the legacy argument-hash suffix. When migrating from an earlier cache build, keys written under the old arg-hash suffix (`base:<hash>`) are not read by the URL-scoped lookup — flush or invalidate once after upgrading. See [Caching](/guide/caching) for details.
- **Live tests are opt-in and skip cleanly** — the default run stays hermetic (SQLite in memory and fake RESP sockets). The live suites are shipped and verified against real servers: Redis cache/throttler blocks run when a local Redis answers on `redis://127.0.0.1:6379/15` (auto-skip otherwise, `ORBIT_TEST_REDIS_URL` / `ORBIT_TEST_REDIS=0|1` overrides), and the database live suite runs PostgreSQL, MySQL, LibSQL and MongoDB when `ORBIT_TEST_LIVE_DB=1` or `ORBIT_TEST_PG_URL` / `ORBIT_TEST_MYSQL_URL` / `ORBIT_TEST_MONGO_URL` is set (see [Database](/packages/database#live-integration-tests)).

## What to read next

- [Quick Start](/guide/quick-start) · [Project Structure](/guide/project-structure) · [Migration from NestJS](/guide/migration)
- [Benchmarks](/guide/benchmark) · [Dashboard](/guide/dashboard) · [MCP & AI agents](/guide/ai-agents-mcp)
