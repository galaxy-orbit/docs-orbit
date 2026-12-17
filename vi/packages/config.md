# @galaxy-stack/orbit-config

Quản lý cấu hình với tải biến môi trường, profile và xác thực Zod.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-config
```

## Sử dụng cơ bản

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ConfigModule, ConfigService } from '@galaxy-stack/orbit-config';

@Module({
  imports: [
    ConfigModule.forRoot({
      envFilePath: '.env',
      isGlobal: true, // mặc định false
    }),
  ],
})
export class AppModule {}
```

`ConfigModule.forRoot(options?)` tải file env và biến môi trường process/Bun, rồi cung cấp/xuất `ConfigService`, `CONFIGURATION_TOKEN` và `CONFIG_PROFILE`. `ConfigModule.forFeature(factory)` cung cấp token factory cho cấu hình cục bộ của feature.

`ConfigModuleOptions`: `isGlobal?`, `envFilePath?: string | string[]`, `ignoreEnvFile?`, `ignoreEnvVars?`, `validate?`, `validationSchema?` (Zod), `validationOptions?: { allowUnknown?, abortEarly? }`, `load?: Array<() => config>`, `expandVariables?`, `profile?`, `profilePrefix?`, `profiles?`.

## API ConfigService

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { ConfigService } from '@galaxy-stack/orbit-config';

@Injectable()
export class AppService {
  constructor(private config: ConfigService) {}

  getPort(): number {
    return this.config.get<number>('PORT', 3000);
  }

  getDatabaseUrl(): string {
    return this.config.getOrThrow<string>('DATABASE_URL');
  }

  mutate(): void {
    this.config.set('FEATURE_FLAG', true); // ghi đè giá trị lúc chạy
    this.config.setEnableCache(true);      // cache kết quả get() trong bộ nhớ
  }
}
```

Phương thức: `get<T>(path, defaultValue?)`, `getOrThrow<T>(path)`, `getProfile()`, `isProfile(...profiles)`, `isDevelopment()` / `isProduction()` / `isStaging()` / `isTest()`, `set(path, value)`, `setEnableCache(enabled)`. Tra cứu chấp nhận đường dẫn có dấu chấm (vd `database.host`), khoá phẳng, và fallback sang tên env UPPER_SNAKE của đường dẫn.

## Xác thực Zod

```typescript
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
});

@Module({
  imports: [
    ConfigModule.forRoot({
      validationSchema: envSchema, // schema Zod; xác thực sau env + load
    }),
  ],
})
export class AppModule {}
```

Bạn cũng có thể truyền hàm `validate: (config) => config`; nếu có cả hai, `validate` chạy trước rồi `validationSchema` xác thực kết quả. Lỗi xác thực ném `Configuration validation failed: ...`.

## Không gian tên cấu hình

```typescript
// config/database.config.ts
import { registerAs } from '@galaxy-stack/orbit-config';

export default registerAs('database', () => ({
  host: process.env.DB_HOST,
  port: parseInt(process.env.DB_PORT, 10),
  name: process.env.DB_NAME,
}));

@Module({
  imports: [
    ConfigModule.forRoot({
      load: [databaseConfig],
    }),
  ],
})
export class AppModule {}

// Sử dụng
const host = this.config.get<string>('database.host');
```

`registerAs(namespace, factory)` gắn thuộc tính `KEY` để object được lồng dưới `namespace` (không dùng `registerAs` thì object `load` được merge phẳng). Loader dạng `() => ({ database: {...} })` cũng hoạt động với `get('database.host')`.

## Profile

```typescript
ConfigModule.forRoot({
  profile: 'production', // mặc định theo NODE_ENV/BUN_ENV hoặc 'development'
  profilePrefix: '.env',
  profiles: {
    production: {
      load: [() => ({ logLevel: 'error' })],
    },
  },
})
```

Profile đang hoạt động chọn các file env `.env`, `.env.<profile>` (bí danh dev/prod), `.env.local` và `.env.<profile>.local`, và bật các factory `load` theo profile.

## Nhiều file .env & mở rộng biến

```typescript
ConfigModule.forRoot({
  envFilePath: ['.env.local', '.env'],
  expandVariables: true, // phân giải tham chiếu ${VAR}
})
```

Khi truyền `envFilePath`, các file được tải theo thứ tự (file sau ghi đè file trước); biến môi trường process/Bun được merge lên trên trừ khi bật `ignoreEnvVars`.

## Xuất khẩu

```typescript
export {
  ConfigModule,
  ConfigService,
  registerAs,
  CONFIG_OPTIONS,
  CONFIGURATION_TOKEN,
  CONFIGURATION_SERVICE_TOKEN,
  CONFIG_PROFILE,
  type ConfigModuleOptions,
  type ConfigProfile,
  type ConfigFactory,
  type ConfigNamespace,
  type ProfileConfig,
};
```
