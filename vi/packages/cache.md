# @galaxy-stack/orbit-cache

Module bộ nhớ đệm với lưu trữ Memory và Redis.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-cache
```

## Thiết lập

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { CacheModule } from '@galaxy-stack/orbit-cache';

@Module({
  imports: [
    CacheModule.register({
      store: 'memory', // hoặc 'redis' / instance CacheStore
      ttl: 60,         // TTL mặc định tính bằng giây
      max: 100,        // số mục tối đa cho MemoryStore
    }),
  ],
})
export class AppModule {}
```

`CacheModule.register(options?)` và alias `CacheModule.forRoot(options?)` nhận `{ store?: 'memory' | 'redis' | CacheStore, ttl?, max?, host?, port?, password?, db?, url?, keyPrefix?, isGlobal? }`. Ngoài ra có `CacheModule.registerAsync({ imports?, useFactory, inject?, isGlobal? })` và `forRootAsync(...)`. Module cung cấp và export `CACHE_SERVICE`, `CACHE_MANAGER`, `CacheService` (alias `Cache`) và `CacheInterceptor`; truyền `isGlobal: true` nếu muốn inject `CacheService` từ các module không import `CacheModule`.

## Sử dụng CacheService

```typescript
import { Injectable, Inject } from '@galaxy-stack/orbit-core';
import { CacheService, CACHE_MANAGER } from '@galaxy-stack/orbit-cache';

@Injectable()
export class UsersService {
  constructor(@Inject(CACHE_MANAGER) private cache: CacheService) {}

  async getUser(id: number) {
    const cached = await this.cache.get(`user:${id}`);
    if (cached) return cached;

    const user = await this.usersRepo.findById(id);
    await this.cache.set(`user:${id}`, user, 300);
    return user;
  }

  async invalidateUser(id: number) {
    await this.cache.del(`user:${id}`);
  }
}
```

`CACHE_SERVICE` là `Symbol('CACHE_SERVICE')`; `CACHE_MANAGER` là chuỗi `'CACHE_MANAGER'` (tương thích NestJS). Cả hai đều resolve tới cùng instance `CacheService`, nên `@Inject(CACHE_MANAGER)` hoạt động dù bạn import hằng số từ `orbit-cache` hay `orbit-core`. `Cache` là alias export của `CacheService`.

## Decorator @Cacheable

```typescript
import { Cacheable, CacheEvict, CachePut, CacheTTL } from '@galaxy-stack/orbit-cache';

@Injectable()
export class ProductsService {
  @Cacheable({ key: 'products:all', ttl: 600 })
  async findAll() {
    return this.productsRepo.findAll();
  }

  @Cacheable({ key: (request: Request) => `product:${new URL(request.url).pathname}`, ttl: 300 })
  async findById(id: number) {
    return this.productsRepo.findById(id);
  }

  @CacheEvict('products:all') // xoá products:all và products:all:* (mọi URL)
  async create(data: CreateProductDto) {
    return this.productsRepo.create(data);
  }

  @CacheEvict('products:all')
  @CachePut({ key: (request: Request) => `product:${new URL(request.url).pathname}` })
  @CacheTTL(300)
  async update(id: number, data: UpdateProductDto) {
    return this.productsRepo.update(id, data);
  }
}
```

Các decorator chỉ ghi metadata: `@Cacheable` là alias của `@UseCache({ key, ttl })`, `@CacheKey(key)` và `@CacheTTL(ttl)` đặt key/TTL cho cache đọc, `@CacheEvict(key | keys | { key })` ghi các key cần xoá trước lời gọi, và `@CachePut(key | { key })` ghi key để lưu kết quả handler. `CacheInterceptor` (từ `@galaxy-stack/orbit-cache`, do `CacheModule` cung cấp) đọc metadata này khi được gắn bằng `@UseInterceptors(CacheInterceptor)`.

Ngữ nghĩa khoá trên HTTP request thật (`getArgs()` là `[request, orbitResponse, next]`):

- **Key tĩnh được scope theo URL** — `@CacheKey('product')` trên `GET /products/:id` cache dưới `product:GET:/products/1`, `product:GET:/products/2`, … (gồm cả query string), nên tách theo URL là tự động. `GET /products` không tham số thành `products:GET:/products`.
- **Hàm key** nhận `(request, response, next)` — không phải tham số handler — và chuỗi trả về được dùng nguyên văn. Suy từ URL: `(req: Request) => 'product:' + new URL(req.url).pathname`.
- **`@CacheEvict('base')`** xoá đúng khoá và cả họ `base:*` theo URL; key wildcard (`'product:*'`) được mở rộng qua `keys()` + `mdel()`. `@CacheEvict` chạy trước handler và trả kết quả handler.
- **`@CachePut`** dùng cùng cách suy khoá; vì gồm method + path, `@CachePut('product')` trên `POST /products/:id` ghi `product:POST:/products/<id>`, còn handler `GET` keyed `product` sẽ không đọc được. Dùng chung hàm key (nguyên văn) cho entry liên route, hoặc `@CacheEvict('product')` để xoá cả họ.
- Gắn chồng `@CacheEvict` + `@CachePut` trên một handler sẽ xoá trước rồi lưu kết quả mới.
- Context mock/unit không có Web `Request` trong `getArgs()` giữ hậu tố hash args cũ (key tĩnh) / args thô (hàm key).

::: warning Chuyển từ ≤ 0.1.10
Tới 0.1.10, `@CacheKey` tĩnh luôn được lưu dưới `base:<hash-args>`. Từ 0.1.11, key HTTP là `base:<METHOD>:<pathname><search>`; entry cũ (hoặc bất kỳ entry nào ghi theo key hash cũ) sẽ không được tra theo key mới. Hãy xoá store hoặc evict cả họ key một lần sau khi nâng cấp — hàm key vẫn nguyên văn ở cả hai phiên bản nếu cần key độc lập phiên bản.
:::

```typescript
import { Controller, Get, UseInterceptors } from '@galaxy-stack/orbit-core';
import { CacheInterceptor, CacheKey, CacheTTL } from '@galaxy-stack/orbit-cache';

@Controller('products')
@UseInterceptors(CacheInterceptor)
export class ProductsController {
  @Get()
  @CacheKey('products')
  @CacheTTL(600)
  findAll() {
    return this.productsService.findAll();
  }
}
```

## Redis Store

```typescript
@Module({
  imports: [
    CacheModule.register({
      store: 'redis',
      host: 'localhost',
      port: 6379,
      password: process.env.REDIS_PASSWORD,
      db: 0,
      keyPrefix: 'app:',
      ttl: 300,
    }),
  ],
})
export class AppModule {}
```

`RedisStore` kết nối lười ở thao tác đầu tiên. Cũng có thể khởi tạo trực tiếp: `new RedisStore({ host, port, password, db, url, keyPrefix, ttl, commandTimeoutMs? })` (timeout lệnh mặc định 5000 ms). Tùy chọn: `{ host?, port?, password?, db?, url? ('redis://[:password@]host:port[/db]'), keyPrefix?, ttl?, commandTimeoutMs? }` — trường tường minh thắng `url`. Store dùng parser RESP2 tăng dần (an toàn khi phân mảnh/gộp gói), chạy `AUTH`/`SELECT` khi kết nối, gắn `keyPrefix` cho mọi lệnh và bỏ prefix khi trả `keys()`; `get` trả `undefined` khi miss. Tùy chọn `MemoryStore` là `{ max?, ttl? }`: loại LRU khi đạt `max` mục, `keys()` hỗ trợ glob `*`/`?` với ký tự regex coi là literal, kèm `cleanup()` và `size()`.

::: info Test Redis live
`RedisStore` được unit test trên socket RESP giả **và** có khối test Redis thật trong `packages/cache/src/stores/redis.store.test.ts` (kết nối lazy, `ping()`, cô lập db 15 + `keyPrefix`, round-trip JSON/unicode/falsy, hết hạn TTL, glob `keys()`, `mget`/`mset`/`mdel`, `CacheService.wrap`, phạm vi tiền tố `reset()`, 40 lệnh đồng thời, kết nối lại, dọn dẹp khi auth/port sai, timeout lệnh). Khối live tự bỏ qua khi Redis không truy cập được (gate TCP PING nhanh), mặc định `redis://127.0.0.1:6379/15`, đổi bằng `ORBIT_TEST_REDIS_URL`, ép bỏ qua bằng `ORBIT_TEST_REDIS=0`, ép bật cho server cần AUTH bằng `ORBIT_TEST_REDIS=1`; prefix riêng mỗi lần chạy và chỉ xoá key của chính nó. Đã verify với Redis local: khối live chạy **24 test / 142 assertion** và pass. `RedisStore` cũng chống socket cũ sau khi kết nối lại, reset parser khi reconnect, xoá client khi `AUTH`/`SELECT` lỗi, có `ping()`, và escape ký tự glob trong `keyPrefix` khi dùng `keys()`.

## Phương thức Cache

```typescript
interface CacheService {
  get<T>(key: string): Promise<T | undefined>;
  set<T>(key: string, value: T, ttl?: number): Promise<void>;
  del(key: string): Promise<void>;
  reset(): Promise<void>;
  keys(pattern?: string): Promise<string[]>;
  has(key: string): Promise<boolean>;
  mget<T>(...keys: string[]): Promise<(T | undefined)[]>;
  mset(pairs: Array<{ key: string; value: any; ttl?: number }>): Promise<void>;
  mdel(...keys: string[]): Promise<void>;
  wrap<T>(key: string, fn: () => Promise<T>, ttl?: number): Promise<T>;
  getStore(): CacheStore;
}
```

`get` trả về `undefined` khi không có (không phải `null`). `wrap(key, fn, ttl?)` trả về giá trị đã cache hoặc chạy `fn`, lưu kết quả rồi trả về.

## Xuất khẩu

```typescript
export {
  CacheModule,
  CacheService,
  Cache,
  CacheInterceptor,
  Cacheable,
  CacheEvict,
  CachePut,
  UseCache,
  CacheKey,
  CacheTTL,
  MemoryStore,
  RedisStore,
  CACHE_SERVICE,
  CACHE_MANAGER,
  CACHE_OPTIONS,
  CACHE_KEY_METADATA,
  CACHE_TTL_METADATA,
  CACHE_EVICT_METADATA,
  CACHE_PUT_METADATA,
};
```