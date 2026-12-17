# @galaxy-stack/orbit-http-client

Typed HTTP client — fetch wrapper with retries, timeouts, interceptors. Equivalent of `@nestjs/axios`.

```bash
bun add @galaxy-stack/orbit-http-client
```

## Usage

```ts
import { Module, Injectable } from '@galaxy-stack/orbit-core';
import { HttpClientModule, HttpClient } from '@galaxy-stack/orbit-http-client';

@Module({
  imports: [HttpClientModule.forRoot({ baseUrl: 'https://api.example.com', retries: 2, timeoutMs: 5000 })],
})
export class AppModule {}

@Injectable()
export class UsersClient {
  constructor(private http: HttpClient) {}

  async list() {
    const res = await this.http.get<User[]>('/users', { query: { page: 1 } });
    return res.data;
  }

  async create(name: string) {
    await this.http.post('/users', { name: 'orbit' });
  }
}
```

Methods `get`, `post`, `put`, `patch`, `delete`, `request` all resolve to `HttpResponse<T> = { ok, status, headers: Headers, data: T, raw: Response }`. Non-2xx responses throw `HttpError` (with `status`, `response`, `data`) when `throwOnError` is enabled (default `true`).

Features: JSON serialization/parsing, query params, request/response interceptors (`addRequestInterceptor`, `addResponseInterceptor` or via `requestInterceptors`/`responseInterceptors`), exponential-backoff retries (5xx + 429), timeout via AbortController, `throwOnError` toggle.

`HttpClientModule.forRoot(options)` / `forRootAsync({ useFactory, inject? })` — options: `baseUrl`, `defaultHeaders`, `timeoutMs`, `retries`, `retryDelayMs`, `requestInterceptors`, `responseInterceptors`, `throwOnError`. Tokens: `HTTP_CLIENT`, `HTTP_CLIENT_OPTIONS`.
