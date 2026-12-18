# @galaxy-stack/orbit-database

Tích hợp cơ sở dữ liệu với Drizzle ORM và mẫu Repository.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-database drizzle-orm
```

## Cơ sở dữ liệu được hỗ trợ

| Cơ sở dữ liệu | Driver |
|---------------|--------|
| PostgreSQL | `drizzle-orm/node-postgres` (`pg`, đã test live) hoặc `drizzle-orm/postgres-js` (fallback, chưa test) |
| MySQL | `drizzle-orm/mysql2` (`mysql2`, đã test live; không có `RETURNING`) |
| SQLite | `drizzle-orm/bun-sqlite` (SQLite gốc của Bun, đã test) |
| LibSQL | `drizzle-orm/libsql` (`@libsql/client`; local `file:` đã test, remote/Turso chưa test) |
| MongoDB | Driver `mongodb` gốc — chỉ quản lý lifecycle kết nối; không có Drizzle repository/raw SQL/transaction |

::: info Phạm vi test
Unit test chạy tầng repository trên SQLite trong bộ nhớ (`bun:sqlite`); bộ live trong `packages/database/src/datasource/datasource-live.test.ts` chạy round-trip thật với PostgreSQL (`pg`), MySQL (`mysql2`), LibSQL và MongoDB khi đặt `ORBIT_TEST_LIVE_DB=1` hoặc biến môi trường tương ứng, và tự bỏ qua nếu thiếu (SQLite/LibSQL local file luôn chạy). Đã verify với server local thật: **33 test / 298 assertion** pass. Xem [Test tích hợp live](#test-tich-hop-live).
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

### Inject repository bằng @InjectRepository

`DatabaseModule.forFeature([User], tableMap)` cung cấp token `REPOSITORY_User`. Gắn `@InjectRepository(User)` lên **tham số constructor** để inject trực tiếp — không cần tự tra cứu `DATA_SOURCE`:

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

`@InjectRepository(Entity)` ghi token DI của core là `REPOSITORY_<EntityName>` (cùng token mà `getRepositoryToken(Entity)` trả về và `forFeature` cung cấp). Nó chỉ nối tham số constructor; gắn lên property chỉ ghi `REPOSITORY_METADATA` để reflection mà không inject. Muốn nối property thủ công, dùng `@Inject(getRepositoryToken(Entity))` (hoặc `@Inject('REPOSITORY_User')`); inject `DATA_SOURCE` rồi gọi `dataSource.getRepository(User)` vẫn được hỗ trợ và tương đương.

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

## Test tích hợp live

`packages/database/src/datasource/datasource-live.test.ts` chạy round-trip thật với từng driver và **tự bỏ qua** khi chưa cấu hình server; SQLite local và LibSQL `file:` local luôn chạy.

```bash
# Mặc định: unit test + SQLite + LibSQL local (PG/MySQL/Mongo bỏ qua)
bun test packages/database/src

# Bật toàn bộ service dev local (PG 55432, MySQL 33306, Mongo 27017)
ORBIT_TEST_LIVE_DB=1 bun test packages/database/src/datasource/datasource-live.test.ts

# Hoặc truyền URL thủ công
ORBIT_TEST_PG_URL=postgres://orbit@127.0.0.1:55432/orbit_test \
ORBIT_TEST_MYSQL_URL=mysql://root@127.0.0.1:33306/orbit_test \
ORBIT_TEST_MONGO_URL=mongodb://127.0.0.1:27017 ORBIT_TEST_MONGO_DB=orbit_test \
bun test packages/database/src/datasource/datasource-live.test.ts

# LibSQL/Turso remote (tuỳ chọn; nếu không đặt sẽ dùng file local tạm)
ORBIT_TEST_LIBSQL_URL=libsql://your-db.turso.io ORBIT_TEST_LIBSQL_AUTH_TOKEN=... \
bun test packages/database/src/datasource/datasource-live.test.ts
```

| Biến môi trường | Ý nghĩa |
|---|---|
| `ORBIT_TEST_LIVE_DB=1` | Bật URL mặc định của môi trường dev local bên dưới |
| `ORBIT_TEST_PG_URL` | URL PostgreSQL; bỏ qua nếu không đặt và `ORBIT_TEST_LIVE_DB` tắt |
| `ORBIT_TEST_MYSQL_URL` | URL MySQL; cùng điều kiện |
| `ORBIT_TEST_MONGO_URL` | URL MongoDB; cùng điều kiện |
| `ORBIT_TEST_MONGO_DB` | Tên database MongoDB (mặc định `orbit_test`) |
| `ORBIT_TEST_LIBSQL_URL` | URL LibSQL/Turso; bỏ trống → file local tạm |
| `ORBIT_TEST_LIBSQL_AUTH_TOKEN` | Auth token cho LibSQL remote |

URL mặc định khi `ORBIT_TEST_LIVE_DB=1`: `postgres://orbit@127.0.0.1:55432/orbit_test`, `mysql://root@127.0.0.1:33306/orbit_test`, `mongodb://127.0.0.1:27017`. Mỗi driver được probe với timeout ngắn nên service không chạy sẽ skip thay vì fail. Bảng/collection dùng tên duy nhất mỗi lần chạy và được drop sau đó; file tạm được xoá. Đã verify live: PostgreSQL 17 (`pg`), MySQL 9.6 (`mysql2`), MongoDB standalone, SQLite local, LibSQL local `file:` — **33 pass / 0 fail / 298 assertion** cho toàn bộ file với `ORBIT_TEST_LIVE_DB=1`. Fallback `postgres` (postgres.js) chưa cài/verify.

### Ghi chú driver

- **Transaction** — SQLite/LibSQL dùng `BEGIN`/`COMMIT`/`ROLLBACK` tường minh với savepoint lồng nhau (callback async của Drizzle bun-sqlite không được await và không rollback); MySQL chạy trên connection lấy từ pool (Drizzle 0.29 sinh SQL `SET TRANSACTION`/`START TRANSACTION READ ONLY` không hợp lệ nên datasource tự mở transaction), hỗ trợ savepoint nhưng từ chối transaction read-only lồng nhau; PostgreSQL dùng transaction của Drizzle với savepoint lồng nhau. `tx.query()` luôn chạy trên connection của transaction, và `readOnly` được thực thi ở nơi engine hỗ trợ (SQLite/LibSQL `PRAGMA query_only`, MySQL `START TRANSACTION READ ONLY`, PostgreSQL `SET TRANSACTION READ ONLY`). `isolationLevel` được nhận nhưng bị bỏ qua trên SQLite/LibSQL.
- **Repository CRUD** — PostgreSQL/SQLite/LibSQL dùng `RETURNING`; MySQL không có `RETURNING` nên `create()` dùng `insertId` + select-back (fallback select-back theo entity) và `update()` chạy rồi select lại row (row không đổi vẫn trả entity hiện tại). `delete()` trả về row có bị xoá hay không.
- **Raw query** — `query(sql, params?)` chuẩn hoá kết quả theo driver (pg `Result`, MySQL `[rows, fields]`, libsql `{ rows }`, bun:sqlite mảng) và trả `[]` cho DML trên mọi driver (không có affected-row/insert id qua `query()`; dùng repository hoặc `getClient()`).
- **MongoDB** — `BunDataSource` chỉ quản lý lifecycle kết nối (`getClient()`, `getDatabase()`); `getDrizzle()` trả `null` và `query()` / `getRepository()` / `transaction()` ném lỗi rõ ràng. Transaction cần replica set và `ClientSession` dùng trực tiếp. Tên database lấy từ pathname của URL (bỏ qua query; `options.database` thắng; fallback `app`).
- **Lifecycle** — `initialize()` kiểm tra kết nối ngay với timeout (đổi bằng `pool.acquireTimeoutMs`), bọc lỗi driver kèm cause và đóng client tạo dở khi lỗi. `destroy()` await driver close, reset state và idempotent; datasource implement `onModuleDestroy()` / `onApplicationShutdown()` để `OrbitFactory.close()` đóng pool.
- **Giá trị PostgreSQL** — `pg` trả `bigint`/`numeric` dạng string (mặc định của driver); tự parse nếu cần number.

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
  getRepositoryToken,
  Transactional,
};
```
