# Bộ nhớ đệm

Orbit cung cấp bộ nhớ đệm linh hoạt với lưu trữ bộ nhớ và Redis.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-cache
```

## Thiết lập

### Bộ nhớ đệm

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { CacheModule } from '@galaxy-stack/orbit-cache';

@Module({
  imports: [
    CacheModule.register({
      store: 'memory',
      ttl: 300, // 5 phút
      max: 1000, // Số mục tối đa
    }),
  ],
})
export class AppModule {}
```

### Bộ nhớ đệm Redis

```typescript
@Module({
  imports: [
    CacheModule.register({
      store: 'redis',
      host: 'localhost',
      port: 6379,
      ttl: 300,
    }),
  ],
})
export class AppModule {}
```

`CacheModule.register(options?)` (alias `CacheModule.forRoot(options?)`) cũng có `registerAsync({ imports?, useFactory, inject?, isGlobal? })`. Module cung cấp và export `CACHE_SERVICE`, `CACHE_MANAGER`, `CacheService` (alias `Cache`) và `CacheInterceptor`. `CacheModuleOptions`: `store?: CacheStore | 'memory' | 'redis'`, `ttl?`, `max?`, `host?`, `port?`, `password?`, `db?`, `url?` (`redis://[:password@]host:port[/db]`), `keyPrefix?`, `isGlobal?` (module **không** global trừ khi bạn truyền `isGlobal: true`).

`RedisStore` dùng parser RESP2 tăng dần (an toàn khi phân mảnh/gộp gói), chạy `AUTH`/`SELECT` khi kết nối, gắn `keyPrefix` cho mọi lệnh, bỏ prefix khi trả `keys()`, và nhận `commandTimeoutMs?` (mặc định 5000). `MemoryStore` hỗ trợ `max` (LRU) và glob `keys()` `*`/`?` với ký tự regex coi là literal, kèm `cleanup()`/`size()`.

::: info Test Redis live
`RedisStore` được unit test trên socket RESP giả **và** có khối test Redis thật trong `packages/cache/src/stores/redis.store.test.ts`. Khối live tự bỏ qua khi Redis không truy cập được (gate TCP PING nhanh), mặc định dùng `redis://127.0.0.1:6379/15` (db 15 dành riêng, không `FLUSHDB`, prefix riêng mỗi lần chạy, chỉ xoá key của chính nó), đổi được bằng `ORBIT_TEST_REDIS_URL=redis://[:pass@]host:port/db`; `ORBIT_TEST_REDIS=0` ép bỏ qua và `ORBIT_TEST_REDIS=1` ép bật cho server cần AUTH. `RedisStore` có thêm `ping()` và chống socket cũ sau khi kết nối lại. Đã verify với Redis local: khối live chạy **24 test / 142 assertion** và pass.

## Sử dụng dịch vụ bộ nhớ đệm

```typescript
import { Injectable, Inject } from '@galaxy-stack/orbit-core';
import { CacheService, CACHE_MANAGER } from '@galaxy-stack/orbit-cache';

@Injectable()
export class UserService {
  constructor(@Inject(CACHE_MANAGER) private cache: CacheService) {}

  async findOne(id: string) {
    const cacheKey = `user:${id}`;
    
    // Thử từ bộ nhớ đệm trước
    const cached = await this.cache.get<User>(cacheKey);
    if (cached) return cached;

    // Lấy từ cơ sở dữ liệu
    const user = await this.userRepository.findOne(id);
    
    // Lưu vào bộ nhớ đệm
    await this.cache.set(cacheKey, user, 300);
    
    return user;
  }

  async update(id: string, data: UpdateUserDto) {
    const user = await this.userRepository.update(id, data);
    
    // Hủy bộ nhớ đệm
    await this.cache.del(`user:${id}`);
    
    return user;
  }
}
```

`CACHE_MANAGER` là chuỗi `'CACHE_MANAGER'` (tương thích NestJS) và resolve tới cùng instance `CacheService` như `CACHE_SERVICE` (một Symbol). `get` trả về `undefined` khi không có; `set(key, value, ttl?)` nhận TTL tính bằng giây; `del(key)` chỉ xoá một khoá.

## Decorator bộ nhớ đệm

Các decorator chỉ ghi metadata; `CacheInterceptor` đọc metadata đó khi chạy:

```typescript
import { Cacheable, CacheEvict, CachePut, CacheTTL } from '@galaxy-stack/orbit-cache';

@Injectable()
export class ProductService {
  @Cacheable({ key: 'products', ttl: 600 })
  findAll() {
    return this.productRepository.findAll();
  }

  @Cacheable({ key: (request: Request) => `product:${new URL(request.url).pathname}`, ttl: 300 })
  findOne(id: string) {
    return this.productRepository.findOne(id);
  }

  @CacheEvict('products') // xoá products:GET:/products và cả họ products:*
  update(id: string, data: UpdateProductDto) {
    return this.productRepository.update(id, data);
  }

  @CacheEvict('products')
  remove(id: string) {
    return this.productRepository.remove(id);
  }
}
```

- `@Cacheable({ key, ttl })` là alias của `@UseCache({ key, ttl })` và đặt metadata get-cache.
- `@CacheKey(key)` và `@CacheTTL(ttl)` đặt key/TTL cho cache đọc.
- `@CacheEvict(key | keys | { key })` ghi các key cần xoá; `@CachePut(key | { key })` ghi key để lưu kết quả handler.
- Khi không có `key`, decorator không tạo metadata có ý nghĩa — hãy luôn truyền `key`.

::: info Cách suy khoá cache
Trong request Orbit thật, `context.getArgs()` là `[request, orbitResponse, next]` — giá trị tham số của handler **không** nằm trong mảng đó. `CacheInterceptor` suy khoá như sau:

- **`@CacheKey('product')` tĩnh được scope theo URL**: khoá entry là `<base>:<METHOD>:<pathname><search>` — vd. `GET /products/1` → `product:GET:/products/1`, `GET /products/1?x=1` → `product:GET:/products/1?x=1`. Tách theo URL là tự động (đã kiểm chứng: `/p/1` và `/p/2` có entry riêng). `GET /products` không tham số thành `products:GET:/products`.
- **Hàm key** `(…args) => string` nhận `(request, response, next)`, **không phải** tham số handler, và chuỗi trả về được dùng **nguyên văn** (không thêm hậu tố). Hãy dựng key từ URL hoặc thuộc tính request: `@CacheKey((request: Request) => 'product:' + new URL(request.url).pathname)`.
- **`@CacheEvict`** với key tĩnh `base` xoá đúng khoá `base` cộng toàn bộ họ `base:*` (mọi method/URL), và key wildcard như `'product:*'` được mở rộng qua `keys()` + `mdel()`. Đã kiểm chứng: `@CacheEvict('product')` xoá cả `product:GET:/p/1` lẫn `product:GET:/p/2`.
- **`@CachePut`** dùng cùng cách suy khoá như `@CacheKey` (key tĩnh thành `<base>:<METHOD>:<pathname><search>`, hàm key nguyên văn). Vì scope gồm method + path, `@CachePut('product')` trên `POST /products/:id` ghi vào `product:POST:/products/<id>` và **không** được handler `GET /products/:id` keyed `product` đọc — hãy dùng chung hàm key (nguyên văn) khi hai route cần đọc/ghi cùng entry, hoặc dựa vào `@CacheEvict('product')` xoá cả họ.
- Interceptor là `CacheInterceptor` từ `@galaxy-stack/orbit-cache` (không phải core), được resolve qua DI khi import `CacheModule`.
- Context mock/unit mà `getArgs()` không có Web `Request` giữ hành vi cũ: key tĩnh thêm hậu tố hash args, hàm key nhận args thô.

::: warning Chuyển từ ≤ 0.1.10
`orbit-cache` 0.1.11 đưa vào key tĩnh scope theo URL. Ở **0.1.10 trở về trước**, `@CacheKey('product')` tĩnh luôn được lưu dưới `product:<hash-args>` (hash của `getArgs()`); 0.1.11 đọc `product:GET:/products/1`, nên entry ghi trước khi nâng cấp sẽ không được tra theo key mới. Hãy xoá cache hoặc chạy `@CacheEvict('product')` / `cache.del(...)` một lần sau khi nâng cấp (hoặc dùng hàm key — nguyên văn ở mọi phiên bản). Hậu tố hash args cũ chỉ còn cho context không phải HTTP (không có Web `Request`).
:::

## Interceptor bộ nhớ đệm

Tự động bộ nhớ đệm các yêu cầu qua `CacheInterceptor` (lấy từ DI hoặc truyền instance). `UseInterceptors`/controller đến từ `@galaxy-stack/orbit-core`:

```typescript
import { Controller, Get, UseInterceptors } from '@galaxy-stack/orbit-core';
import { CacheInterceptor, CacheTTL, CacheKey } from '@galaxy-stack/orbit-cache';

@Controller('products')
@UseInterceptors(CacheInterceptor)
export class ProductController {
  @Get()
  @CacheKey('products')
  @CacheTTL(600)
  findAll() {
    return this.productService.findAll();
  }

  @Get(':id')
  @CacheKey('product')
  @CacheTTL(300)
  findOne(@Param('id') id: string) {
    return this.productService.findOne(id);
  }
}
```

`CacheInterceptor` cần `CacheService`; nó được đăng ký sẵn khi import `CacheModule.register(...)`. Xoá cache chạy trước handler, lưu cache chạy sau handler; có thể kết hợp `@CacheEvict` + `@CachePut` trên cùng phương thức.

## Mẫu bộ nhớ đệm

### Cache-Aside

```typescript
async getData(key: string) {
  let data = await this.cache.get(key);
  
  if (!data) {
    data = await this.fetchFromDb(key);
    await this.cache.set(key, data, 300);
  }
  
  return data;
}
```

Hoặc dùng gọn với `wrap`:

```typescript
const data = await this.cache.wrap('key', () => this.fetchFromDb(key), 300);
```

### Write-Through

```typescript
async updateData(key: string, value: any) {
  await this.updateDb(key, value);
  await this.cache.set(key, value, 300);
}
```

### Write-Behind

```typescript
async updateData(key: string, value: any) {
  await this.cache.set(key, value, 300);
  this.queue.add({ key, value }); // Ghi DB bất đồng bộ
}
```

## Hủy bộ nhớ đệm

```typescript
// Xóa một khóa
await cache.del('user:123');

// Xóa nhiều khóa
await cache.mdel('user:123', 'user:456');

// Xóa tất cả bộ nhớ đệm
await cache.reset();

// Hủy theo mẫu (lấy danh sách khoá rồi xoá)
const keys = await cache.keys('user:*');
if (keys.length > 0) await cache.mdel(...keys);

// Kiểm tra tồn tại
if (await cache.has('user:123')) { /* ... */ }

// Đọc/ghi nhiều khoá
const [a, b] = await cache.mget('k1', 'k2');
await cache.mset([{ key: 'k1', value: 1, ttl: 60 }, { key: 'k2', value: 2 }]);
```

## Chiến lược TTL

```typescript
// TTL ngắn cho dữ liệu thay đổi thường xuyên
@Cacheable({ key: 'users', ttl: 60 }) // 1 phút

// TTL trung bình cho dữ liệu bán tĩnh
@Cacheable({ key: 'products', ttl: 3600 }) // 1 giờ

// TTL dài cho dữ liệu tĩnh
@Cacheable({ key: 'catalog', ttl: 86400 }) // 24 giờ
```
