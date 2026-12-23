# @galaxy-stack/orbit-mcp

Model Context Protocol server that gives AI coding agents first-class knowledge of Orbit: framework patterns, verified recipes, code scaffolding and security review — through the [Model Context Protocol](https://modelcontextprotocol.io).

[![npm version](https://img.shields.io/npm/v/@galaxy-stack/orbit-mcp.svg)](https://www.npmjs.com/package/@galaxy-stack/orbit-mcp)

## What it provides

| Capability | Tools / Resources | Purpose |
|---|---|---|
| Knowledge | `orbit_knowledge_topics`, `orbit_knowledge_read`, `orbit://knowledge/*` | Generated export surface of the **12 indexed packages** — `orbit-core` 0.4.1, `orbit-common` 0.3.0, `orbit-database` 0.1.14, `orbit-security` 0.1.12, `orbit-throttler` 0.2.0, `orbit-graphql` 0.1.18, `orbit-validation` 0.2.0, `orbit-microservices` 0.1.12, `orbit-swagger` 0.2.0, `orbit-cqrs` 0.2.1, `orbit-compression` 0.2.1 and `orbit-mapped-types` 0.2.1 (signatures, interface members, class methods) — plus pattern topics (`module-pattern`, `controller-pattern`, `di-pattern`, `graphql-pattern`, `validation-pattern`, `testing-pattern`, `microservices-pattern`, `versioning-pattern`, `cqrs-pattern`, `compression-pattern`, `mapped-types-pattern`, `database-pattern`), `package-map`, measured `pitfalls`, `absent` (names that do not exist), `security-checklist` and `recipes` |
| Recipes | `orbit_recipe` | One verified wiring recipe per task (throttle-per-route, rate-limit, database-wiring, migrations, security-baseline, filters, middleware, versioning/api-versioning, cqrs/saga/sagas, compression/streaming-compression, mapped-types/dto-mapping, graphql, microservices, …) |
| Environment | `orbit_environment` | Installed `@galaxy-stack` versions next to the versions the surface was generated from — names the exact version delta on one line |
| Scaffolding | `orbit_scaffold_module`, `orbit_scaffold_graphql` | Generate complete feature modules with validation, guards, and tests (module: service + controller tests including a Zod-schema rejection case; GraphQL: `@ObjectType`/`@InputType`, resolver, loader and guard wiring notes) |
| Security review | `orbit_security_review` | Static checklist against pasted code — missing validation, guards, rate limits, GraphQL limits, hardcoded secrets, unsanitized HTML, GraphQL mutation/subscription without auth (recognizes `sanitizeHtml`/`stripHtml`/`escapeHtml`/`SanitizationPipe`/`XssPipe`; GraphQL-only review skips header-security findings) |
| Prompts | `build_orbit_feature`, `harden_graphql_api`, `migrate_from_nestjs` | Ready-made task prompts for agents |

## Install

```bash
bun add -g @galaxy-stack/orbit-mcp
# or run without installing:
npx -y @galaxy-stack/orbit-mcp
bunx @galaxy-stack/orbit-mcp
```

The server has zero runtime dependencies and runs under Bun or Node ≥ 18 (on Node 18–22 the entry point is detected by comparing `process.argv[1]` with the module path, because `import.meta.main` is only guaranteed on Bun and Node ≥ 24.2). It lives in its own repository, [`galaxy-orbit/orbit-mcp`](https://github.com/galaxy-orbit/orbit-mcp), and is published from its changeset-driven `.github/workflows/publish.yml` (OIDC trusted publishing, rebuilding the `.mcpb` bundle before publish); the current line is **0.4.5** (the 12-package API surface — 60,359 chars / 709 symbols — and the companion skill v1.6.0 are generated from the published 0.4.1 / 0.3.0 / 0.1.14 / 0.2.0 / 0.2.1 wave).

## Connect to your AI agent

```json
{
  "mcpServers": {
    "orbit": {
      "command": "npx",
      "args": ["-y", "@galaxy-stack/orbit-mcp"]
    }
  }
}
```

`bunx @galaxy-stack/orbit-mcp` works too. This is a **stdio** server — there is no hosted HTTP endpoint (the Smithery listing configures the same stdio command). From a git checkout run `bun run src/server.ts` (no build step) or `bun run build` then `node dist/cli.js` — `dist/` is a build artifact and is not committed, while the npm tarball and the `orbit-mcp.mcpb` bundle ship a built `dist/cli.js`. The package publishes `LICENSE`, `README.md`, `skills/` and `dist/`.

## Companion skill

`skills/orbit-framework/SKILL.md` (shipped in the package, v1.6.0) is a portable skill definition covering the same guidance for agents that prefer skills over MCP — including opt-in API versioning, global prefix, host-based routing, circular DI/`forwardRef`, module re-exports, parameter decorator shorthand, CQRS `@Saga()` + `ofType()`, streaming compression, `strictModuleBoundaries` and mapped DTO types. Copy it into your agent's skills directory, or use the [Smithery listing](https://smithery.ai/skills/galaxy-stack/orbit-framework) (`galaxy-stack/orbit-framework`).

## Protocol

Implements MCP `2025-03-26` over stdio (newline-delimited JSON-RPC 2.0): `initialize`, `ping`, `tools/list`, `tools/call`, `resources/list`, `resources/read`, `prompts/list`, `prompts/get`.

Resources are exposed as `orbit://knowledge/<id>`; prompts are `build_orbit_feature` (arguments `feature`, optional `storage`), `harden_graphql_api` and `migrate_from_nestjs` (argument `nest_code`). `prompts/get` with a missing required argument returns JSON-RPC error `-32602` naming the missing arguments; unknown resource URIs and prompt names also return `-32602`.

::: info Version-qualified knowledge
The knowledge surface is generated from the published packages (e.g. `orbit-core@0.4.1`, `orbit-graphql@0.1.18`, `orbit-throttler@0.2.0`, `orbit-cqrs@0.2.1`, `orbit-compression@0.2.1`, `orbit-mapped-types@0.2.1`), so it reports published-version behaviour — for example `@Catch` metadata being ignored on ≤ 0.2.4 and matched via `instanceof` from 0.3.0, GraphQL resolver `@UseGuards()` running from `orbit-graphql` 0.1.17 (metadata only on 0.1.16 and earlier), opt-in API versioning from `orbit-core` 0.3.2, CQRS sagas (`@Saga()` + `ofType()`) from `orbit-cqrs` 0.2.0, streaming compression (`stream: true`) from `orbit-compression` 0.2.0, and variadic `IntersectionType` from `orbit-mapped-types` 0.2.0. Completion features are qualified with floors: `orbit-core 0.4.1+` for global prefix, host-based routing, circular DI/`forwardRef`, module re-exports, property injection and the DI helpers `app.get(token)`/`app.resolve()`/`app.getHttpServer()` (a DI helper, **not** `app.get(route, handler)`); `orbit-common 0.3.0+` for parameter decorator shorthand, schema metadata and new exceptions/`HttpStatus`; `orbit-throttler 0.2.0+` for blocking, IPv6 subnet grouping and array/async options. The initial `orbit-core` 0.4.0 publish dropped the runtime re-exports `RequestMethod`/`isAppEnhancerToken` (declared in `.d.ts` only); fixed in 0.4.1, and both are also exported by `orbit-common` (type-only `MiddlewareConsumer`/`NestModule` are not runtime values). The `absent` topic scopes the old setGlobalPrefix/host gaps to `orbit-core` 0.3.2 and earlier and still marks `app.get(route, handler)` as absent (the DI helpers exist from 0.4.1+). Call `orbit_environment` to check your install against the indexed versions.
:::

See [MCP & Skills for AI Agents](/guide/ai-agents-mcp) for setup instructions per agent.
