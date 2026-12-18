# Migrating from NestJS

Orbit provides a migration tool to help you transition from NestJS projects.

## Automatic Migration

### Analyze Your Project

First, analyze your project for compatibility:

```bash
orbit migrate analyze ./my-nestjs-app
```

This will show:
- NestJS dependencies and their Orbit equivalents
- TypeScript files that need updating
- Items requiring manual review

### Run Migration

Migrate your project:

```bash
# Preview changes (dry run)
orbit migrate ./my-nestjs-app --dry-run

# Apply changes
orbit migrate ./my-nestjs-app
```

The migration tool will:
- Update import statements from `@nestjs/*` to `@galaxy-stack/orbit-*` (`@nestjs/common` maps to core + common)
- Rewrite `NestFactory.create` to `OrbitFactory.create` (renaming the import and stripping the generic type argument); `NestFactory.createMicroservice` / `createApplicationContext` are reported with their real replacement (`MicroserviceFactory.create`, or `OrbitFactory.create` + `app.close()`)
- Rewrite `bcrypt.hash`/`bcrypt.compare` to `Bun.password.hash`/`Bun.password.verify` and `AuthGuard('jwt')` to the DI-provided `JwtAuthGuard` from `@galaxy-stack/orbit-auth`
- Update `package.json` dependencies (adds `@galaxy-stack/orbit-*` + `reflect-metadata`, drops `@nestjs/cli`/`@nestjs/schematics`, swaps `@nestjs/testing` for `@galaxy-stack/orbit-testing`) and `src/main.ts`
- Back up modified files to `<file>.bak` (disable with `--skip-backup`)

It does **not** rewrite modules, controllers, DTOs or database code, and there is no `--skip-git` option. Run `orbit migrate analyze ./my-nestjs-app` first.

### Update Imports Only

If you prefer to update only imports:

```bash
orbit migrate imports ./my-nestjs-app
```

## Import Mappings

| NestJS | Orbit |
|--------|-----------|
| `@nestjs/common` | `@galaxy-stack/orbit-common` |
| `@nestjs/core` | `@galaxy-stack/orbit-core` |
| `@nestjs/config` | `@galaxy-stack/orbit-config` |
| `@nestjs/graphql` | `@galaxy-stack/orbit-graphql` |
| `@nestjs/microservices` | `@galaxy-stack/orbit-microservices` |
| `@nestjs/websockets` | `@galaxy-stack/orbit-websockets` |
| `@nestjs/schedule` | `@galaxy-stack/orbit-schedule` |
| `@nestjs/terminus` | `@galaxy-stack/orbit-terminus` |
| `@nestjs/throttler` | `@galaxy-stack/orbit-throttler` |
| `@nestjs/jwt` | `@galaxy-stack/orbit-auth` |
| `@nestjs/passport` | `@galaxy-stack/orbit-auth` |
| `@nestjs/cache-manager` | `@galaxy-stack/orbit-cache` |
| `@nestjs/swagger` | `@galaxy-stack/orbit-swagger` (mapped-type helpers `PartialType`/`PickType`/`OmitType`/`IntersectionType` → `@galaxy-stack/orbit-mapped-types`) |
| `@nestjs/cqrs` | `@galaxy-stack/orbit-cqrs` |
| `@nestjs/mapped-types` | `@galaxy-stack/orbit-mapped-types` |
| `@nestjs/testing` | `@galaxy-stack/orbit-testing` |
| `@nestjs/platform-express` | `@galaxy-stack/orbit-platform-bun` |
| `@nestjs/platform-fastify` | `@galaxy-stack/orbit-platform-bun` |

## Manual Migrations

### Database (TypeORM → Drizzle)

Orbit uses Drizzle ORM instead of TypeORM:

```typescript
// Before (TypeORM)
import { Entity, Column, PrimaryGeneratedColumn } from 'typeorm';

@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;
}

// After (Drizzle + orbit-database entity)
import { Entity, Column, PrimaryGeneratedColumn } from '@galaxy-stack/orbit-database';

@Entity('users')
export class User {
  @PrimaryGeneratedColumn('increment')
  id!: number;

  @Column()
  name!: string;
}
```

Repository pattern:

```typescript
// Before (TypeORM)
@InjectRepository(User)
private userRepository: Repository<User>

// After (Orbit)
import { InjectRepository, Repository } from '@galaxy-stack/orbit-database';

constructor(@InjectRepository(User) private userRepository: Repository<User>) {}

async findAll() {
  return this.userRepository.findAll();
}
```

The Orbit `@InjectRepository(User)` is a **constructor parameter** decorator: it writes the `REPOSITORY_User` DI token that `DatabaseModule.forFeature([User], tableMap)` provides, so the NestJS constructor shape keeps working after import rewriting. Equivalent alternatives are `@Inject('REPOSITORY_User')` or injecting `DATA_SOURCE` and calling `dataSource.getRepository(User)`. Property-decorated `@InjectRepository` only records `REPOSITORY_METADATA` for reflection; use `@Inject(getRepositoryToken(Entity))` for manual property wiring.

### Authentication (Passport → @galaxy-stack/orbit-auth)

```typescript
// Before (Passport)
@UseGuards(AuthGuard('jwt'))

// After — JwtAuthGuard reads the JWT configured in AuthModule.forRoot
import { UseGuards } from '@galaxy-stack/orbit-core';
import { JwtAuthGuard } from '@galaxy-stack/orbit-auth';

@UseGuards(JwtAuthGuard)
```

`AuthGuard` and `JwtAuthGuard` are both provided and exported by `AuthModule.forRoot({ jwt: { secret }, guard: { extractToken?, validateUser? } })`. `JwtAuthGuard` is constructible standalone (`new JwtAuthGuard({ secret })`). The migration tool rewrites `AuthGuard('jwt')` to the DI-provided `JwtAuthGuard` (renaming an unused `AuthGuard` import) and warns you to configure `AuthModule.forRoot`; `JwtAuthGuard` throws `UnauthorizedException`/`ForbiddenException`, which the core pipeline maps to 401/403 without a filter. Non-JWT strategies warn that a custom guard is required.

JWT service:

```typescript
// Before
import { JwtService } from '@nestjs/jwt';

// After
import { JwtService } from '@galaxy-stack/orbit-auth';
```

### Password Hashing (bcrypt → Bun.password)

```typescript
// Before
import * as bcrypt from 'bcrypt';
const hash = await bcrypt.hash(password, 10);
const isValid = await bcrypt.compare(password, hash);

// After (native Bun)
const hash = await Bun.password.hash(password);
const isValid = await Bun.password.verify(password, hash);
```

### Validation (class-validator → Zod)

```typescript
// Before
import { IsEmail, MinLength } from 'class-validator';

class CreateUserDto {
  @IsEmail()
  email: string;

  @MinLength(8)
  password: string;
}

// After
import { z } from 'zod';

const CreateUserSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

type CreateUserDto = z.infer<typeof CreateUserSchema>;
```

### CQRS (NestJS sagas → @galaxy-stack/orbit-cqrs)

Orbit CQRS 0.2.0 includes sagas and the RxJS event stream, so NestJS CQRS code keeps its shape:

```typescript
// Before (NestJS)
import { Injectable } from '@nestjs/common';
import { Saga, ofType, IEvent } from '@nestjs/cqrs';
import { Observable, map } from 'rxjs';

@Injectable()
export class OrderSaga {
  @Saga()
  orderCreated = (events$: Observable<IEvent>) =>
    events$.pipe(ofType(OrderCreated), map((e) => new RequestApproval(e.orderId)));
}

// After (Orbit) — same decorator and operator
import { Injectable } from '@galaxy-stack/orbit-core';
import { Saga, ofType, type IEvent } from '@galaxy-stack/orbit-cqrs';
import { Observable, map } from 'rxjs';
```

Changes to apply:

- Register the saga class as a provider in the module that imports `CqrsModule.forRoot()` (or pass it in `CqrsModule.forRoot({ sagas: [...] })`); it must be a singleton (default scope) — request/transient hosts throw `UnsupportedSagaScopeException`.
- `CommandBus.execute()` / `QueryBus.execute()` return a `Promise` — add `await`.
- `EventBus` is still awaitable (`await eventBus.publish(event)`) and also an RxJS `Observable<IEvent>`; `publish()` awaits `@EventsHandler` handlers before resolving, while commands emitted by sagas run asynchronously.
- `UnhandledExceptionBus` listeners receive the `Error` itself (no `{ cause, exception }` wrapper); without listeners, saga/command errors are logged and `publish()` still rejects for handler failures.
- `rxjs ^7.8.2` is installed as a direct dependency of `@galaxy-stack/orbit-cqrs`.

### Bootstrap

```typescript
// Before
import { NestFactory } from '@nestjs/core';
import { NestExpressApplication } from '@nestjs/platform-express';

const app = await NestFactory.create<NestExpressApplication>(AppModule);

// After
import { BunFactory } from '@galaxy-stack/orbit-core';

const app = await BunFactory.create(AppModule);
```

## Post-Migration Steps

1. Install dependencies:
   ```bash
   bun install
   ```

2. Update TypeScript config if needed:
   ```json
   {
     "compilerOptions": {
       "target": "ESNext",
       "module": "ESNext",
       "moduleResolution": "bundler",
       "experimentalDecorators": true,
       "emitDecoratorMetadata": true
     }
   }
   ```

3. Start development server:
   ```bash
   bun run dev
   ```

4. Run tests:
   ```bash
   bun test
   ```

## Compatibility Notes

### Fully Compatible
- Module system (`@Module`)
- Controllers and routing
- Dependency injection
- Guards, Pipes, Interceptors
- Exception filters
- CQRS (`@CommandHandler`, `@QueryHandler`, `@EventsHandler`, `@Saga()` + `ofType()`, buses, `EventPublisher`/`AggregateRoot`)
- GraphQL resolvers
- Microservices are not wired into the `OrbitFactory` HTTP app — use `MicroserviceFactory.create()` from `@galaxy-stack/orbit-microservices`, and `WebSocketsModule`, `ScheduleModule`, `TerminusModule` directly

### Requires Manual Update
- TypeORM/Mongoose → Drizzle
- Passport strategies → Orbit guards
- bcrypt → Bun.password
- class-validator → Zod
- Platform-specific features

### Not Supported
- Nest CLI schematics (use `orbit generate` from the Bun-only Orbit CLI)
- Nest DevTools (use `@galaxy-stack/orbit-devtools`)
- Module encapsulation is opt-in (`strictModuleBoundaries: true` validates imports/exports at bootstrap; the default keeps one shared container). API versioning is supported (`app.enableVersioning()` + `@Controller({ version })`/`@Version()`, NestJS semantics); only `setGlobalPrefix()` and host-based route filtering are absent — see [API Versioning](/guide/versioning#nestjs-differences)