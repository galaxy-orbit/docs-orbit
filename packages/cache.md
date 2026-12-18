# @galaxy-stack/orbit-cache

Caching module with Memory and Redis stores.

## Installation

```bash
bun add @galaxy-stack/orbit-cache
```

## Setup

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { CacheModule } from '@galaxy-stack/orbit-cache';

@Module({
  imports: [
    CacheModule.register({
      store: 'memory', // or 'redis' / a CacheStore instance
      ttl: 60,         // default TTL in seconds
      max: 100,        // max entries for MemoryStore
    }),
  ],
})
export class AppModule {}
```

`CacheModule.register(options?)` and its alias `CacheModule.forRoot(options?)` accept `{ store?: 'memory' | 'redis' | CacheStore, ttl?, max?, host?, port?, password?, db?, url?, keyPrefix?, isGlobal? }`. `CacheModule.registerAsync({ imports?, useFactory, inject?, isGlobal? })` and `forRootAsync(...)` are also available. The module provides and exports `CACHE_SERVICE`, `CACHE_MANAGER`, `CacheService` (alias `Cache`) and `CacheInterceptor`; pass `isGlobal: true` if you want to inject `CacheService` from modules that do not import `CacheModule`.

## Using CacheService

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

`CACHE_SERVICE` is a `Symbol('CACHE_SERVICE')`; `CACHE_MANAGER` is the plain string `'CACHE_MANAGER'` (NestJS parity). Both resolve to the same `CacheService` instance, so `@Inject(CACHE_MANAGER)` works whether you import the constant from `orbit-cache` or `orbit-core`. `Cache` is an alias export of `CacheService`.

## @Cacheable Decorator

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

  @CacheEvict('products:all') // clears products:all and products:all:* (all URLs)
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

The decorators only record metadata: `@Cacheable` is an alias of `@UseCache({ key, ttl })`, `@CacheKey(key)` and `@CacheTTL(ttl)` set the get-cache key/TTL, `@CacheEvict(key | keys | { key })` records keys to invalidate before the call, and `@CachePut(key | { key })` records the key to write the handler result to. `CacheInterceptor` (from `@galaxy-stack/orbit-cache`, provided by `CacheModule`) reads this metadata when applied with `@UseInterceptors(CacheInterceptor)`.

Key semantics on real HTTP requests (`getArgs()` is `[request, orbitResponse, next]`):

- **Static keys are URL-scoped** — `@CacheKey('product')` on `GET /products/:id` caches under `product:GET:/products/1`, `product:GET:/products/2`, … (query string included), so per-URL isolation is automatic. A parameterless `GET /products` becomes `products:GET:/products`.
- **Function keys** receive `(request, response, next)` — not the handler parameters — and their returned string is used verbatim. Derive from the URL: `(req: Request) => 'product:' + new URL(req.url).pathname`.
- **`@CacheEvict('base')`** deletes the exact key and the whole `base:*` URL-scoped family; wildcard keys (`'product:*'`) are expanded via `keys()` + `mdel()`. `@CacheEvict` runs before the handler and returns the handler result.
- **`@CachePut`** shares the same derivation; since it includes method + path, a `@CachePut('product')` on `POST /products/:id` writes `product:POST:/products/<id>`, which a `GET` handler keyed `product` will not read. Use a shared function key (verbatim) for cross-route entries, or `@CacheEvict('product')` to clear the family.
- Stacking `@CacheEvict` + `@CachePut` on one handler evicts first and stores the fresh result.
- Unit-mock contexts with no Web `Request` in `getArgs()` keep the legacy arg-hash suffix (static) / raw args (function keys).

::: warning Migration from ≤ 0.1.10
Through 0.1.10 a static `@CacheKey` was always stored as `base:<arg-hash>`. Since 0.1.11 the HTTP key is `base:<METHOD>:<pathname><search>`; pre-upgrade entries (and anything cached under the old arg-hash key) are not read by the new lookup. Flush the store or evict the key family once after upgrading — function keys are verbatim in both versions if you need a version-independent key.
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

`RedisStore` connects lazily on the first operation. It can also be constructed directly: `new RedisStore({ host, port, password, db, url, keyPrefix, ttl, commandTimeoutMs? })` (default command timeout 5000 ms). Options: `{ host?, port?, password?, db?, url? ('redis://[:password@]host:port[/db]'), keyPrefix?, ttl?, commandTimeoutMs? }` — explicit fields win over `url`. It uses an incremental RESP2 parser (fragmentation/coalescing safe), runs `AUTH`/`SELECT` on connect, applies `keyPrefix` to every command and strips it from `keys()` results; `get` returns `undefined` on a miss. `MemoryStore` options are `{ max?, ttl? }`: LRU eviction at `max` entries, `keys()` supports `*`/`?` globs with regex metacharacters treated literally, plus `cleanup()` and `size()`.

::: info Redis live tests
`RedisStore` is covered by unit tests that drive the RESP2 parser and command encoding against a fake socket **and** by a live Redis block in `packages/cache/src/stores/redis.store.test.ts` (lazy connect, `ping()`, db 15 + `keyPrefix` isolation, JSON/unicode/falsy round-trips, TTL expiry, `keys()` globs, `mget`/`mset`/`mdel`, `CacheService.wrap`, `reset()` prefix scoping, 40 concurrent commands, reconnect, bad auth/closed port cleanup, command timeout). The live block skips cleanly when Redis is unreachable (fast TCP PING gate), default `redis://127.0.0.1:6379/15`, override with `ORBIT_TEST_REDIS_URL`, force-skip with `ORBIT_TEST_REDIS=0`, force-enable for AUTH servers with `ORBIT_TEST_REDIS=1`; it uses a unique per-run prefix and deletes only its own keys. Verified against a local Redis: the live block runs **24 tests / 142 assertions** and passes. `RedisStore` also guards against stale sockets after reconnect, resets its parser on reconnect, clears the client when `AUTH`/`SELECT` fails, exposes `ping()`, and escapes glob metacharacters in `keyPrefix` for `keys()`.

## Cache Methods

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

`get` resolves to `undefined` on a miss (not `null`). `wrap(key, fn, ttl?)` returns the cached value or runs `fn`, stores the result and returns it.

## Exports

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