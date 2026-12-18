# @galaxy-stack/orbit-database

Database integration with Drizzle ORM and Repository pattern.

## Installation

```bash
bun add @galaxy-stack/orbit-database drizzle-orm
```

## Supported Databases

| Database | Driver |
|----------|--------|
| PostgreSQL | `drizzle-orm/node-postgres` (`pg`, tested live) or `drizzle-orm/postgres-js` (fallback, untested) |
| MySQL | `drizzle-orm/mysql2` (`mysql2`, tested live; no `RETURNING`) |
| SQLite | `drizzle-orm/bun-sqlite` (Bun native SQLite, tested) |
| LibSQL | `drizzle-orm/libsql` (`@libsql/client`; local `file:` tested, remote/Turso untested) |
| MongoDB | Native `mongodb` driver — connection lifecycle only; no Drizzle repositories/raw SQL/transactions |

::: info Test coverage
Unit tests run the repository layer against in-memory SQLite (`bun:sqlite`); a live suite in `packages/database/src/datasource/datasource-live.test.ts` runs real round-trips against PostgreSQL (`pg`), MySQL (`mysql2`), LibSQL and MongoDB when `ORBIT_TEST_LIVE_DB=1` or the matching environment variable is set, and skips cleanly otherwise (SQLite/LibSQL local files always run). Verified against real local servers: **33 tests / 298 assertions** pass. See [Live integration tests](#live-integration-tests).
:::

## Setup

### PostgreSQL

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { DatabaseModule } from '@galaxy-stack/orbit-database';

@Module({
  imports: [
    DatabaseModule.forRoot({
      type: 'postgres',
      url: process.env.DATABASE_URL,
    }),
  ],
})
export class AppModule {}
```

### SQLite

```typescript
DatabaseModule.forRoot({
  type: 'sqlite',
  database: './data.db', // or ':memory:'
})
```

### MySQL

```typescript
DatabaseModule.forRoot({
  type: 'mysql',
  host: 'localhost',
  port: 3306,
  username: 'root',
  password: 'password',
  database: 'mydb',
})
```

### Async Configuration

```typescript
DatabaseModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (config: ConfigService) => ({
    type: 'postgres',
    url: config.get('DATABASE_URL'),
  }),
})
```

## Defining Schema

```typescript
// schema/users.ts
import { pgTable, serial, text, timestamp, boolean } from 'drizzle-orm/pg-core';

export const users = pgTable('users', {
  id: serial('id').primaryKey(),
  email: text('email').notNull().unique(),
  name: text('name').notNull(),
  password: text('password').notNull(),
  isActive: boolean('is_active').default(true),
  createdAt: timestamp('created_at').defaultNow(),
  updatedAt: timestamp('updated_at').defaultNow(),
});

export type User = typeof users.$inferSelect;
export type NewUser = typeof users.$inferInsert;
```

## Entities & Repository

Define entity classes with `@Entity()` / `@Column()` and register their Drizzle tables with `DatabaseModule.forFeature()`. Then inject the `DATA_SOURCE` token (a `BunDataSource`) and obtain a typed `Repository<T>` via `getRepository()`:

```typescript
import { Inject, Injectable, Module } from '@galaxy-stack/orbit-core';
import {
  BunDataSource,
  Column,
  DATA_SOURCE,
  DatabaseModule,
  Entity,
  PrimaryGeneratedColumn,
  Repository,
} from '@galaxy-stack/orbit-database';
import { users } from './schema';

@Entity('users')
export class User {
  @PrimaryGeneratedColumn('increment')
  id!: number;

  @Column()
  email!: string;

  @Column({ nullable: true })
  name?: string;
}

@Module({
  imports: [
    DatabaseModule.forRoot({ type: 'postgres', url: process.env.DATABASE_URL }),
    DatabaseModule.forFeature([User], new Map([[User, users]])),
  ],
})
export class AppModule {}

@Injectable()
export class UserRepository {
  private readonly repo: Repository<User>;

  constructor(@Inject(DATA_SOURCE) dataSource: BunDataSource) {
    this.repo = dataSource.getRepository(User);
  }

  findAll(): Promise<User[]> {
    return this.repo.findAll();
  }

  findById(id: number): Promise<User | null> {
    return this.repo.findOne(id);
  }

  findBy(where: Partial<User>): Promise<User[]> {
    return this.repo.findBy(where);
  }

  create(data: Partial<User>): Promise<User> {
    return this.repo.create(data);
  }

  update(id: number, data: Partial<User>): Promise<User | null> {
    return this.repo.update(id, data);
  }

  delete(id: number): Promise<boolean> {
    return this.repo.delete(id);
  }

  count(where?: Partial<User>): Promise<number> {
    return this.repo.count(where);
  }
}
```

The built-in `DrizzleRepository<T>` (and the `BaseRepository<T>` base class) implement the full `Repository<T>` interface: `findAll`, `findOne`, `findBy`, `create`, `update`, `delete`, `count`. For raw Drizzle access use `DrizzleRepository` directly (`getQueryBuilder()`, `getRawDb()`, `getTable()`) or `dataSource.getDrizzle()`.

### Injecting a repository with @InjectRepository

`DatabaseModule.forFeature([User], tableMap)` provides the `REPOSITORY_User` token. Decorate a **constructor parameter** with `@InjectRepository(User)` to inject it directly — no manual `DATA_SOURCE` lookup needed:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { InjectRepository, Repository } from '@galaxy-stack/orbit-database';
import { User } from './user.entity';

@Injectable()
export class UserService {
  constructor(@InjectRepository(User) private readonly users: Repository<User>) {}

  findAll() { return this.users.findAll(); }
  findOne(id: number) { return this.users.findOne(id); }
  create(data: Partial<User>) { return this.users.create(data); }
}
```

`@InjectRepository(Entity)` writes the core DI token `REPOSITORY_<EntityName>` (the same token `getRepositoryToken(Entity)` returns and `forFeature` provides). It only wires constructor parameters; applied to a property it just records `REPOSITORY_METADATA` for reflection without injecting. For manual property wiring use `@Inject(getRepositoryToken(Entity))` (or `@Inject('REPOSITORY_User')`); injecting `DATA_SOURCE` and calling `dataSource.getRepository(User)` remains supported and equivalent.

## Transactions

Use the `@Transactional()` decorator on a service that exposes its `dataSource` property. The decorator wraps the call in `dataSource.transaction()` and swaps `this.dataSource` for the transactional `BunDataSource` for the duration of the method:

```typescript
import { Inject, Injectable } from '@galaxy-stack/orbit-core';
import { BunDataSource, DATA_SOURCE, Transactional } from '@galaxy-stack/orbit-database';

@Injectable()
export class OrderService {
  constructor(@Inject(DATA_SOURCE) readonly dataSource: BunDataSource) {}

  @Transactional()
  async createOrder(dto: CreateOrderDto) {
    const orders = this.dataSource.getRepository(Order);
    const inventory = this.dataSource.getRepository(Inventory);
    const order = await orders.create(dto);
    await inventory.update(dto.productId, { stock: dto.quantity - 1 });
    return order;
  }
}
```

`@Transactional(options?: TransactionOptions)` accepts `{ isolationLevel?: 'read uncommitted' | 'read committed' | 'repeatable read' | 'serializable', readOnly?: boolean }`.

### Manual Transactions

```typescript
async createOrder(dto: CreateOrderDto) {
  return this.dataSource.transaction(async (tx) => {
    const orders = tx.getRepository(Order);
    const order = await orders.create(dto);
    await tx.query('UPDATE inventory SET stock = stock - $1 WHERE product_id = $2', [
      dto.quantity,
      dto.productId,
    ]);
    return order;
  }, { isolationLevel: 'serializable' });
}
```

## Migrations

```bash
# Generate migration
bun run drizzle-kit generate:pg

# Apply migrations
bun run drizzle-kit push:pg

# Drop all tables
bun run drizzle-kit drop
```

## Raw SQL

`BunDataSource.query()` runs parameterized SQL against the underlying driver; `getDrizzle()` exposes the Drizzle instance for query-builder access:

```typescript
const rows = await this.dataSource.query<{ total: number; date: string }>(
  `SELECT COUNT(*) as total, DATE(created_at) as date
   FROM users
   WHERE created_at > NOW() - INTERVAL '30 days'
   GROUP BY DATE(created_at)
   ORDER BY date DESC`,
);
```

## Live integration tests

`packages/database/src/datasource/datasource-live.test.ts` runs real round-trips against each driver and **skips cleanly** when its server is not configured; local SQLite and local LibSQL `file:` always run.

```bash
# Default: unit tests + SQLite + LibSQL local file (PG/MySQL/Mongo skipped)
bun test packages/database/src

# Enable all local dev services (PG 55432, MySQL 33306, Mongo 27017)
ORBIT_TEST_LIVE_DB=1 bun test packages/database/src/datasource/datasource-live.test.ts

# Or pass URLs explicitly
ORBIT_TEST_PG_URL=postgres://orbit@127.0.0.1:55432/orbit_test \
ORBIT_TEST_MYSQL_URL=mysql://root@127.0.0.1:33306/orbit_test \
ORBIT_TEST_MONGO_URL=mongodb://127.0.0.1:27017 ORBIT_TEST_MONGO_DB=orbit_test \
bun test packages/database/src/datasource/datasource-live.test.ts

# Optional remote LibSQL/Turso (otherwise a temporary local file is used)
ORBIT_TEST_LIBSQL_URL=libsql://your-db.turso.io ORBIT_TEST_LIBSQL_AUTH_TOKEN=... \
bun test packages/database/src/datasource/datasource-live.test.ts
```

| Variable | Meaning |
|---|---|
| `ORBIT_TEST_LIVE_DB=1` | Enables the local dev defaults below |
| `ORBIT_TEST_PG_URL` | PostgreSQL URL; skipped when unset and `ORBIT_TEST_LIVE_DB` is off |
| `ORBIT_TEST_MYSQL_URL` | MySQL URL; same gating |
| `ORBIT_TEST_MONGO_URL` | MongoDB URL; same gating |
| `ORBIT_TEST_MONGO_DB` | MongoDB database name (default `orbit_test`) |
| `ORBIT_TEST_LIBSQL_URL` | LibSQL/Turso URL; unset → temporary local file |
| `ORBIT_TEST_LIBSQL_AUTH_TOKEN` | Auth token for remote LibSQL |

Default URLs with `ORBIT_TEST_LIVE_DB=1`: `postgres://orbit@127.0.0.1:55432/orbit_test`, `mysql://root@127.0.0.1:33306/orbit_test`, `mongodb://127.0.0.1:27017`. Each driver is probed with a short timeout, so an unreachable service skips instead of failing. Tables/collections use unique per-run names and are dropped afterwards; temporary files are removed. Verified live: PostgreSQL 17 (`pg`), MySQL 9.6 (`mysql2`), MongoDB standalone, SQLite local file, LibSQL local `file:` — **33 pass / 0 fail / 298 assertions** for the whole file with `ORBIT_TEST_LIVE_DB=1`. The `postgres` (postgres.js) fallback is not installed/verified.

### Driver notes

- **Transactions** — SQLite/LibSQL use explicit `BEGIN`/`COMMIT`/`ROLLBACK` with savepoint nesting (Drizzle's bun-sqlite async callback was not awaited and did not roll back); MySQL runs on a pooled connection (Drizzle 0.29 emits invalid `SET TRANSACTION`/`START TRANSACTION READ ONLY` there, so the datasource issues the transaction itself) and supports savepoints but rejects read-only nested transactions; PostgreSQL uses Drizzle's transaction with nested savepoints. `tx.query()` always runs on the transaction's connection, and `readOnly` is enforced where the engine supports it (SQLite/LibSQL `PRAGMA query_only`, MySQL `START TRANSACTION READ ONLY`, PostgreSQL `SET TRANSACTION READ ONLY`). `isolationLevel` is accepted but ignored on SQLite/LibSQL.
- **Repository CRUD** — PostgreSQL/SQLite/LibSQL use `RETURNING`; MySQL has no `RETURNING`, so `create()` uses `insertId` + select-back (falling back to a select-back on the entity) and `update()` executes then re-selects the row (an unchanged row still returns the current entity). `delete()` returns whether a row was removed.
- **Raw queries** — `query(sql, params?)` normalises driver result shapes (pg `Result`, MySQL `[rows, fields]`, libsql `{ rows }`, bun:sqlite arrays) and returns `[]` for DML on every driver (no affected-row count / insert id through `query()`; use repositories or `getClient()`).
- **MongoDB** — `BunDataSource` only manages the connection lifecycle (`getClient()`, `getDatabase()`); `getDrizzle()` returns `null` and `query()` / `getRepository()` / `transaction()` throw explicit capability errors. Transactions require a replica set and a `ClientSession` used directly. The database name comes from the URL pathname (query parameters ignored; `options.database` wins; fallback `app`).
- **Lifecycle** — `initialize()` performs an eager connectivity check with a timeout (override with `pool.acquireTimeoutMs`), wraps driver errors with their cause and closes a partially-created client on failure. `destroy()` awaits driver close, resets state and is idempotent; the datasource implements `onModuleDestroy()` / `onApplicationShutdown()` so `OrbitFactory.close()` closes pools.
- **PostgreSQL values** — `pg` returns `bigint`/`numeric` as strings (driver default); parse them yourself if you need numbers.

## Exports

```typescript
export {
  DatabaseModule,
  DATA_SOURCE,
  DATABASE_OPTIONS,
  BunDataSource,
  createDataSource,
  Repository,
  BaseRepository,
  DrizzleRepository,
  Entity,
  Column,
  PrimaryKey,
  PrimaryGeneratedColumn,
  InjectRepository,
  getRepositoryToken,
  Transactional,
};
```
