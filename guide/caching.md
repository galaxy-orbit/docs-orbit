# Caching

Orbit provides flexible caching with memory and Redis stores via `@galaxy-stack/orbit-cache`.

## Installation

```bash
bun add @galaxy-stack/orbit-cache
```

## Setup

### Memory Cache

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { CacheModule } from '@galaxy-stack/orbit-cache';

@Module({
  imports: [
    CacheModule.register({
      store: 'memory',
      ttl: 300, // 5 minutes (seconds)
      max: 1000, // Max items
    }),
  ],
})
export class AppModule {}
```

### Redis Cache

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

`CacheModule.register(options?)` (alias `forRoot(options?)`) also has `registerAsync({ imports?, useFactory, inject?, isGlobal? })`. The module provides and exports `CACHE_SERVICE`, `CACHE_MANAGER`, `CacheService` (alias `Cache`) and `CacheInterceptor`. `CacheModuleOptions`: `store?: CacheStore | 'memory' | 'redis'`, `ttl?`, `max?`, `host?`, `port?`, `password?`, `db?`, `url?` (`redis://[:password@]host:port[/db]`), `keyPrefix?`, `isGlobal?` (module is **not** global unless you pass `isGlobal: true`).

`RedisStore` uses an incremental RESP2 parser (fragmentation/coalescing safe), runs `AUTH`/`SELECT` on connect, applies `keyPrefix` to every command, strips it from `keys()` results, and accepts `commandTimeoutMs?` (default 5000). `MemoryStore` supports `max` (LRU) and `keys()` globs `*`/`?` with regex metacharacters treated literally, plus `cleanup()`/`size()`.

::: info Redis live tests
`RedisStore` is unit-tested against a fake RESP socket **and** by a live Redis block in `packages/cache/src/stores/redis.store.test.ts`. The live block auto-skips when Redis is unreachable (fast TCP PING gate), uses `redis://127.0.0.1:6379/15` by default (db 15 reserved, no `FLUSHDB`, unique per-run prefix, only its own keys deleted), and can be pointed elsewhere with `ORBIT_TEST_REDIS_URL=redis://[:pass@]host:port/db`; `ORBIT_TEST_REDIS=0` force-skips and `ORBIT_TEST_REDIS=1` force-enables for AUTH servers. `RedisStore` now exposes `ping()` and guards against stale sockets after a reconnect. Verified against a local Redis: the live block runs **24 tests / 142 assertions** and passes.

## Using Cache Service

```typescript
import { Injectable, Inject } from '@galaxy-stack/orbit-core';
import { CacheService, CACHE_MANAGER } from '@galaxy-stack/orbit-cache';

@Injectable()
export class UserService {
  constructor(@Inject(CACHE_MANAGER) private cache: CacheService) {}

  async findOne(id: string) {
    const cacheKey = `user:${id}`;

    // Try cache first
    const cached = await this.cache.get<User>(cacheKey);
    if (cached) return cached;

    // Fetch from database
    const user = await this.userRepository.findOne(id);

    // Store in cache
    await this.cache.set(cacheKey, user, 300);

    return user;
  }

  async update(id: string, data: UpdateUserDto) {
    const user = await this.userRepository.update(id, data);

    // Invalidate cache
    await this.cache.del(`user:${id}`);

    return user;
  }
}
```

`CACHE_MANAGER` is the string `'CACHE_MANAGER'` (NestJS-compatible) and resolves to the same `CacheService` instance as `CACHE_SERVICE` (a Symbol). `get` returns `undefined` when missing; `set(key, value, ttl?)` takes TTL in seconds; `del(key)` deletes one key; `wrap(key, fn, ttl?)` reads or computes-and-stores.

## Decorator-Based Caching

Decorators only record metadata; `CacheInterceptor` reads it at runtime:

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

  @CacheEvict('products') // clears products:GET:/products and the whole products:* family
  update(id: string, data: UpdateProductDto) {
    return this.productRepository.update(id, data);
  }

  @CacheEvict('products')
  remove(id: string) {
    return this.productRepository.remove(id);
  }
}
```

- `@Cacheable({ key, ttl })` is an alias of `@UseCache({ key, ttl })` and sets get-cache metadata
- `@CacheKey(key)` and `@CacheTTL(ttl)` set the key/TTL for the cache read
- `@CacheEvict(key | keys | { key })` records keys to delete; `@CachePut(key | { key })` records the key to store the handler result
- Without `key` the decorator creates no meaningful metadata — always pass `key`

::: info How cache keys are derived
In a real Orbit request `context.getArgs()` is `[request, orbitResponse, next]` — the handler's parameter values are **not** in that array. `CacheInterceptor` derives keys as follows:

- **Static `@CacheKey('product')` is URL-scoped**: the entry key is `<base>:<METHOD>:<pathname><search>` — e.g. `GET /products/1` → `product:GET:/products/1`, `GET /products/1?x=1` → `product:GET:/products/1?x=1`. Per-URL isolation is automatic (verified: `/p/1` and `/p/2` get separate entries). A parameterless `GET /products` becomes `products:GET:/products`.
- **Function keys** `(…args) => string` receive `(request, response, next)`, **not** the handler parameters, and the returned string is used **verbatim** (no suffix). Build keys from the URL or any request property: `@CacheKey((request: Request) => 'product:' + new URL(request.url).pathname)`.
- **`@CacheEvict`** with a static key `base` deletes the exact `base` key plus the whole `base:*` family (all methods/URLs), and wildcard keys such as `'product:*'` are expanded via `keys()` + `mdel()`. Verified: `@CacheEvict('product')` removed both `product:GET:/p/1` and `product:GET:/p/2`.
- **`@CachePut`** uses the same derivation as `@CacheKey` (static keys become `<base>:<METHOD>:<pathname><search>`, function keys are verbatim). Because the scope includes the method and path, a `@CachePut('product')` on `POST /products/:id` stores under `product:POST:/products/<id>` and is **not** read by a `GET /products/:id` handler keyed `product:GET:/products/<id>` — use a shared function key (verbatim) when two routes must read/write the same entry, or rely on `@CacheEvict('product')` family invalidation.
- The interceptor is `CacheInterceptor` from `@galaxy-stack/orbit-cache` (not core), resolved through DI when `CacheModule` is imported.
- Unit-mock contexts whose `getArgs()` contain no Web `Request` keep the legacy behaviour: static keys get an argument hash suffix and function keys receive the raw args.

::: warning Migration from ≤ 0.1.10
`orbit-cache` 0.1.11 introduced the URL-scoped static key. In **0.1.10 and earlier**, a static `@CacheKey('product')` was stored under `product:<arg-hash>` (a hash of `getArgs()`); 0.1.11 reads `product:GET:/products/1` instead, so entries written before the upgrade are no longer found by the new lookup. Flush the cache or run `@CacheEvict('product')` / `cache.del(...)` once after upgrading (or keep using a function key, which is verbatim in every version). The legacy arg-hash suffix remains only for non-HTTP contexts without a Web `Request`.
:::

## Cache Interceptor

Auto-cache requests through `CacheInterceptor` (from DI or passed as an instance). `UseInterceptors`/`Controller` come from `@galaxy-stack/orbit-core`:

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

`CacheInterceptor` needs `CacheService`; it is registered automatically when you import `CacheModule.register(...)`. Eviction runs before the handler, caching runs after; `@CacheEvict` + `@CachePut` can be combined on the same method.

## Cache Patterns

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

Or with `wrap`:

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
  this.queue.add({ key, value }); // Async DB write
}
```

## Cache Invalidation

```typescript
// Delete a single key
await cache.del('user:123');

// Delete multiple keys
await cache.mdel('user:123', 'user:456');

// Clear all cache
await cache.reset();

// Pattern-based invalidation (list keys, then delete)
const keys = await cache.keys('user:*');
if (keys.length > 0) await cache.mdel(...keys);

// Existence check
if (await cache.has('user:123')) { /* ... */ }

// Read/write multiple keys
const [a, b] = await cache.mget('k1', 'k2');
await cache.mset([{ key: 'k1', value: 1, ttl: 60 }, { key: 'k2', value: 2 }]);
```

There is no `delByPattern` and `del` takes a single key — use `keys(pattern)` + `mdel(...keys)`.

## TTL Strategies

```typescript
// Short TTL for frequently changing data
@Cacheable({ key: 'users', ttl: 60 }) // 1 minute

// Medium TTL for semi-static data
@Cacheable({ key: 'products', ttl: 3600 }) // 1 hour

// Long TTL for static data
@Cacheable({ key: 'catalog', ttl: 86400 }) // 24 hours
```
