# Repository Pattern

Orbit provides a Repository pattern for clean database access through `@galaxy-stack/orbit-database`.

## Basic Repository

`Repository<T>` is the package's actual interface (there is no `findOne({ where })` / `findMany` / `findById` / `this.db`):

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

`DrizzleRepository<T>` (extends `BaseRepository<T>`) is the default implementation wrapping Drizzle; it adds `getQueryBuilder()`, `getRawDb()` and `getTable()` for custom queries.

## Getting a Repository from the DataSource

`DatabaseModule.forFeature(entities, tableMapping)` registers the Drizzle table for an entity; then obtain the repository through `BunDataSource`:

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

## Using in Services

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

## Custom Queries

With `DrizzleRepository`, use `getQueryBuilder()` / `getRawDb()` / `getTable()`, or run SQL through `BunDataSource.query(sql, params)`:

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

`DatabaseModule.forFeature([User], tableMap)` also registers and exports the string provider token `REPOSITORY_User`, so `@Inject('REPOSITORY_User') repo: Repository<User>` works. `@InjectRepository(User)` only records metadata (`database:repository`) and does not bind an injection token, so the safest ways are injecting `DATA_SOURCE` and calling `getRepository(Entity)` (or using `@Inject('REPOSITORY_User')`).

## Transactions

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

The `@Transactional(options?)` decorator wraps a method: if the instance has a `dataSource` (or `_dataSource`) with a `transaction` function, it runs the method inside a transaction and temporarily assigns `dataSource` = tx; otherwise it calls the method normally.
