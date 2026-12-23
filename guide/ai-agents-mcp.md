# MCP & Skills for AI Agents

Orbit ships a **stdio MCP server** (`@galaxy-stack/orbit-mcp`) and a portable **skill file** so AI coding agents (Claude, Cursor, Codex, Copilot Workspace…) can work directly with Orbit codebases: look up the real framework surface, fetch verified wiring recipes, scaffold modules, and audit code for security issues.

## Package

```bash
# run without installing
npx -y @galaxy-stack/orbit-mcp
# or
bunx @galaxy-stack/orbit-mcp

# or install globally
bun add -g @galaxy-stack/orbit-mcp
```

The server has **zero runtime dependencies**, runs under Bun or Node ≥ 18, and speaks MCP `2025-03-26` over stdio (newline-delimited JSON-RPC 2.0). On Node 18–22 the entry point is detected by comparing `process.argv[1]` with the module path (`import.meta.main` is only guaranteed on Bun and Node ≥ 24.2). **There is no hosted HTTP endpoint** — it is a local stdio process. A `.mcpb` bundle (`orbit-mcp.mcpb`) and a Smithery listing are also published. The current line is **0.4.5**; its API surface is generated from 12 published packages (`orbit-core` 0.4.1, `orbit-common` 0.3.0, `orbit-database` 0.1.14, `orbit-security` 0.1.12, `orbit-throttler` 0.2.0, `orbit-graphql` 0.1.18, `orbit-validation` 0.2.0, `orbit-microservices` 0.1.12, `orbit-swagger` 0.2.0, `orbit-cqrs` 0.2.1, `orbit-compression` 0.2.1, `orbit-mapped-types` 0.2.1 — 60,359 chars / 709 symbols) and the companion skill is v1.6.0.

## Connect your AI agent

### Claude Desktop

Add to `claude_desktop_config.json`:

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

### Cursor / Windsurf

Add to `.cursor/mcp.json` (or the corresponding MCP config):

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

### Codex CLI

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.orbit]
command = "npx"
args = ["-y", "@galaxy-stack/orbit-mcp"]
```

`bunx @galaxy-stack/orbit-mcp` works in place of `npx -y @galaxy-stack/orbit-mcp`. From a git checkout run `bun run src/server.ts` (no build step) or `bun run build` first, then `node dist/cli.js` — `dist/` is a build artifact and is not committed, while the npm tarball and the `orbit-mcp.mcpb` bundle ship the built `dist/cli.js`.

## Tools

| Tool | Purpose |
|---|---|
| `orbit_knowledge_topics` | List knowledge topics with summaries |
| `orbit_knowledge_read` | Read `{ id }`, `{ id, section }`, `{ section }` alias, or `{ symbol }` for one export's package and declaration |
| `orbit_recipe` | Return one verified wiring recipe for a task: `throttle-per-route`, `rate-limit`, `security-baseline`, `csrf`, `database-wiring`, `migrations`, `middleware`, `cors`, `filters`, `guards`, `zod-validation`, `e2e-test`, `versioning` / `api-versioning`, `cqrs` / `saga` / `sagas`, `compression` / `streaming-compression`, `mapped-types` / `dto-mapping`, `graphql`, `microservices` |
| `orbit_environment` | Compare installed `@galaxy-stack/orbit-*` versions with the versions the knowledge base was generated from — names the exact version delta on one line |
| `orbit_scaffold_module` | Generate a feature module (module, controller with Zod validation, service, optional `bun:test` service + controller test files — the controller test includes a Zod-schema rejection case) |
| `orbit_scaffold_graphql` | Generate a GraphQL resolver, object/input types and module wiring with security limits and guard wiring notes (optional DataLoader wiring) |
| `orbit_security_review` | Run a static checklist against pasted source: missing validation, guards, rate limits, GraphQL limits, hardcoded secrets, unsanitized HTML, GraphQL mutation/subscription without auth, and more (recognizes `sanitizeHtml`/`stripHtml`/`escapeHtml`/`SanitizationPipe`/`XssPipe`; a GraphQL-only review skips header-security findings) |

Knowledge topics include the generated API surface of the 12 indexed packages (signatures, interface members, class methods) — plus pattern topics (`module-pattern`, `controller-pattern`, `di-pattern`, `graphql-pattern`, `validation-pattern`, `testing-pattern`, `microservices-pattern`, `database-pattern`, `versioning-pattern`, `cqrs-pattern`, `compression-pattern`, `mapped-types-pattern`), `package-map`, `recipes`, `pitfalls`, `absent` (names that do not exist) and `security-checklist`. Each topic is also exposed as a resource `orbit://knowledge/<id>`.

`orbit_scaffold_module` produces a starting shape only — it wires no database. For a real database use `orbit_recipe({ task: "database-wiring" })` or `"migrations"`.

::: info Version-qualified knowledge
The MCP knowledge surface is generated from the published packages (e.g. `orbit-core 0.4.1`, `orbit-graphql 0.1.18`, `orbit-throttler 0.2.0`, `orbit-cqrs 0.2.1`, `orbit-compression 0.2.1`, `orbit-mapped-types 0.2.1`), so it reports version-specific behaviour — for example `@Catch` metadata being ignored on ≤ 0.2.4 and matched via `instanceof` from 0.3.0, `@UseGuards()` on GraphQL resolvers running from `orbit-graphql` 0.1.17 (metadata only on 0.1.16 and earlier), dynamic-module dedupe + `@InjectRepository()` constructor DI fixed in `orbit-core 0.3.2` / `orbit-database 0.1.13`, opt-in `strictModuleBoundaries` from `orbit-core 0.3.2`, opt-in API versioning (`enableVersioning` / `@Version` / `VersioningType`) from `orbit-core` 0.3.2, CQRS sagas (`@Saga()` + `ofType()`) from `orbit-cqrs` 0.2.0, streaming compression (`stream: true`) from `orbit-compression` 0.2.0, and variadic `IntersectionType` from `orbit-mapped-types` 0.2.0. Completion features carry explicit floors: global prefix (`app.setGlobalPrefix()`), host-based routing (`@Controller({ host })` / `@Get({ path, host })` / `@HostParam`), circular DI (`forwardRef`), module re-exports, property injection and the DI helpers `app.get(token)` / `app.resolve()` / `app.getHttpServer()` require **`orbit-core` 0.4.1+**; parameter decorator shorthand, schema metadata and the new exceptions/`HttpStatus` require **`orbit-common` 0.3.0+** (re-exported by core 0.4.1+); throttler blocking, IPv6 subnet grouping and array/async options require **`orbit-throttler` 0.2.0+**. `app.get(token)` is the NestJS-style DI helper — it is **not** route registration (`app.get(route, handler)` does not exist; register routes with controllers), and `forwardRef` should be imported from `@galaxy-stack/orbit-core` (also exported by `orbit-common`). The initial completion publish `orbit-core` 0.4.0 declared `RequestMethod` and `isAppEnhancerToken` in its `.d.ts` but dropped their runtime re-exports from the externalized bundle — fixed in 0.4.1 (both are also exported by `orbit-common` at every version, and `MiddlewareConsumer`/`NestModule` are type-only), so pin `0.4.1+` when you use the value exports. Call `orbit_environment` to see whether your install differs from the indexed versions.
:::

## Prompts

The server exposes ready-made prompts:

- `build_orbit_feature` — design and implement a feature module end-to-end (arguments: `feature`, optional `storage`)
- `harden_graphql_api` — audit and harden a GraphQL API (introspection, depth limits, auth)
- `migrate_from_nestjs` — map NestJS decorators/concepts to Orbit and plan the migration (argument: `nest_code`)

`prompts/get` with a missing required argument returns JSON-RPC error `-32602` with the missing names (same for `resources/read` on an unknown URI and `prompts/get` on an unknown prompt).

## Install the skill for AI agents

The skill file teaches the agent the framework conventions (use Bun instead of Node, module structure, security baseline, names that do not exist…). Two options:

### Option 1 — Copy the skill file

```bash
# From the installed package (in orbit-mcp)
cp node_modules/@galaxy-stack/orbit-mcp/skills/orbit-framework/SKILL.md ~/.claude/skills/orbit-framework/

# Or clone the MCP repo
git clone https://github.com/galaxy-orbit/orbit-mcp.git
cp orbit-mcp/skills/orbit-framework/SKILL.md ~/.claude/skills/orbit-framework/
```

For Cursor copy into `.cursor/skills/`; for Codex into `~/.codex/skills/`. The same skill is published on [Smithery](https://smithery.ai/skills/galaxy-stack/orbit-framework) as `galaxy-stack/orbit-framework`.

## Verify the connection

Restart your agent and ask:

```
List the Orbit framework knowledge topics
```

The agent calls `orbit_knowledge_topics` and returns the topic list — confirming the MCP server is connected. If you want to confirm the versions match your install, call `orbit_environment`.

## Troubleshooting

**`npx` cannot find the package:** check that you are logged in to npm, or use `bunx @galaxy-stack/orbit-mcp`.

**Tools do not appear in the agent:** make sure the JSON is in the config file that specific agent reads, and restart the agent after editing.

**stdio errors on Windows:** use `cmd /c npx -y @galaxy-stack/orbit-mcp` as the command.

See also: [@galaxy-stack/orbit-mcp](/packages/mcp).
