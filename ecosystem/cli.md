# Orbit CLI

The official command-line interface for Orbit: scaffolding, code generation, dev/build/test wrappers and a NestJS migration tool.

`@galaxy-stack/orbit-cli` is a **Bun-only** CLI — it uses `Bun.spawn`, `Bun.Transpiler` and `fs/promises.exists`; Node is not a supported runtime. The published binary is `./dist/index.js` with a `#!/usr/bin/env bun` shebang.

## Installation

```bash
# Project-local
bun add -d @galaxy-stack/orbit-cli

# Or global
bun add -g @galaxy-stack/orbit-cli

# Run without installing
bunx @galaxy-stack/orbit-cli <command>
# after a local install:
./node_modules/.bin/orbit <command>
```

## Quick Reference

| Command | Description |
|---------|-------------|
| `orbit new <name>` | Create a new project (`api`, `graphql`, `microservice` templates) |
| `orbit generate <schematic> <name>` | Generate a component |
| `orbit dev` | Start `bun run --watch` on the entry file |
| `orbit build` | Bundle with `bun build --target bun` |
| `orbit test` | Wrap `bun test` |
| `orbit migrate [path]` | Migrate a NestJS project (subcommands `analyze`, `imports`) |
| `orbit info` | Print CLI version, Bun version, OS/arch and defaults |

## Creating Projects

```bash
orbit new my-app
cd my-app
bun run dev
```

Options:

| Option | Description |
|---|---|
| `-d, --directory <directory>` | Destination directory (defaults to `<name>`) |
| `-t, --template <template>` | `api` (default) \| `graphql` \| `microservice`. Anything else exits non-zero before writing files. |
| `--skip-install` | Do not run `bun install` after scaffolding |

Alias: `orbit n`.

What each template writes:

- **api** — `src/main.ts`, `src/app.module.ts`, `src/app.controller.ts`, `src/app.service.ts`; `GET /` returns a JSON greeting.
- **graphql** — `src/main.ts`, `src/app.module.ts`, `src/app.resolver.ts`. The module builds a schema with `GraphQLModule.forRoot({ path: '/graphql', playground, introspection, security: { maxDepth: 10, maxComplexity: 1000, maxAliases: 30 }, resolvers: [AppResolver] })`; `main.ts` resolves `GraphQLHandler` from the container and forwards `/graphql` requests to it (GraphQLModule does not mount HTTP itself). Playground and introspection are disabled when `NODE_ENV=production`.
- **microservice** — `src/main.ts`, `src/app.module.ts`, `src/app.handler.ts`, `src/app.service.ts`. Imports `@galaxy-stack/orbit-microservices-tcp` for transport registration, creates a TCP server with `MicroserviceFactory.create({ transport: Transport.TCP, options })` and attaches `AppHandler`.

Every template also writes `package.json` (with scripts `dev`, `start`, `build`, `test`), `tsconfig.json` (decorators + `emitDecoratorMetadata`), `.gitignore` and `README.md`. Dependency ranges in generated `package.json` are resolved from the registry (dist-tag `latest`) at scaffold time, with pinned offline fallbacks in `src/utils/orbit-versions.ts` (CLI 0.1.20: `@galaxy-stack/orbit-core ^0.4.1`, `@galaxy-stack/orbit-common ^0.3.0`, `@galaxy-stack/orbit-graphql ^0.1.18`, `@galaxy-stack/orbit-microservices ^0.1.12`, `@galaxy-stack/orbit-microservices-tcp ^0.1.11`), so a scaffold never points at a stale literal. The generated `src/main.ts` includes commented opt-in hints for API versioning (`app.enableVersioning()`, URI versioning with the `v` prefix by default, plus a `VersioningType.HEADER` example) and global prefix (`app.setGlobalPrefix('api')`, `{ exclude: ['health'] }`), and the generated `README.md` has `API Versioning` and `Global Prefix` sections — both stay disabled by default.

Generated project layout (`api` template):

```text
my-app/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── app.controller.ts
│   └── app.service.ts
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md
```

## Code Generation

```bash
orbit g co user            # controller
orbit g s user             # service
orbit g mo user            # module
orbit g gu auth            # guard
orbit g pi validation      # pipe
orbit g in logging         # interceptor
orbit g mi cors            # middleware
orbit g f http-exception   # filter
orbit g res user           # REST resource
orbit g resolver user      # GraphQL resolver
orbit g graphql-resource user        # resolver + service + entity + input + module
orbit g handler user       # microservice handler
orbit g microservice-resource user   # handler + service + module + client
```

Each schematic is written as `src/<kebab-name>/<kebab-name>.<schematic>.ts` (with a `.spec.ts` partner unless `--no-spec`). The `resolver` schematic also writes `<name>.service.ts`, `<name>.entity.ts` and `<name>.input.ts` (they are imported by the resolver template). Resource schematics write multiple files:

- `resource` — `<name>.controller.ts`, `<name>.service.ts`, `<name>.module.ts`, `<name>.dto.ts`
- `graphql-resource` — `<name>.resolver.ts`, `<name>.service.ts`, `<name>.entity.ts`, `<name>.input.ts`, `<name>.module.ts`
- `microservice-resource` — `<name>.handler.ts`, `<name>.service.ts`, `<name>.module.ts`, `<name>.client.ts`

The `filter` template guards `catch()` with `instanceof HttpException` and returns `undefined` otherwise, so it is selective even if `@Catch` metadata is ignored by the installed core. Generated specs are minimal constructible tests (controller specs stub the service and resolver specs stub the injected service). Existing files are never overwritten — they are skipped with `SKIP <path> (already exists)`.

### Options

| Option | Description |
|---|---|
| `-p, --path <path>` | Target directory (default `src`) |
| `--flat` | Put files directly in `--path` instead of `<path>/<name>/` (applies to every schematic, including multi-file resources) |
| `--no-spec` | Skip the generated `.spec.ts` |
| `-d, --dry-run` | Print planned files and module edits without writing |
| `--skip-import` | Do not edit the nearest module file |
| `-m, --module <module>` | Module file to update |

The generator auto-imports the new class into the nearest `*.module.ts` (or the file passed with `-m`; resources are added to the root module's `imports`). Existing files are skipped, never overwritten. Generated code uses the published package split: route decorators and pipes from `@galaxy-stack/orbit-core`, parameter/method decorators and `Catch` from `@galaxy-stack/orbit-common`, GraphQL decorators from `@galaxy-stack/orbit-graphql`, microservice decorators from `@galaxy-stack/orbit-microservices`.

## Development Server

```bash
orbit dev
orbit dev --port 3000
orbit dev --entry src/main.ts
orbit dev --transpile     # transpile once with Bun.Transpiler and report timing
```

Runs `bun run --watch <entry>` with inherited stdio; `--port` sets `process.env.PORT`. There is no `--watch` flag — watch mode is the default. Alias: `orbit d`.

## Building

```bash
orbit build
orbit build --minify
orbit build --entry src/main.ts --outdir dist
```

Runs `bun build <entry> --outdir <outdir> --target bun` (`--minify` adds `--minify`). The target is fixed to Bun. Options: `-e, --entry`, `-o, --outdir`, `--minify`. Alias: `orbit b`.

## Testing

```bash
orbit test
orbit test --watch
orbit test --coverage
orbit test --pattern user
```

Wraps `bun test` and exits with its status. Options: `-w, --watch`, `-c, --coverage`, `-p, --pattern <pattern>`. Alias: `orbit t`.

## NestJS Migration Tool

The CLI includes a migration tool to help transition NestJS projects to Orbit.

### Analyze Project

```bash
orbit migrate analyze ./my-nestjs-app
```

Shows NestJS dependencies and their Orbit equivalents, files to process, items requiring manual review (TypeORM, Passport, bcrypt, …) and a compatibility summary.

### Full Migration

```bash
orbit migrate ./my-nestjs-app --dry-run      # preview, no writes or backups
orbit migrate ./my-nestjs-app                # apply
orbit migrate ./my-nestjs-app --skip-backup  # do not write *.bak files
orbit migrate ./my-nestjs-app --verbose
```

### Import-Only Migration

```bash
orbit migrate imports ./my-nestjs-app
orbit migrate imports ./my-nestjs-app --dry-run
```

### What Gets Migrated

The migration rewrites:

- `@nestjs/*` imports to `@galaxy-stack/orbit-*` (`@nestjs/common` splits into core + common; platform adapters map to `@galaxy-stack/orbit-platform-bun`; `@nestjs/testing` → `@galaxy-stack/orbit-testing`; `@nestjs/cqrs` → `@galaxy-stack/orbit-cqrs`; `@nestjs/mapped-types` → `@galaxy-stack/orbit-mapped-types`). Swagger's mapped-type helpers (`PartialType`, `PickType`, `OmitType`, `IntersectionType`) are split out of `@nestjs/swagger` into `@galaxy-stack/orbit-mapped-types`; namespace imports of `@nestjs/cqrs`, `@nestjs/mapped-types` or `@nestjs/swagger` are mapped with a warning that not every symbol exists in the Orbit package.
- **Symbols with no Orbit counterpart are reported, not silently dropped**: CQRS `Command`/`Query` classes (use plain classes implementing `ICommand`/`IQuery`), `AsyncContext`, `Publishable`, `WithAggregateRoot`, `InvalidEventsHandlerException` (Orbit exports singular `InvalidEventHandlerException`), `DeepPartialType`/`DeepPartial`, `getSchemaPath`, `ApiExtraModels` (pass `extraModels` to `SwaggerModule.createDocument`), mapped-types class-validator helpers, and Swagger decorators `orbit-swagger` does not export. Dropped symbols are listed in a comment at the import site and in the per-file warnings; `CqrsModuleOptions` is kept with a shape warning (Orbit accepts `{ handlers?, sagas?, global? }` only). `setGlobalPrefix(...)` is now **supported** by Orbit (`app.setGlobalPrefix(prefix, { exclude })`, NestJS composition order) and is left untouched rather than warned about — as are host-based routing (`@Controller({ host })`, `@Get({ path, host })`, `@HostParam`), circular DI with `@Inject(forwardRef(() => X))` (constructor or property) and parameter pipe shorthand (`@Body(pipe)`, `@Body({ pipes, schema })`, `@Query(pipe)`).
- `NestFactory.create` to `OrbitFactory.create` (renames the import, strips the generic type argument); `NestFactory.createMicroservice` and `createApplicationContext` are reported with the real replacement (`MicroserviceFactory.create`, or `OrbitFactory.create` + `app.close()`).
- `bcrypt.hash` / `bcrypt.compare` to `Bun.password.hash` / `Bun.password.verify`.
- `AuthGuard('jwt')` to the DI-provided `JwtAuthGuard` from `@galaxy-stack/orbit-auth` (renaming an unused `AuthGuard` import), warning to configure `AuthModule.forRoot({ jwt: { secret } })`; `JwtAuthGuard` reads `Authorization: Bearer <token>`, enforces `@Public()` / `@Roles()`, and its `UnauthorizedException` / `ForbiddenException` map to 401/403 through the core pipeline without a filter. Non-JWT strategies warn that a custom guard is required (there is no `LocalAuthGuard`).
- Platform types `NestExpressApplication` / `NestFastifyApplication` to `OrbitApplication`.
- `package.json` dependencies (adds `@galaxy-stack/orbit-*`, drops `@nestjs/cli` / `@nestjs/schematics`, swaps `@nestjs/testing` for `@galaxy-stack/orbit-testing`; adds `reflect-metadata ^0.2.2` only when Nest dependencies were removed; `@nestjs/typeorm` / `@nestjs/mongoose` / `@nestjs/sequelize` are kept and flagged for manual review; a project with no NestJS dependencies is left untouched) and `src/main.ts` bootstrap imports.
- Backs up modified files to `<file>.bak` unless `--skip-backup`; accepts relative or absolute paths.

`orbit migrate` does **not** rewrite modules, controllers, DTOs or database code, and it writes **no** migration guide file — it prints per-file warnings (add `--verbose` to list every file and change). `@nestjs/common` imports are split automatically: route/DI decorators (`Controller`, `Get`, `Module`, `Injectable`, `Inject`, `Optional`, `Scope`, ...) **and API-versioning symbols** (`Version`, `VERSION_NEUTRAL`, `VersioningType`, `VersioningOptions`; `Version`/`VERSION_NEUTRAL` also exist in `@galaxy-stack/orbit-common` but the versioning types are core-only) go to `@galaxy-stack/orbit-core`, while parameter/method decorators, enhancers, exceptions and `Catch` go to `@galaxy-stack/orbit-common`. The `@InjectRepository` warning teaches the real constructor-parameter DI (`@InjectRepository(Entity)` + `DatabaseModule.forFeature([Entity], tableMap)` / `getRepositoryToken(Entity)`, orbit-database 0.1.13+; property decoration is metadata-only), and `orbit migrate analyze` also flags `CqrsModule`, CQRS `Command`/`Query` classes, NestJS-only helpers and Swagger mapped-type helpers. `setGlobalPrefix` and the other newly supported NestJS APIs are no longer flagged. Throttler code is migrated untouched (the `@nestjs/throttler` import itself is rewritten to `@galaxy-stack/orbit-throttler`) but genuine semantic gaps produce warnings in `orbit migrate` and are summarized by `orbit migrate analyze`: `ttl`/`blockDuration` values in milliseconds (including `15 * 60 * 1000` arithmetic; Nest-origin files warn at ≥ 1000, already-migrated Orbit files only at multiples of 60000 so 60/300/3600 stay clean), imports of NestJS time helpers (`seconds()`/`minutes()`/`hours()`/`days()`/`weeks()` are not exported — use seconds directly), `generateKey` option or Nest-style guard override vs `keyGenerator(context, suffix?)` (Orbit keys are readable, not SHA-256-hashed), `setHeaders` (NestJS `boolean` option; Orbit always writes the headers), `ThrottlerStorageService` or custom `ThrottlerStorage`/`storage: new CustomX` (use `ThrottlerMemoryStorage`/`ThrottlerRedisStorage` or the Orbit storage contract), and `@nestjs/throttler` exports Orbit does not have (`InjectThrottlerOptions`, `InjectThrottlerStorage`, `throttlerMessage`, `getOptionsToken`, `getStorageToken`, `DEFAULT_SWEEP_INTERVAL`, some type aliases). Supported throttler features (array form, `blockDuration`, `ipv6SubnetPrefix`, async `forRootAsync`, named tiers, function values, `getTracker`/`skipIf`/`ignoreUserAgents`) produce no warnings.

### Items Requiring Manual Review

| Pattern | Recommended Action |
|---------|-------------------|
| TypeORM usage | Migrate to Drizzle ORM with `@galaxy-stack/orbit-database`; `@InjectRepository(Entity)` works as a constructor-parameter decorator (orbit-database 0.1.13+), so a TypeORM-style repository constructor keeps its shape — `getRepositoryToken(Entity)` / `REPOSITORY_<Entity>` are the manual alternatives |
| Mongoose usage | Migrate to Drizzle ORM |
| PassportStrategy | Use `@galaxy-stack/orbit-auth` guards instead |
| class-validator | Use Zod with `@galaxy-stack/orbit-validation` |
| Platform-specific types | Reviewed to `OrbitApplication` / `Bun.serve` usage |

### Post-Migration Steps

1. `bun install`
2. Ensure `tsconfig.json` enables `experimentalDecorators` and `emitDecoratorMetadata`
3. `bun run dev` (or `orbit dev`)
4. `bun test`

### Migration Examples

```typescript
// Before (NestJS)
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';

@Module({
  imports: [
    ConfigModule.forRoot(),
    TypeOrmModule.forRoot({...}),
  ],
})
export class AppModule {}

// After (Orbit)
import { Module } from '@galaxy-stack/orbit-core';
import { ConfigModule } from '@galaxy-stack/orbit-config';
import { DatabaseModule } from '@galaxy-stack/orbit-database';

@Module({
  imports: [
    ConfigModule.forRoot(),
    DatabaseModule.forRoot({...}),
  ],
})
export class AppModule {}
```

```typescript
// Before (NestJS + Passport)
import { UseGuards } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@UseGuards(AuthGuard('jwt'))
@Controller('users')
export class UsersController {}

// After (Orbit)
import { UseGuards } from '@galaxy-stack/orbit-core';
import { JwtAuthGuard } from '@galaxy-stack/orbit-auth';

@UseGuards(JwtAuthGuard)
@Controller('users')
export class UsersController {}
```

See the [Migration Guide](/guide/migration) for more detailed instructions and [@galaxy-stack/orbit-cli](/packages/cli) for the package reference.

## Release & requirements

`@galaxy-stack/orbit-cli` lives in its own repository, [`galaxy-orbit/orbit-cli`](https://github.com/galaxy-orbit/orbit-cli) (current line **0.1.20**): a push to `main` runs its `.github/workflows/publish.yml`, which versions the pending changeset (`bunx changeset version`), commits the bump back, and publishes with `bunx changeset publish` via npm OIDC trusted publishing (`id-token: write`, `NPM_CONFIG_PROVENANCE: true`) — no `NPM_TOKEN` is required. The monorepo `galaxy-orbit/packages` is the development workspace for the framework packages and is not the CLI publish source; see [Release & publishing](/guide/architecture#release-publishing) for the package release flow.

Bun only — the CLI and every scaffolded project target Bun. The benchmark suite lives in the [orbit-cli repository](https://github.com/galaxy-orbit/orbit-cli) (`benchmarks/`) and is not part of the published CLI package.
