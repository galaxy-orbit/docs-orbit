# Quick Start

This guide will help you create your first Orbit application in minutes.

## Prerequisites

Make sure you have [Bun](https://bun.sh) installed:

```bash
curl -fsSL https://bun.sh/install | bash
```

Verify the installation:

```bash
bun --version
# Should output 1.0.0 or higher (Orbit is developed and tested on Bun 1.4.x)
```

## Create New Project

### Using CLI (Recommended)

The fastest way to start is using the Orbit CLI:

```bash
orbit new my-app
cd my-app
bun run dev
```

`orbit new <name>` scaffolds a project with `package.json` (scripts `dev`, `start`, `build`, `test`), `tsconfig.json`, `src/main.ts`, `src/app.module.ts`, `src/app.controller.ts` (API template), `src/app.service.ts` and `src/app.resolver.ts` (GraphQL template), then runs `bun install`. Templates: `api` (default), `graphql`, `microservice` (`orbit new my-app --template graphql`). Use `--skip-install` to skip installing dependencies and `--directory <dir>` for a custom destination.

### Manual Setup

If you prefer to set up manually:

```bash
mkdir my-app && cd my-app
bun init -y

# Install Orbit packages
bun add @galaxy-stack/orbit-core @galaxy-stack/orbit-common reflect-metadata

# Install dev dependencies
bun add -d typescript @types/bun
```

Create `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "esModuleInterop": true,
    "strict": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "skipLibCheck": true
  }
}
```

Add scripts to `package.json` (or run files directly with `bun run src/main.ts`):

```json
{
  "scripts": {
    "dev": "bun run --watch src/main.ts",
    "start": "bun run src/main.ts",
    "build": "bun build src/main.ts --outdir dist --target bun",
    "test": "bun test"
  }
}
```

## Your First Application

Create `src/main.ts`:

```typescript
import 'reflect-metadata';
import { BunFactory, Module, Controller, Get, Injectable } from '@galaxy-stack/orbit-core';

// 1. Create a service
@Injectable()
class AppService {
  getHello(): string {
    return 'Hello Orbit!';
  }
}

// 2. Create a controller
@Controller()
class AppController {
  constructor(private appService: AppService) {}

  @Get()
  getHello() {
    return { message: this.appService.getHello() };
  }

  @Get('health')
  health() {
    return { status: 'ok' };
  }
}

// 3. Create the root module
@Module({
  controllers: [AppController],
  providers: [AppService],
})
class AppModule {}

// 4. Bootstrap the application
async function bootstrap() {
  const app = await BunFactory.create(AppModule);
  await app.listen(3000);
  console.log('🚀 Server running at http://localhost:3000');
}

bootstrap();
```

`BunFactory` is an alias of `OrbitFactory`; `GalaxyFactory` is kept as a deprecated alias. `BunFactory.create(AppModule, options)` accepts `{ port?, hostname?, logger?, cors?, security?, render? }`.

Run the application:

```bash
bun run src/main.ts
# or: bun run dev (uses the scaffolded script with --watch)
```

Test it:

```bash
curl http://localhost:3000
# {"message":"Hello Orbit!"}

curl http://localhost:3000/health
# {"status":"ok"}
```

## Adding More Features

### Add a User Module

```typescript
// src/users/user.service.ts
import { Injectable } from '@galaxy-stack/orbit-core';

interface User {
  id: number;
  name: string;
  email: string;
}

@Injectable()
export class UserService {
  private users: User[] = [
    { id: 1, name: 'John Doe', email: 'john@example.com' },
    { id: 2, name: 'Jane Doe', email: 'jane@example.com' },
  ];

  findAll(): User[] {
    return this.users;
  }

  findOne(id: number): User | undefined {
    return this.users.find(u => u.id === id);
  }

  create(data: Omit<User, 'id'>): User {
    const user = { id: this.users.length + 1, ...data };
    this.users.push(user);
    return user;
  }
}
```

```typescript
// src/users/user.controller.ts
import { Controller, Get, Post, Param, Body } from '@galaxy-stack/orbit-core';
import { UserService } from './user.service';

@Controller('users')
export class UserController {
  constructor(private userService: UserService) {}

  @Get()
  findAll() {
    return this.userService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.userService.findOne(parseInt(id, 10));
  }

  @Post()
  create(@Body() body: { name: string; email: string }) {
    return this.userService.create(body);
  }
}
```

```typescript
// src/users/user.module.ts
import { Module } from '@galaxy-stack/orbit-core';
import { UserController } from './user.controller';
import { UserService } from './user.service';

@Module({
  controllers: [UserController],
  providers: [UserService],
  exports: [UserService],
})
export class UserModule {}
```

Update your root module:

```typescript
// src/main.ts
@Module({
  imports: [UserModule],
  controllers: [AppController],
  providers: [AppService],
})
class AppModule {}
```

### Add Validation

```bash
bun add @galaxy-stack/orbit-validation zod
```

```typescript
import { z } from 'zod';
import { Controller, Post, Body, UsePipes } from '@galaxy-stack/orbit-core';
import { ZodValidationPipe } from '@galaxy-stack/orbit-validation';

const CreateUserSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email(),
});

@Controller('users')
export class UserController {
  @Post()
  @UsePipes(new ZodValidationPipe(CreateUserSchema, 'body'))
  create(@Body() body: z.infer<typeof CreateUserSchema>) {
    return this.userService.create(body);
  }
}
```

### Add Database

```bash
bun add @galaxy-stack/orbit-database drizzle-orm
```

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { DatabaseModule } from '@galaxy-stack/orbit-database';

@Module({
  imports: [
    DatabaseModule.forRoot({
      type: 'postgres',
      url: process.env.DATABASE_URL,
    }),
  ],
})
class AppModule {}
```

### Add Authentication

```bash
bun add @galaxy-stack/orbit-auth jose
```

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { AuthModule } from '@galaxy-stack/orbit-auth';

@Module({
  imports: [
    AuthModule.forRoot({
      jwt: {
        secret: process.env.JWT_SECRET,
        signOptions: { expiresIn: '1d' },
      },
    }),
  ],
})
class AppModule {}
```

## Project Structure

A typical Orbit project structure:

```text
my-app/
├── src/
│   ├── main.ts              # Application entry point
│   ├── app.module.ts        # Root module
│   ├── app.controller.ts    # Root controller (API template)
│   ├── app.service.ts       # Root service
│   ├── app.resolver.ts      # Root resolver (GraphQL template)
│   ├── app.handler.ts       # Message handler (microservice template)
│   └── users/
│       ├── user.module.ts
│       ├── user.controller.ts
│       ├── user.service.ts
│       └── dto/
│           └── create-user.dto.ts
├── tsconfig.json
├── package.json
└── bun.lock
```

## Development Mode

For hot reload during development:

```bash
orbit dev
# or
bun --watch run src/main.ts
```

`orbit dev` runs `bun run --watch` on `src/main.ts` (or `--entry <file>`) through the CLI; `orbit build` bundles with `bun build --target bun` into `dist/`.

## Next Steps

- Learn about [Modules](/guide/modules) for organizing your code
- Understand [Dependency Injection](/guide/dependency-injection)
- Add [Guards](/guide/guards) for authentication
- Integrate a [Database](/guide/database)
- See the [CLI reference](/ecosystem/cli) for all commands
