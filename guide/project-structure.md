# Project Structure

A typical Orbit project follows a modular structure similar to NestJS. `orbit new my-app` generates the skeleton below (see [Quick Start](/guide/quick-start)).

## Basic Structure

```text
my-app/
├── src/
│   ├── main.ts              # Application entry point
│   ├── app.module.ts        # Root module
│   ├── app.controller.ts    # Root controller (api template)
│   ├── app.service.ts       # Root service
│   ├── app.resolver.ts      # Root resolver (graphql template)
│   ├── app.handler.ts       # Message handler (microservice template)
│   └── users/
│       ├── user.module.ts
│       ├── user.controller.ts
│       ├── user.service.ts
│       └── dto/
│           └── create-user.dto.ts
├── test/
│   └── app.e2e.test.ts      # E2E tests with @galaxy-stack/orbit-testing
├── .gitignore
├── package.json
├── tsconfig.json
└── bun.lock
```

`orbit generate` creates each component in its own folder (`src/<name>/<name>.<schematic>.ts`) unless `--flat` is passed; resource schematics write multiple files. See [Orbit CLI](/ecosystem/cli).

## Entry Point

```typescript
// src/main.ts
import 'reflect-metadata';
import { OrbitFactory } from '@galaxy-stack/orbit-core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await OrbitFactory.create(AppModule, {
    port: Number(process.env.PORT ?? 3000),
    logger: true,
  });
  await app.listen();
}

bootstrap().catch(console.error);
```

`BunFactory` is an alias of `OrbitFactory`. For the GraphQL template, `main.ts` resolves `GraphQLHandler` from the container and forwards `/graphql` requests because `GraphQLModule` does not mount HTTP itself; for microservices, `main.ts` creates the TCP server through `MicroserviceFactory`.

## Root Module

```typescript
// src/app.module.ts
import { Module } from '@galaxy-stack/orbit-core';
import { UsersModule } from './modules/users/users.module';
import { PostsModule } from './modules/posts/posts.module';

@Module({
  imports: [UsersModule, PostsModule],
})
export class AppModule {}
```

## Feature Module

```typescript
// src/modules/users/users.module.ts
import { Module } from '@galaxy-stack/orbit-core';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';

@Module({
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

## Conventions

- **One module per feature** — keep related controllers/providers together.
- **Shared modules** — mark cross-cutting modules `@Global()` or `{ global: true }` so their providers are registered globally (`exports` is metadata; the container is shared by default, and `strictModuleBoundaries: true` validates imports/exports at bootstrap).
- **DTOs** — use Zod schemas / `createZodDto` (optionally derived with `@galaxy-stack/orbit-mapped-types`) for input validation.
- **Separation of concerns** — controllers handle HTTP, services hold business logic, repositories/data-source handle persistence.
- **Pipeline** — put cross-cutting guards/pipes/interceptors/filters in `src/common/` and register global ones with `APP_*` providers (collectable from any module) or `app.useGlobal*()`.

## Recommended scripts

```json
{
  "scripts": {
    "dev": "bun run --watch src/main.ts",
    "start": "bun run src/main.ts",
    "build": "bun build src/main.ts --outdir dist --target bun",
    "test": "bun test"
  }
}
```

TypeScript config should enable `experimentalDecorators` and `emitDecoratorMetadata` (the generated `tsconfig.json` already does).
