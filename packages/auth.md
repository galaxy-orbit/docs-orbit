# @galaxy-stack/orbit-auth

JWT authentication and password hashing using Bun's native capabilities.

## Installation

```bash
bun add @galaxy-stack/orbit-auth
```

## Setup

```typescript
import { Module } from '@galaxy-stack/orbit-core';
import { AuthModule } from '@galaxy-stack/orbit-auth';

@Module({
  imports: [
    AuthModule.forRoot({
      jwt: {
        secret: process.env.JWT_SECRET,
        signOptions: { algorithm: 'HS256', expiresIn: '7d' },
        verifyOptions: { issuer: 'my-app' },
      },
      password: { algorithm: 'argon2id' },
      guard: {
        // optional: custom token extraction / user lookup
        // extractToken: (req) => req.headers.get('x-api-key'),
        // validateUser: async (payload) => usersService.findById(payload.sub),
      },
      isGlobal: true, // default true
    }),
  ],
})
export class AppModule {}
```

`AuthModule.forRoot(options?)` (and `forRootAsync({ imports?, useFactory, inject?, isGlobal? })`) provides and exports `JwtService`, `PasswordService`, `AuthGuard` and `JwtAuthGuard`. `JwtModule.register(options)` / `registerAsync(...)` are also available for JWT-only modules.

`AuthModuleOptions`: `{ jwt?: JwtModuleOptions, password?: PasswordHashOptions, guard?: Omit<AuthGuardOptions, 'jwtService'>, isGlobal? }`. `JwtModuleOptions`: `{ secret?, publicKey?, privateKey?, signOptions?, verifyOptions? }`; `signOptions` accepts `algorithm`, `expiresIn`, `issuer`, `audience`, `subject`, `jwtid`, `notBefore`; `verifyOptions` accepts `algorithms`, `issuer`, `audience`, `subject`, `clockTolerance`, `maxTokenAge`. The `jose` package is required at runtime for signing/verifying.

## Password Hashing

`PasswordService` hashes with Bun's native password API (`Bun.password`, bcrypt by default; Argon2 when available):

```typescript
import { Injectable } from '@galaxy-stack/orbit-core';
import { PasswordService } from '@galaxy-stack/orbit-auth';

@Injectable()
export class UserService {
  constructor(private passwordService: PasswordService) {}

  async register(email: string, password: string) {
    const hash = await this.passwordService.hash(password);
    return this.userRepository.create({ email, password: hash });
  }

  async validatePassword(plaintext: string, hash: string): Promise<boolean> {
    return this.passwordService.verify(plaintext, hash);
  }
}
```

`PasswordHashOptions`: `{ algorithm?: 'bcrypt' | 'argon2id' | 'argon2d' | 'argon2i', memoryCost?, timeCost? }`. `hash(password, options?)` and `verify(password, hash)` both return Promises; `needsRehash(hash, options?)` reports whether an existing hash uses outdated parameters.

## JWT Service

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
      expiresIn: '7d',
    };
  }

  async validateToken(token: string) {
    try {
      return await this.jwtService.verify(token);
    } catch {
      throw new UnauthorizedException('Invalid token');
    }
  }

  async decode(token: string) {
    return this.jwtService.decode(token);
  }
}
```

`JwtService` methods: `sign(payload, options?)`, `verify<T>(token, options?)`, `decode<T>(token)`, `signAsync(payload, options?)`, `verifyAsync<T>(token, options?)` — all async (return Promises; `decode` returns `T | null`).

### Sign Options

```typescript
await jwtService.sign(payload, {
  expiresIn: '1h',        // or number in seconds
  issuer: 'my-app',
  audience: 'my-api',
  subject: user.id,
  notBefore: '10s',       // token not valid before 10 seconds
});
```

### Verify Options

```typescript
await jwtService.verify(token, {
  issuer: 'my-app',
  audience: 'my-api',
  clockTolerance: 60,     // 60 seconds tolerance
});
```

## JwtAuthGuard

Use the built-in guard (registered by `AuthModule.forRoot`):

```typescript
import { Controller, Get, UseGuards } from '@galaxy-stack/orbit-core';
import { JwtAuthGuard, CurrentUser, Roles, Public, type JwtPayload } from '@galaxy-stack/orbit-auth';

@Controller('profile')
@UseGuards(JwtAuthGuard)
export class ProfileController {
  @Get()
  me(@CurrentUser() user: JwtPayload) {
    return user;
  }

  @Get('email')
  email(@CurrentUser('email') email: string) {
    return { email };
  }

  @Public()
  @Get('health')
  health() {
    return { ok: true };
  }

  @Roles('admin')
  @Get('admin')
  adminOnly() {
    return { secret: true };
  }
}
```

`JwtAuthGuard` reads the `Authorization: Bearer <token>` header from the request (Web `Request` or plain mock objects), verifies it with `JwtService`, attaches the payload to `request.user`, and enforces `@Public()` / `@Roles(...)`. Rejections throw `UnauthorizedException` (401) or `ForbiddenException` (403).

Standalone construction is supported too:

```typescript
import { JwtAuthGuard } from '@galaxy-stack/orbit-auth';

const guard = new JwtAuthGuard({ secret: process.env.JWT_SECRET });
// or: new JwtAuthGuard(jwtService)
// or: new JwtAuthGuard({ jwtService, extractToken, validateUser })
```

`JwtAuthGuardOptions`: `{ jwtService?, secret?, publicKey?, privateKey?, signOptions?, verifyOptions?, extractToken?, validateUser? }`. `AuthGuard` is the underlying class (`new AuthGuard({ jwtService, extractToken?, validateUser? })`); `JwtAuthGuard` accepts `JwtAuthGuardOptions | JwtService`.

## Refresh Tokens

```typescript
@Injectable()
export class AuthService {
  async generateTokenPair(user: User) {
    const [accessToken, refreshToken] = await Promise.all([
      this.jwtService.sign(
        { sub: user.id, type: 'access' },
        { expiresIn: '15m' }
      ),
      this.jwtService.sign(
        { sub: user.id, type: 'refresh' },
        { expiresIn: '7d' }
      ),
    ]);

    return { accessToken, refreshToken };
  }

  async refresh(refreshToken: string) {
    const payload = await this.jwtService.verify(refreshToken);
    
    if (payload.type !== 'refresh') {
      throw new UnauthorizedException('Invalid refresh token');
    }

    const user = await this.userService.findById(payload.sub);
    return this.generateTokenPair(user);
  }
}
```

## Decorators

`CurrentUser` is a param decorator backed by `createParamDecorator`; pass a property name to pluck a field: `@CurrentUser('id')`. `Public()` and `Roles(...roles)` can be applied at class or method level.

```typescript
import { CurrentUser, Public, Roles } from '@galaxy-stack/orbit-auth';

@Controller('users')
export class UsersController {
  @Get('me')
  me(@CurrentUser() user: JwtPayload) {
    return user;
  }
}
```

## Exports

```typescript
export {
  AuthModule,
  JwtModule,
  JwtService,
  PasswordService,
  AuthGuard,
  JwtAuthGuard,
  CurrentUser,
  Public,
  Roles,
  UnauthorizedException,
  ForbiddenException,
  AUTH_GUARD,
  AUTH_MODULE_OPTIONS,
  JWT_SERVICE,
  JWT_OPTIONS,
  PASSWORD_SERVICE,
  CURRENT_USER_METADATA,
  PUBLIC_METADATA,
  ROLES_METADATA,
};
```
