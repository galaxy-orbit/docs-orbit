# Cơ sở dữ liệu

Orbit tích hợp với Drizzle ORM để thực hiện các thao tác cơ sở dữ liệu an toàn về kiểu.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-database drizzle-orm
```

## Cấu hình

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

## Cơ sở dữ liệu được hỗ trợ

- **PostgreSQL** (`type: 'postgres'`) — driver `pg` hoặc `postgres`
- **MySQL** (`type: 'mysql'`) — driver `mysql2`
- **SQLite** (`type: 'sqlite'`) — `bun:sqlite` gốc
- **LibSQL/Turso** (`type: 'libsql'`) — `@libsql/client`
- **MongoDB** (`type: 'mongodb'`) — driver `mongodb`

`DatabaseModule.forRoot(options)` nhận `{ type, url?, host?, port?, database?, username?, password?, ssl?, pool?, logging?, isGlobal? }`. `DatabaseModule.forRootAsync({ useFactory, inject?, imports?, isGlobal? })` cũng có sẵn. Module cung cấp `DATA_SOURCE` (một `BunDataSource`) và alias `BunDataSource`.

::: info Phạm vi test
Unit test kiểm tầng repository trên SQLite trong bộ nhớ (`bun:sqlite`). Bộ live (`packages/database/src/datasource/datasource-live.test.ts`) chạy round-trip thật với PostgreSQL (`pg`), MySQL (`mysql2`), LibSQL và MongoDB khi đặt `ORBIT_TEST_LIVE_DB=1` hoặc `ORBIT_TEST_PG_URL` / `ORBIT_TEST_MYSQL_URL` / `ORBIT_TEST_MONGO_URL` (SQLite/LibSQL local file luôn chạy) và tự bỏ qua nếu thiếu. Bộ live đã được verify với server local thật (33 test, 298 assertion); xem [@galaxy-stack/orbit-database](/vi/packages/database#test-tich-hop-live).
:::

## Định nghĩa Schema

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

Định nghĩa entity bằng `@Entity()` / `@Column()`, đăng ký bảng Drizzle qua `DatabaseModule.forFeature()`, rồi inject `DATA_SOURCE` và lấy `Repository<T>` bằng `getRepository()`:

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

`Repository<T>` có: `findAll()`, `findOne(id)`, `findBy(where)`, `create(entity)`, `update(id, entity)`, `delete(id)`, `count(where?)`. `DrizzleRepository<T>` (và `BaseRepository<T>`) là cài đặt mặc định. Có thể lấy repository qua `dataSource.getRepository(User)` sau khi bảng đã đăng ký bằng `forFeature`.

### Inject repository bằng @InjectRepository

`DatabaseModule.forFeature([User], tableMap)` cung cấp token chuỗi `REPOSITORY_User`, và `@InjectRepository(User)` là decorator cho tham số constructor để inject token đó giúp bạn:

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

`@InjectRepository(Entity)` chỉ nối tham số constructor; gắn lên property chỉ ghi `REPOSITORY_METADATA` để reflection và không inject. Muốn nối property thủ công, dùng `@Inject(getRepositoryToken(Entity))` (hoặc `@Inject('REPOSITORY_User')`), hoặc inject `DATA_SOURCE` rồi gọi `getRepository(User)`.

## Sử dụng trong Service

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

## Giao dịch

Dùng decorator `@Transactional()` trên service có thuộc tính `dataSource` (decorator đổi `this.dataSource` sang bản giao dịch trong suốt thời gian chạy phương thức):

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

`@Transactional(options?)` nhận `{ isolationLevel?: 'read uncommitted' | 'read committed' | 'repeatable read' | 'serializable', readOnly?: boolean }`.

Giao dịch thủ công:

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

## Di chuyển (Migration)

```bash
# Tạo migration
bun run drizzle-kit generate

# Đẩy thay đổi lên cơ sở dữ liệu
bun run drizzle-kit push

# Chạy migration
bun run drizzle-kit migrate
```

## Truy vấn thô

`dataSource.query(sql, params?)` chạy SQL tham số hoá trên driver bên dưới; `dataSource.getDrizzle()` trả về instance Drizzle để dùng query builder:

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

## Xuất khẩu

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
