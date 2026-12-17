# Cấu hình

Cấu hình dựa trên môi trường với `@galaxy-stack/orbit-config`.

## Thiết lập

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ConfigModule } from '@galaxy-stack/orbit-config';

@Module({
  imports: [
    ConfigModule.forRoot({
      envFilePath: '.env',
      isGlobal: true, // mặc định false — bật để không phải import lại
    }),
  ],
})
export class AppModule {}
```

## Sử dụng ConfigService

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { ConfigService } from '@galaxy-stack/orbit-config';

@Injectable()
export class DatabaseService {
  constructor(private config: ConfigService) {}

  connect() {
    const url = this.config.get<string>('DATABASE_URL');
    const poolSize = this.config.get<number>('DB_POOL_SIZE', 10);
    const required = this.config.getOrThrow<string>('JWT_SECRET');
  }
}
```

Phương thức: `get(path, defaultValue?)`, `getOrThrow(path)`, `set(path, value)`, `setEnableCache(bool)`, `getProfile()`, `isProfile(...profiles)`, `isDevelopment()`, `isProduction()`, `isStaging()`, `isTest()`. Không có `has()` — dùng `get(path) !== undefined`.

## Cấu hình có kiểu (Zod)

```typescript
import { z } from 'zod';

const configSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  REDIS_URL: z.string().optional(),
});

@Module({
  imports: [
    ConfigModule.forRoot({
      validationSchema: configSchema, // xác thực sau khi tải env + load
      // hoặc: validate: (config) => configSchema.parse(config),
    }),
  ],
})
export class AppModule {}
```

`validationSchema` nhận schema Zod; lỗi ném `Configuration validation failed: ...`. Nếu truyền cả `validate` và `validationSchema`, `validate` chạy trước rồi Zod xác thực kết quả. `validationOptions`: `{ allowUnknown?, abortEarly? }`.

## Không gian tên cấu hình

```typescript
// config/database.config.ts
import { registerAs } from '@galaxy-stack/orbit-config';

export default registerAs('database', () => ({
  host: process.env.DB_HOST || 'localhost',
  port: parseInt(process.env.DB_PORT, 10) || 5432,
  name: process.env.DB_NAME,
}));

@Module({
  imports: [
    ConfigModule.forRoot({
      load: [databaseConfig, redisConfig, authConfig],
    }),
  ],
})
export class AppModule {}

// Sử dụng
const dbHost = this.config.get<string>('database.host');
```

## Profile

```typescript
ConfigModule.forRoot({
  profile: 'production', // mặc định từ NODE_ENV/BUN_ENV hoặc 'development'
  profilePrefix: '.env',
  profiles: {
    production: {
      load: [() => ({ logLevel: 'error' })],
    },
  },
})
```

## Mở rộng môi trường

```bash
# .env
BASE_URL=https://api.example.com
API_URL=${BASE_URL}/v1
CALLBACK_URL=${BASE_URL}/auth/callback
```

Bật `expandVariables: true` để phân giải tham chiếu `${VAR}`. Khi truyền `envFilePath` dạng mảng, file sau ghi đè file trước; biến môi trường process/Bun được merge lên trên trừ khi `ignoreEnvVars: true`. `ConfigModule.forFeature(factory)` đăng ký thêm một namespace; `ConfigModule.registerAs`/`registerAs` tạo factory namespace.
