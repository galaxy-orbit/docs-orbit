# @galaxy-stack/orbit-http-client

HTTP client có kiểu — fetch wrapper với retry, timeout, interceptor. Tương đương `@nestjs/axios`.

```bash
bun add @galaxy-stack/orbit-http-client
```

## Sử dụng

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

Các phương thức `get`, `post`, `put`, `patch`, `delete`, `request` đều trả về `HttpResponse<T> = { ok, status, headers: Headers, data: T, raw: Response }`. Phản hồi non-2xx ném `HttpError` (có `status`, `response`, `data`) khi bật `throwOnError` (mặc định `true`).

Tính năng: tuần tự hóa/parse JSON, query params, interceptor request/response (`addRequestInterceptor`, `addResponseInterceptor` hoặc qua `requestInterceptors`/`responseInterceptors`), retry backoff lũy thừa (5xx + 429), timeout qua AbortController, tùy chọn `throwOnError`.

`HttpClientModule.forRoot(options)` / `forRootAsync({ useFactory, inject? })` — tùy chọn: `baseUrl`, `defaultHeaders`, `timeoutMs`, `retries`, `retryDelayMs`, `requestInterceptors`, `responseInterceptors`, `throwOnError`. Token: `HTTP_CLIENT`, `HTTP_CLIENT_OPTIONS`.
