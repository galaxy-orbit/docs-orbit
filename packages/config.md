# @galaxy-stack/orbit-config

Configuration management with environment variable loading, profiles and Zod validation.

## Installation

```bash
bun add @galaxy-stack/orbit-config
```

## Basic Usage

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { ConfigModule, ConfigService } from '@galaxy-stack/orbit-config';

@Module({
  imports: [
    ConfigModule.forRoot({
      envFilePath: '.env',
      isGlobal: true, // default false
    }),
  ],
})
export class AppModule {}
```

`ConfigModule.forRoot(options?)` loads env files and process/Bun env vars, then provides/exports `ConfigService`, `CONFIGURATION_TOKEN` and `CONFIG_PROFILE`. `ConfigModule.forFeature(factory)` provides a factory token for feature-local config.

`ConfigModuleOptions`: `isGlobal?`, `envFilePath?: string | string[]`, `ignoreEnvFile?`, `ignoreEnvVars?`, `validate?`, `validationSchema?` (Zod), `validationOptions?: { allowUnknown?, abortEarly? }`, `load?: Array<() => config>`, `expandVariables?`, `profile?`, `profilePrefix?`, `profiles?`.

## ConfigService API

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
    this.config.set('FEATURE_FLAG', true); // overrides runtime value
    this.config.setEnableCache(true);      // cache get() lookups in memory
  }
}
```

Methods: `get<T>(path, defaultValue?)`, `getOrThrow<T>(path)`, `getProfile()`, `isProfile(...profiles)`, `isDevelopment()` / `isProduction()` / `isStaging()` / `isTest()`, `set(path, value)`, `setEnableCache(enabled)`. Lookups accept dotted paths (e.g. `database.host`), flat keys, and fall back to the UPPER_SNAKE env name of the path.

## Zod Validation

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
      validationSchema: envSchema, // Zod schema; validated after env + load
    }),
  ],
})
export class AppModule {}
```

You can also pass a custom `validate: (config) => config` function; when both are present, `validate` runs first and `validationSchema` validates its result. Validation failures throw `Configuration validation failed: ...`.

## Configuration Namespaces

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

// Usage
const host = this.config.get<string>('database.host');
```

`registerAs(namespace, factory)` attaches a `KEY` property so the loaded object is nested under `namespace` (without `registerAs`, `load` objects are merged flat). A plain `() => ({ database: {...} })` loader also works with dotted `get('database.host')`.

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

The active profile selects env files `.env`, `.env.<profile>` (dev/prod aliases), `.env.local` and `.env.<profile>.local`, and enables per-profile `load` factories.

## Multiple .env Files & Expansion

```typescript
ConfigModule.forRoot({
  envFilePath: ['.env.local', '.env'],
  expandVariables: true, // resolves ${VAR} references
})
```

When `envFilePath` is provided, files are loaded in order (later entries override earlier ones); process/Bun env vars are merged on top unless `ignoreEnvVars` is set.

## Exports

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
