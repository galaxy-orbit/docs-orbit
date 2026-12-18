# Mẫu Repository

Orbit cung cấp mẫu Repository để truy cập cơ sở dữ liệu sạch sẽ thông qua `@galaxy-stack/orbit-database`.

## Repository cơ bản

`Repository<T>` là interface thực sự của package (không có `findOne({ where })` / `findMany` / `findById` / `this.db`):

```typescript
interface Repository<T> {
  findAll(): Promise<T[]>;
  findOne(id: string | number): Promise<T | null>;
  findBy(where: Partial<T>): Promise<T[]>;
  create(entity: Partial<T>): Promise<T>;
  update(id: string | number, entity: Partial<T>): Promise<T | null>;
  delete(id: string | number): Promise<boolean>;
  count(where?: Partial<T>): Promise<number>;
}
```

`DrizzleRepository<T>` (kế thừa `BaseRepository<T>`) là implementation mặc định bọc Drizzle; nó có thêm `getQueryBuilder()`, `getRawDb()`, `getTable()` cho truy vấn tuỳ chỉnh.

## Lấy repository từ DataSource

`DatabaseModule.forFeature(entities, tableMapping)` đăng ký bảng Drizzle cho entity, sau đó lấy repository qua `BunDataSource`:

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
export class UsersModule {}

@Injectable()
export class UsersRepository {
  private readonly repo: Repository<User>;

  constructor(@Inject(DATA_SOURCE) dataSource: BunDataSource) {
    this.repo = dataSource.getRepository(User);
  }

  findByEmail(email: string): Promise<User | null> {
    return this.repo.findBy({ email }).then((rows) => rows[0] ?? null);
  }

  findActive(): Promise<User[]> {
    return this.repo.findBy({ isActive: true } as Partial<User>);
  }

  getById(id: number): Promise<User | null> {
    return this.repo.findOne(id);
  }

  createUser(data: Partial<User>): Promise<User> {
    return this.repo.create(data);
  }
}
```

### Inject repository trực tiếp

`@InjectRepository(User)` nối **tham số constructor** với provider `REPOSITORY_User` do `DatabaseModule.forFeature([User], tableMap)` đăng ký, nên bạn không cần tự tra cứu qua `DATA_SOURCE`:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { InjectRepository, Repository } from '@galaxy-stack/orbit-database';
import { User } from './user.entity';

@Injectable()
export class UsersService {
  constructor(@InjectRepository(User) private readonly repo: Repository<User>) {}

  findByEmail(email: string): Promise<User | null> {
    return this.repo.findBy({ email }).then((rows) => rows[0] ?? null);
  }

  getById(id: number): Promise<User | null> {
    return this.repo.findOne(id);
  }

  createUser(data: Partial<User>): Promise<User> {
    return this.repo.create(data);
  }
}
```

`@InjectRepository(Entity)` ghi token DI `REPOSITORY_<EntityName>` cho tham số (đúng token mà `DatabaseModule.forFeature()` cung cấp). Nó chỉ nối **tham số constructor**: gắn lên property chỉ ghi `REPOSITORY_METADATA` để reflection và **không** inject gì. Muốn nối property thủ công, dùng `@Inject(getRepositoryToken(Entity))` (helper token được export từ `@galaxy-stack/orbit-database`).

## Sử dụng trong Service

```typescript
@Injectable()
export class UsersService {
  constructor(private readonly usersRepo: UsersRepository) {}

  getUser(id: number) {
    return this.usersRepo.getById(id);
  }

  createUser(data: Partial<User>) {
    return this.usersRepo.createUser(data);
  }
}
```

## Truy vấn tùy chỉnh

Với `DrizzleRepository`, dùng `getQueryBuilder()` / `getRawDb()` / `getTable()`, hoặc viết truy vấn SQL qua `BunDataSource.query(sql, params)`:

```typescript
@Injectable()
export class UsersRepository extends DrizzleRepository<User> {
  constructor(@Inject(DATA_SOURCE) dataSource: BunDataSource) {
    const repo = dataSource.getRepository(User) as DrizzleRepository<User>;
    super(repo.getRawDb(), repo.getTable(), User);
  }

  async searchUsers(query: string): Promise<User[]> {
    const rows = await this.getRawDb()
      .select()
      .from(this.getTable())
      .where(like(this.getTable().name, `%${query}%`));
    return rows;
  }
}
```

`DatabaseModule.forFeature([User], tableMap)` đăng ký và export token chuỗi `REPOSITORY_User` (`getRepositoryToken(User)` trả về token này). Ba cách lấy repository tương đương nhau: inject vào constructor bằng `@InjectRepository(User)` (khuyến nghị — tự ghi token), viết `@Inject('REPOSITORY_User') repo: Repository<User>`, hoặc inject `DATA_SOURCE` rồi gọi `dataSource.getRepository(User)`.

## Transaction

```typescript
@Injectable()
export class OrdersService {
  constructor(@Inject(DATA_SOURCE) private readonly dataSource: BunDataSource) {}

  async placeOrder(dto: CreateOrderDto) {
    return this.dataSource.transaction(async (tx) => {
      const orders = tx.getRepository(Order);
      const created = await orders.create({ ...dto, status: 'pending' });
      await tx.query('UPDATE inventory SET reserved = reserved + 1 WHERE sku = $1', [dto.sku]);
      return created;
    }, { isolationLevel: 'serializable' });
  }
}
```

Decorator `@Transactional(options?)` bọc method: nếu instance có `dataSource` (hoặc `_dataSource`) với hàm `transaction`, nó chạy method trong transaction và gán tạm `dataSource` = tx; nếu không có thì gọi method bình thường.
