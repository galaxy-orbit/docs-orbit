---
layout: home

hero:
  name: "Orbit"
  text: "NestJS-style Framework for Bun"
  tagline: Fast, modular, and built for the Bun runtime
  actions:
    - theme: brand
      text: Get Started
      link: /guide/introduction
    - theme: alt
      text: View on GitHub
      link: https://github.com/galaxy-orbit

features:
  - icon: ⚡
    title: Bun Native
    details: Built for Bun runtime. Uses Bun.serve(), Bun.password, and native sockets for maximum performance — with benchmarks against NestJS, Fastify, Express, Elysia and Hono.

  - icon: 🧩
    title: Modular Architecture
    details: Organize code with modules, controllers, and providers. Full dependency injection with 3 scopes — singleton, request, transient — scope bubbling, circular DI with forwardRef, and transitive module re-exports.

  - icon: 🎨
    title: Decorator-based
    details: Familiar NestJS-style decorators for routing, validation, caching, CQRS and more. @Controller, @Get, @Injectable, @Module, @CommandHandler.

  - icon: 📡
    title: 6 Microservice Transports
    details: TCP, Redis, NATS, RabbitMQ, Kafka, and gRPC over HTTP/2 with optional protobuf definitions — native implementations without external dependencies.

  - icon: 🔮
    title: GraphQL Ready
    details: Code-first GraphQL with DataLoader, subscriptions, security limits, and Federation v2 support.

  - icon: 🗄️
    title: Database Integration
    details: Drizzle ORM support for PostgreSQL, MySQL, SQLite and MongoDB with Repository pattern and transactions.

  - icon: 🔐
    title: Security Built-in
    details: Secure headers on by default, JWT authentication, rate limiting with named tiers/blockDuration/IPv6 grouping, CSRF protection, input sanitization and API keys.

  - icon: 📊
    title: Observability
    details: OpenTelemetry-style tracing, Prometheus metrics, structured logging with correlation IDs, and telemetry modules.

  - icon: 🛠️
    title: Developer Tools
    details: Bun-only CLI, VS Code extension, devtools dashboard, MCP server + skill for AI agents, and pretty error formatting.
---

<style>
:root {
  --vp-home-hero-name-color: transparent;
  --vp-home-hero-name-background: -webkit-linear-gradient(120deg, #bd34fe 30%, #41d1ff);
}
</style>

## Quick Example

```typescript
import { BunFactory, Module, Controller, Get, Injectable } from '@galaxy-stack/orbit-core';

@Injectable()
class UserService {
  getUsers() {
    return [{ id: 1, name: 'John' }];
  }
}

@Controller('users')
class UserController {
  constructor(private userService: UserService) {}

  @Get()
  findAll() {
    return this.userService.getUsers();
  }
}

@Module({
  controllers: [UserController],
  providers: [UserService],
})
class AppModule {}

const app = await BunFactory.create(AppModule);
await app.listen(3000);
```

## Why Orbit?

| Feature | Orbit | NestJS |
|---------|-------|--------|
| Runtime | Bun (native) | Node.js |
| HTTP Server | `Bun.serve()` | Express/Fastify |
| Password Hashing | `Bun.password` | bcrypt |
| Microservices | 6 native transports | External libs |
| Request pipeline | Promise-based, `@Catch(...types)` filters | RxJS-based |
| CQRS | Built in (`@Saga()` + `ofType()`) | @nestjs/cqrs |
| AI agents | MCP server + skill | — |
| Benchmarks | [Measured vs 9 alternatives](/guide/benchmark) | — |

## Packages Overview

Orbit ships **38 public `@galaxy-stack/orbit-*` packages** (plus 2 private workspace packages: `@galaxy-stack/orbit-docs` and the `orbit-vscode` extension). The private `galaxy-orbit/packages` monorepo is the development workspace; each public package is published from its own repository `galaxy-orbit/orbit-<name>` (see [Release & publishing](/guide/architecture#release-publishing)), and the CLI (`@galaxy-stack/orbit-cli`) and MCP server (`@galaxy-stack/orbit-mcp`) live in separate repositories:

- **Core**: `@galaxy-stack/orbit-core`, `@galaxy-stack/orbit-common`, `@galaxy-stack/orbit-config`, `@galaxy-stack/orbit-validation`, `@galaxy-stack/orbit-platform-bun`, `@galaxy-stack/orbit-mapped-types`, `@galaxy-stack/orbit-cqrs`
- **Database & messaging**: `@galaxy-stack/orbit-database`, `@galaxy-stack/orbit-cache`, `@galaxy-stack/orbit-event-bus`, `@galaxy-stack/orbit-queue`, `@galaxy-stack/orbit-sse`, `@galaxy-stack/orbit-http-client`, `@galaxy-stack/orbit-i18n`, `@galaxy-stack/orbit-file-storage`
- **Microservices**: `@galaxy-stack/orbit-microservices` + `tcp`, `redis`, `nats`, `rmq`, `kafka`, `grpc`
- **GraphQL & WebSocket**: `@galaxy-stack/orbit-graphql`, `@galaxy-stack/orbit-graphql-federation`, `@galaxy-stack/orbit-websockets`
- **Security**: `@galaxy-stack/orbit-auth`, `@galaxy-stack/orbit-security`, `@galaxy-stack/orbit-throttler`
- **Observability**: `@galaxy-stack/orbit-observability`, `@galaxy-stack/orbit-telemetry`, `@galaxy-stack/orbit-logger`, `@galaxy-stack/orbit-terminus`
- **Tooling**: `@galaxy-stack/orbit-schedule`, `@galaxy-stack/orbit-swagger`, `@galaxy-stack/orbit-docs`, `@galaxy-stack/orbit-devtools`, `@galaxy-stack/orbit-runtime`, `@galaxy-stack/orbit-compression`, `@galaxy-stack/orbit-testing`

See [Architecture & Status](/guide/architecture) for versions and known limitations.
