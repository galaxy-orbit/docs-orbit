# Database

Orbit integrates with Drizzle ORM for type-safe database operations.

## Installation

```bash
bun add @galaxy-stack/orbit-database drizzle-orm
```

## Configuration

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

## Supported Databases

- **PostgreSQL** (`type: 'postgres'`) — `pg` or `postgres` driver
- **MySQL** (`type: 'mysql'`) — `mysql2` driver
- **SQLite** (`type: 'sqlite'`) — native `bun:sqlite`
- **LibSQL/Turso** (`type: 'libsql'`) — `@libsql/client`
- **MongoDB** (`type: 'mongodb'`) — `mongodb` driver

`DatabaseModule.forRoot(options)` accepts `{ type, url?, host?, port?, database?, username?, password?, ssl?, pool?, logging?, isGlobal? }`. `DatabaseModule.forRootAsync({ useFactory, inject?, imports?, isGlobal? })` is also available. The module provides `DATA_SOURCE` (a `BunDataSource`) and the `BunDataSource` alias.

::: info Test coverage
Unit tests exercise the repository layer against in-memory SQLite (`bun:sqlite`). A live suite (`packages/database/src/datasource/datasource-live.test.ts`) runs real round-trips against PostgreSQL (`pg`), MySQL (`mysql2`), LibSQL and MongoDB when `ORBIT_TEST_LIVE_DB=1` or `ORBIT_TEST_PG_URL` / `ORBIT_TEST_MYSQL_URL` / `ORBIT_TEST_MONGO_URL` are set (SQLite/LibSQL local files always run) and skips cleanly otherwise. The live suite is verified against real local servers (33 tests, 298 assertions); see [@galaxy-stack/orbit-database](/packages/database#live-integration-tests).
:::

## Defining Schema

```typescript
// schema/user.ts
import { pgTable, serial, text, timestamp } from 'drizzle-orm/pg-core';

export const users = pgTable('users', {
  id: serial('id').primaryKey(),
  name: text('name').notNull(),
  email: text('email').notNull().unique(),
  createdAt: timestamp('created_at').defaultNow(),
});

export type User = typeof users.$inferSelect;
export type NewUser = typeof users.$inferInsert;
```

## Entity & Repository

Define an entity with `@Entity()` / `@Column()`, register its Drizzle table with `DatabaseModule.forFeature()`, then inject `DATA_SOURCE` and obtain a typed `Repository<T>` via `getRepository()`:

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

  findAll() { return this.repo.findAll(); }
  findById(id: number) { return this.repo.findOne(id); }
  findBy(where: Partial<User>) { return this.repo.findBy(where); }
  create(data: Partial<User>) { return this.repo.create(data); }
  update(id: number, data: Partial<User>) { return this.repo.update(id, data); }
  delete(id: number) { return this.repo.delete(id); }
  count(where?: Partial<User>) { return this.repo.count(where); }
}
```

`Repository<T>` exposes: `findAll()`, `findOne(id)`, `findBy(where)`, `create(entity)`, `update(id, entity)`, `delete(id)`, `count(where?)`. `DrizzleRepository<T>` (and `BaseRepository<T>`) is the default implementation. You can obtain a repository through `dataSource.getRepository(User)` after the table was registered with `forFeature`.

### Injecting the repository with @InjectRepository

`DatabaseModule.forFeature([User], tableMap)` provides the string token `REPOSITORY_User`, and `@InjectRepository(User)` is a constructor-parameter decorator that injects that token for you:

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

`@InjectRepository(Entity)` only wires constructor parameters; on a property it records `REPOSITORY_METADATA` for reflection and does not inject. For manual property wiring use `@Inject(getRepositoryToken(Entity))` (or `@Inject('REPOSITORY_User')`), or inject `DATA_SOURCE` and call `getRepository(User)`.

## Using in Services

```typescript
@Injectable()
export class UserService {
  constructor(private userRepository: UserRepository) {}

  findAll() {
    return this.userRepository.findAll();
  }

  findOne(id: number) {
    return this.userRepository.findOne(id);
  }

  create(data: NewUser) {
    return this.userRepository.create(data);
  }
}
```

## Transactions

Use the `@Transactional()` decorator on a service with a `dataSource` property (the decorator swaps `this.dataSource` for a transaction-bound instance while the method runs):

```typescript
import { Inject, Injectable } from '@galaxy-stack/orbit-core';
import { BunDataSource, DATA_SOURCE, Transactional } from '@galaxy-stack/orbit-database';

@Injectable()
export class OrderService {
  constructor(@Inject(DATA_SOURCE) readonly dataSource: BunDataSource) {}

  @Transactional()
  async createOrder(dto: CreateOrderDto) {
    const order = await this.dataSource.getRepository(Order).create(dto);
    await this.dataSource.getRepository(Inventory).update(dto.productId, { stock: dto.quantity - 1 });
    return order;
  }
}
```

`@Transactional(options?)` accepts `{ isolationLevel?: 'read uncommitted' | 'read committed' | 'repeatable read' | 'serializable', readOnly?: boolean }`.

Manual transaction:

```typescript
return this.dataSource.transaction(async (tx) => {
  const order = await tx.getRepository(Order).create(dto);
  await tx.query('UPDATE inventory SET stock = stock - $1 WHERE product_id = $2', [
    dto.quantity,
    dto.productId,
  ]);
  return order;
}, { isolationLevel: 'serializable' });
```

## Migrations

```bash
# Generate migration
bun run drizzle-kit generate

# Push changes to database
bun run drizzle-kit push

# Run migrations
bun run drizzle-kit migrate
```

## Raw Queries

`dataSource.query(sql, params?)` runs parameterized SQL on the underlying driver; `dataSource.getDrizzle()` returns the Drizzle instance for query-builder usage:

```typescript
@Injectable()
export class ReportService {
  constructor(@Inject(DATA_SOURCE) private dataSource: BunDataSource) {}

  async getStats() {
    return this.dataSource.query<{ total: number; date: string }>(
      `SELECT COUNT(*) as total, DATE(created_at) as date
       FROM users
       WHERE created_at > NOW() - INTERVAL '30 days'
       GROUP BY DATE(created_at)`,
    );
  }
}
```

## Exports

```typescript
export {
  DatabaseModule,
  DATA_SOURCE,
  DATABASE_OPTIONS,
  BunDataSource,
  createDataSource,
  Entity,
  Column,
  PrimaryKey,
  PrimaryGeneratedColumn,
  InjectRepository,
  getRepositoryToken,
  Transactional,
  BaseRepository,
  Repository,
  DrizzleRepository,
};
```
