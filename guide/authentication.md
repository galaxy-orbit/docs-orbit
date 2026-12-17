# Authentication

Orbit provides JWT authentication with native password hashing through `@galaxy-stack/orbit-auth`.

## Installation

```bash
bun add @galaxy-stack/orbit-auth
```

`jose` is required at runtime for signing/verifying tokens (`bun add jose`).

## Setup

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { AuthModule } from '@galaxy-stack/orbit-auth';

@Module({
  imports: [
    AuthModule.forRoot({
      jwt: {
        secret: process.env.JWT_SECRET,
        signOptions: { expiresIn: '7d' },
      },
    }),
  ],
})
export class AppModule {}
```

`AuthModule.forRoot(options?)` / `forRootAsync({ imports?, useFactory, inject?, isGlobal? })` provide and export `JwtService`, `PasswordService`, `AuthGuard` and `JwtAuthGuard` (global by default). `AuthModuleOptions`: `{ jwt?, password?, guard?, isGlobal? }` — see [@galaxy-stack/orbit-auth](/packages/auth) for all options. `JwtModule.register(options)` / `registerAsync(...)` are available for JWT-only modules.

## Password Hashing

`PasswordService` uses Bun's native password API (`Bun.password`, bcrypt by default; Argon2 when available):

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { PasswordService } from '@galaxy-stack/orbit-auth';

@Injectable()
export class UserService {
  constructor(private passwordService: PasswordService) {}

  async register(email: string, password: string) {
    const hashedPassword = await this.passwordService.hash(password);
    return this.userRepository.create({ email, password: hashedPassword });
  }

  async validateUser(email: string, password: string) {
    const user = await this.userRepository.findByEmail(email);
    if (!user) return null;

    const isValid = await this.passwordService.verify(password, user.password);
    if (!isValid) return null;

    return user;
  }
}
```

`hash(password, options?)`, `verify(password, hash)` and `needsRehash(hash, options?)` all return Promises.

## JWT Service

`JwtService` requires `jose` at runtime; `sign`/`verify`/`decode` all return Promises:

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { JwtService } from '@galaxy-stack/orbit-auth';

@Injectable()
export class AuthService {
  constructor(private jwtService: JwtService) {}

  async login(user: User) {
    const payload = { sub: user.id, email: user.email };
    return {
      accessToken: await this.jwtService.sign(payload),
    };
  }

  async validateToken(token: string) {
    return this.jwtService.verify(token);
  }
}
```

Methods: `sign(payload, options?)`, `signAsync(payload, options?)`, `verify<T>(token, options?)`, `verifyAsync<T>(token, options?)`, `decode<T>(token)` → `Promise<T | null>`.

## Auth Guard

Use the built-in `JwtAuthGuard` (no need to write your own). `@UseGuards` comes from core; the guard reads `Authorization: Bearer <token>`, attaches the payload to `request.user`, and supports `@Public()` / `@Roles()`:

```typescript
import { Controller, Get, UseGuards } from '@galaxy-stack/orbit-core';
import { JwtAuthGuard, CurrentUser, Public, type JwtPayload } from '@galaxy-stack/orbit-auth';

@Controller('profile')
@UseGuards(JwtAuthGuard)
export class ProfileController {
  @Get()
  me(@CurrentUser() user: JwtPayload) {
    return user;
  }

  @Public()
  @Get('health')
  health() {
    return { ok: true };
  }
}
```

You can also construct it standalone: `new JwtAuthGuard({ secret: process.env.JWT_SECRET })`, `new JwtAuthGuard(jwtService)`, or `new JwtAuthGuard({ jwtService, extractToken, validateUser })`. Rejections throw `UnauthorizedException` (401) or `ForbiddenException` (403).

## Current User Decorator

`CurrentUser` from `orbit-auth` is built with `createParamDecorator`; pass a property name to extract a single field:

```typescript
import { Controller, Get, UseGuards } from '@galaxy-stack/orbit-core';
import { JwtAuthGuard, CurrentUser } from '@galaxy-stack/orbit-auth';

@Controller('profile')
@UseGuards(JwtAuthGuard)
export class ProfileController {
  @Get()
  getProfile(@CurrentUser() user: User) {
    return user;
  }

  @Get('email')
  getEmail(@CurrentUser('email') email: string) {
    return { email };
  }
}
```

## Refresh Tokens

```typescript
@Injectable()
export class AuthService {
  async generateTokens(user: User) {
    const [accessToken, refreshToken] = await Promise.all([
      this.jwtService.sign({ sub: user.id }, { expiresIn: '15m' }),
      this.jwtService.sign({ sub: user.id, type: 'refresh' }, { expiresIn: '7d' }),
    ]);

    return { accessToken, refreshToken };
  }

  async refreshTokens(refreshToken: string) {
    const payload = await this.jwtService.verify(refreshToken);

    if (payload.type !== 'refresh') {
      throw new UnauthorizedException('Invalid refresh token');
    }

    const user = await this.userService.findOne(payload.sub);
    return this.generateTokens(user);
  }
}
```


## Auth Controller

```typescript
import { Controller, Get, Post, Body, UseGuards } from '@galaxy-stack/orbit-core';
import { JwtAuthGuard, CurrentUser } from '@galaxy-stack/orbit-auth';

@Controller('auth')
export class AuthController {
  constructor(private authService: AuthService) {}

  @Post('register')
  register(@Body() dto: RegisterDto) {
    return this.authService.register(dto);
  }

  @Post('login')
  login(@Body() dto: LoginDto) {
    return this.authService.login(dto);
  }

  @Post('refresh')
  refresh(@Body() dto: RefreshDto) {
    return this.authService.refreshTokens(dto.refreshToken);
  }

  @Get('me')
  @UseGuards(JwtAuthGuard)
  me(@CurrentUser() user: User) {
    return user;
  }
}
```

`JwtAuthGuard`, `@Public()`, `@Roles()` and `@CurrentUser()` also work on GraphQL resolvers and subscriptions: register `{ provide: APP_GUARD, useExisting: JwtAuthGuard }` and decorate resolvers directly (see [GraphQL guards and interceptors](/guide/graphql#guards-and-interceptors)). For WebSocket subscriptions, return a context with a `request` carrying the Authorization header from `onConnect`.

See [Authorization](/guide/authorization) for roles and permissions, and [@galaxy-stack/orbit-auth](/packages/auth) for the full API.