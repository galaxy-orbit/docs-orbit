# @galaxy-stack/orbit-cli

Command-line tool for scaffolding, code generation, dev/build/test wrappers and NestJS migration.

## Installation

```bash
# Project-local
bun add -d @galaxy-stack/orbit-cli

# Or global
bun add -g @galaxy-stack/orbit-cli

# Run without installing
bunx @galaxy-stack/orbit-cli <command>
```

The CLI is **Bun-only** (it uses `Bun.spawn`, `Bun.Transpiler` and `fs/promises.exists`; Node is not a supported runtime for the CLI). The binary `orbit` is `./dist/index.js` with a `#!/usr/bin/env bun` shebang. The CLI lives in its own repository, [`galaxy-orbit/orbit-cli`](https://github.com/galaxy-orbit/orbit-cli), which publishes to npm from its changeset-driven `.github/workflows/publish.yml` (OIDC trusted publishing); the current line is **0.1.20** (`0.1.19` was the completion wave — migrate/analyze support, scaffold hints; `0.1.20` refreshed the offline fallbacks to `orbit-core ^0.4.1`, the re-export fix release).

## Commands

### Create New Project

```bash
orbit new my-app
orbit new my-app --template graphql
orbit new my-app --template microservice
orbit new my-app --directory ./apps/orders --skip-install
```

Options:

| Option | Description |
|---|---|
| `-d, --directory <directory>` | Destination directory (defaults to `<name>`) |
| `-t, --template <template>` | `api` (default) \| `graphql` \| `microservice` |
| `--skip-install` | Do not run `bun install` after scaffolding |

Generated layout (`api` template):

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

`graphql` writes `src/app.resolver.ts` instead of the controller/service pair; `microservice` writes `src/app.handler.ts` and `src/app.service.ts`. All templates write `package.json` scripts `dev` (`bun run --watch src/main.ts`), `start`, `build` (`bun build src/main.ts --outdir dist --target bun`), `test` (`bun test`), a `tsconfig.json` with decorators enabled, `.gitignore` and `README.md`. Dependency ranges are resolved from the registry (dist-tag `latest`) at scaffold time, with pinned offline fallbacks in `src/utils/orbit-versions.ts` (CLI 0.1.20: `@galaxy-stack/orbit-core ^0.4.1`, `@galaxy-stack/orbit-common ^0.3.0`, `@galaxy-stack/orbit-graphql ^0.1.18`, `@galaxy-stack/orbit-microservices ^0.1.12`, `@galaxy-stack/orbit-microservices-tcp ^0.1.11`). The generated `src/main.ts` includes commented opt-in hints for **API versioning** (`app.enableVersioning()` for URI versioning with the `v` prefix, plus a `VersioningType.HEADER` example) and **global prefix** (`app.setGlobalPrefix('api')` / `app.setGlobalPrefix('api', { exclude: ['health'] })`), and the generated `README.md` has `API Versioning` (`@Controller({ version: '1' })`, `@Version('1')`, `VersioningType` from `@galaxy-stack/orbit-core`) and `Global Prefix` sections; both features stay disabled by default.

There is no `--skip-git` option (no git repository is initialised).

### Generate Components

```bash
orbit generate controller users          # alias: co
orbit generate service users             # alias: s
orbit generate module users              # alias: mo
orbit generate guard auth                # alias: gu
orbit generate pipe validation           # alias: pi
orbit generate interceptor logging       # alias: in
orbit generate middleware logger         # alias: mi
orbit generate filter http-exception     # alias: f
orbit generate resource users            # alias: res
orbit generate resolver users            # alias: r
orbit generate graphql-resource users    # alias: gql
orbit generate handler notifications     # alias: h
orbit generate microservice-resource orders  # alias: ms
```

Aliases: `co`, `s`, `mo`, `gu`, `pi`, `in`, `mi`, `f`, `res`, `r`, `gql`, `h`, `ms`. The `generate` command itself has alias `g`.

Single-file schematics write `src/<kebab-name>/<kebab-name>.<schematic>.ts` plus `<kebab-name>.<schematic>.spec.ts` unless `--no-spec`. The `resolver` schematic emits `<name>.resolver.ts` **plus** `<name>.service.ts`, `<name>.entity.ts` and `<name>.input.ts` (the resolver template imports them, so generating it alone would not compile). Resource schematics write:

- `resource` — `<name>.controller.ts`, `<name>.service.ts`, `<name>.module.ts`, `<name>.dto.ts`
- `graphql-resource` — `<name>.resolver.ts`, `<name>.service.ts`, `<name>.entity.ts`, `<name>.input.ts`, `<name>.module.ts`
- `microservice-resource` — `<name>.handler.ts`, `<name>.service.ts`, `<name>.module.ts`, `<name>.client.ts`

The `filter` template wraps `catch(exception, context)` in `if (!(exception instanceof HttpException)) return undefined;` and returns a JSON `Response` — it is selective by `instanceof` regardless of whether the installed core honours `@Catch` metadata (≤ 0.2.4 ignored it; 0.3.0 matches it), and returning `undefined` lets the pipeline fall through. Generated `.spec.ts` files are minimal constructible tests (controller specs stub the service and resolver specs stub the injected service); the generated module is not imported by the specs.

Existing files are always skipped with `SKIP <path> (already exists)` and never overwritten. `--flat` applies to every schematic, including multi-file resources.

Options:

| Option | Description |
|---|---|
| `-p, --path <path>` | Target directory (default `src`) |
| `--flat` | Put files directly in `--path` instead of `<path>/<name>/` |
| `--no-spec` | Skip the generated `.spec.ts` |
| `-d, --dry-run` | Print planned files and module edits without writing |
| `--skip-import` | Do not edit the nearest module file |
| `-m, --module <module>` | Module file to update |

The generator auto-imports the new class into the nearest `*.module.ts` (or the file passed with `-m`; resources are added to the root module's `imports`). Generated imports follow the published package split: route decorators and pipes from `@galaxy-stack/orbit-core`, parameter/method decorators and `Catch` from `@galaxy-stack/orbit-common`, GraphQL decorators from `@galaxy-stack/orbit-graphql`, microservice decorators from `@galaxy-stack/orbit-microservices`.

### Dev Server

```bash
orbit dev
orbit dev --port 3000
orbit dev --entry src/main.ts
orbit dev --transpile
```

Runs `bun run --watch <entry>` with inherited stdio; `--port` sets `process.env.PORT`; `--transpile` transpiles the entry once with `Bun.Transpiler` and reports timing. There is no `--watch` flag — watch mode is the default. Alias: `d`.

### Build

```bash
orbit build
orbit build --minify
orbit build --entry src/main.ts --outdir dist
```

Runs `bun build <entry> --outdir <outdir> --target bun`. Options: `-e, --entry`, `-o, --outdir`, `--minify`. Alias: `b`.

### Test

```bash
orbit test
orbit test --watch
orbit test --coverage
orbit test --pattern user
```

Wraps `bun test` and exits with its status. Options: `-w, --watch`, `-c, --coverage`, `-p, --pattern <pattern>`. Alias: `t`.

### Migrate

```bash
orbit migrate [path]                 # full migration (--dry-run, --verbose, --skip-backup)
orbit migrate analyze [path]         # compatibility analysis
orbit migrate imports [path]         # rewrite imports only (--dry-run)
```

Rewrites `@nestjs/*` imports to `@galaxy-stack/orbit-*` (splitting `@nestjs/common` into core + common automatically — including API-versioning symbols `Version`/`VERSION_NEUTRAL`/`VersioningType`/`VersioningOptions` → core; `@nestjs/cqrs` → `@galaxy-stack/orbit-cqrs`; `@nestjs/mapped-types` → `@galaxy-stack/orbit-mapped-types`; Swagger's `PartialType`/`PickType`/`OmitType`/`IntersectionType` split out to `@galaxy-stack/orbit-mapped-types`), `NestFactory.create` to `OrbitFactory.create`, bcrypt to `Bun.password`, `AuthGuard('jwt')` to `JwtAuthGuard` from `@galaxy-stack/orbit-auth`, platform types to `OrbitApplication`, and updates `package.json` plus `src/main.ts`. Symbols with no Orbit counterpart (CQRS `Command`/`Query` classes, `AsyncContext`, `Publishable`, `WithAggregateRoot`, `InvalidEventsHandlerException`, `DeepPartialType`/`DeepPartial`, `getSchemaPath`, `ApiExtraModels`, mapped-types class-validator helpers, Swagger decorators `orbit-swagger` lacks) are dropped with a per-symbol warning and a comment at the import site instead of becoming runtime errors. NestJS APIs Orbit now supports are preserved untouched — `app.setGlobalPrefix(prefix, { exclude })`, host-based routing (`@Controller({ host })`, `@Get({ path, host })`, `@HostParam`), circular DI with `@Inject(forwardRef(() => X))` (constructor or property; `forwardRef` maps to `@galaxy-stack/orbit-core`) and parameter pipe shorthand (`@Body(pipe)`, `@Body({ pipes, schema })`, `@Query(pipe)`); `setGlobalPrefix` is no longer warned about. Throttler code is preserved (the import is rewritten) but genuine semantic gaps are warned in `migrate`/`analyze`: `ttl`/`blockDuration` milliseconds → seconds (including `N * 1000`), NestJS time helpers (`seconds()`/`minutes()`/… not exported), `generateKey` option/Nest-style override → `keyGenerator(context, suffix?)` (readable keys, not SHA-256), the `setHeaders` boolean option (Orbit always writes headers), `ThrottlerStorageService`/custom storage classes, and unsupported `@nestjs/throttler` exports (`InjectThrottlerOptions`, `InjectThrottlerStorage`, `throttlerMessage`, `getOptionsToken`, `getStorageToken`, `DEFAULT_SWEEP_INTERVAL`, type aliases). Supported throttler features (array form, `blockDuration`, `ipv6SubnetPrefix`, async `forRootAsync`, named tiers, function values, `getTracker`/`skipIf`/`ignoreUserAgents`) produce no warnings. `@nestjs/typeorm`, `@nestjs/mongoose` and `@nestjs/sequelize` are **not** rewritten — those dependencies stay in `package.json` and produce manual-review warnings; the `@InjectRepository` warning teaches `@galaxy-stack/orbit-database` 0.1.13+ constructor DI (`@InjectRepository(Entity)` + `DatabaseModule.forFeature([Entity], tableMap)` / `getRepositoryToken(Entity)`) and notes property decoration is metadata-only. `reflect-metadata` is added only when Nest dependencies were removed; a project with no NestJS dependencies is left untouched. It backs up changed files to `<file>.bak` unless `--skip-backup`, does not rewrite modules/controllers/DTOs/database code, and writes **no** migration guide file — per-file warnings are printed (with `--verbose` listing each file). Missing path or `package.json`/invalid `package.json` exits with status 1 (`analyze` does too). See [Orbit CLI](/ecosystem/cli#nestjs-migration-tool) for details.

### Info

```bash
orbit info    # alias: i
```

Prints the CLI version (read from `package.json` at runtime), Bun version, OS/architecture, template defaults and the command list.

## Programmatic Exports

The CLI entry point exports:

```typescript
export { CLI_VERSION, parseTemplate, showInfo, createProgram };
export type { ProjectTemplate } from './commands/new';
```

It is a Commander program (`createProgram().parse()` when run as main), not a `CLI` class. There is no `orbit.json` configuration file or `orbit generate --host`/`orbit dev --host` options.

## Requirements

- Bun only (the CLI and every scaffolded project target Bun; generated `tsconfig.json` enables `experimentalDecorators` and `emitDecoratorMetadata`).

See [Orbit CLI](/ecosystem/cli) for the full command reference.
