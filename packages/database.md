# @galaxy-stack/orbit-database

Database integration with Drizzle ORM and Repository pattern.

## Installation

```bash
bun add @galaxy-stack/orbit-database drizzle-orm
```

## Supported Databases

| Database | Driver |
|----------|--------|
| PostgreSQL | `drizzle-orm/node-postgres` or `drizzle-orm/postgres-js` |
| MySQL | `drizzle-orm/mysql2` |
| SQLite | `drizzle-orm/bun-sqlite` (Bun native SQLite) |
| LibSQL | `drizzle-orm/libsql` |
| MongoDB | Native driver |

::: info Test coverage
Unit tests run the repository layer against in-memory SQLite (`bun:sqlite`). Live PostgreSQL/MySQL/LibSQL/MongoDB tests are not part of the default suite yet — validate driver-specific behaviour against your own database before production.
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
  Transactional,
};
```
