# Configuration

Environment-based configuration with `@galaxy-stack/orbit-config`.

## Setup

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ConfigModule } from '@galaxy-stack/orbit-config';

@Module({
  imports: [
    ConfigModule.forRoot({
      envFilePath: '.env',
      isGlobal: true, // default false — enable to avoid re-importing
    }),
  ],
})
export class AppModule {}
```

## Using ConfigService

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

Methods: `get(path, defaultValue?)`, `getOrThrow(path)`, `set(path, value)`, `setEnableCache(bool)`, `getProfile()`, `isProfile(...profiles)`, `isDevelopment()`, `isProduction()`, `isStaging()`, `isTest()`. There is no `has()` — use `get(path) !== undefined`.

## Typed Configuration (Zod)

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
      validationSchema: configSchema, // validated after env + load
      // or: validate: (config) => configSchema.parse(config),
    }),
  ],
})
export class AppModule {}
```

`validationSchema` accepts a Zod schema; failures throw `Configuration validation failed: ...`. If both `validate` and `validationSchema` are given, `validate` runs first and Zod validates its result. `validationOptions`: `{ allowUnknown?, abortEarly? }`.

## Configuration Namespaces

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

// Usage
const dbHost = this.config.get<string>('database.host');
```

## Profiles

```typescript
ConfigModule.forRoot({
  profile: 'production', // defaults to NODE_ENV/BUN_ENV or 'development'
  profilePrefix: '.env',
  profiles: {
    production: {
      load: [() => ({ logLevel: 'error' })],
    },
  },
})
```

## Environment Expansion

```bash
# .env
BASE_URL=https://api.example.com
API_URL=${BASE_URL}/v1
CALLBACK_URL=${BASE_URL}/auth/callback
```

Enable `expandVariables: true` to resolve `${VAR}` references. When `envFilePath` is an array, later files override earlier ones; process/Bun environment variables are merged on top unless `ignoreEnvVars: true`. `ConfigModule.forFeature(factory)` registers an extra namespace; `registerAs` creates a namespaced factory.
