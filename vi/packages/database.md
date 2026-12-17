# @galaxy-stack/orbit-database

Tích hợp cơ sở dữ liệu với Drizzle ORM và mẫu Repository.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-database drizzle-orm
```

## Cơ sở dữ liệu được hỗ trợ

| Cơ sở dữ liệu | Driver |
|---------------|--------|
| PostgreSQL | `drizzle-orm/node-postgres` hoặc `drizzle-orm/postgres-js` |
| MySQL | `drizzle-orm/mysql2` |
| SQLite | `drizzle-orm/bun-sqlite` (SQLite gốc của Bun) |
| LibSQL | `drizzle-orm/libsql` |
| MongoDB | Driver gốc |

::: info Phạm vi test
Unit test chạy tầng repository trên SQLite trong bộ nhớ (`bun:sqlite`). Test PostgreSQL/MySQL/LibSQL/MongoDB với server thật chưa nằm trong bộ mặc định — hãy kiểm hành vi riêng của driver trên database của bạn trước khi lên production.
:::

## Thiết lập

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
  database: './data.db', // hoặc ':memory:'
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

### Cấu hình bất đồng bộ

```typescript
DatabaseModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (config: ConfigService) => ({
    type: 'postgres',
    url: config.get('DATABASE_URL'),
  }),
})
```

## Định nghĩa Schema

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

## Thực thể & Repository

Khai báo lớp thực thể với `@Entity()` / `@Column()` và đăng ký bảng Drizzle tương ứng qua `DatabaseModule.forFeature()`. Sau đó inject token `DATA_SOURCE` (một `BunDataSource`) và lấy `Repository<T>` có kiểu qua `getRepository()`:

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

`DrizzleRepository<T>` (và lớp cơ sở `BaseRepository<T>`) triển khai đầy đủ interface `Repository<T>`: `findAll`, `findOne`, `findBy`, `create`, `update`, `delete`, `count`. Để truy cập Drizzle trực tiếp, dùng `DrizzleRepository` (`getQueryBuilder()`, `getRawDb()`, `getTable()`) hoặc `dataSource.getDrizzle()`.

## Giao dịch

Dùng decorator `@Transactional()` trên service có thuộc tính `dataSource`. Decorator bọc lời gọi trong `dataSource.transaction()` và hoán đổi `this.dataSource` sang `BunDataSource` của giao dịch trong suốt thời gian thực thi phương thức:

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

`@Transactional(options?: TransactionOptions)` nhận `{ isolationLevel?: 'read uncommitted' | 'read committed' | 'repeatable read' | 'serializable', readOnly?: boolean }`.

### Giao dịch thủ công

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

## Migration

```bash
# Tạo migration
bun run drizzle-kit generate:pg

# Áp dụng migration
bun run drizzle-kit push:pg

# Xóa tất cả bảng
bun run drizzle-kit drop
```

## SQL thô

`BunDataSource.query()` chạy SQL có tham số trên driver bên dưới; `getDrizzle()` trả về instance Drizzle để dùng query builder:

```typescript
const rows = await this.dataSource.query<{ total: number; date: string }>(
  `SELECT COUNT(*) as total, DATE(created_at) as date
   FROM users
   WHERE created_at > NOW() - INTERVAL '30 days'
   GROUP BY DATE(created_at)
   ORDER BY date DESC`,
);
```

## Xuất khẩu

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
