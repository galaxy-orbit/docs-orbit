# @galaxy-stack/orbit-auth

Xác thực JWT và băm mật khẩu bằng khả năng gốc của Bun.

## Cài đặt

```bash
bun add @galaxy-stack/orbit-auth
```

## Thiết lập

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
        // tùy chọn: trích xuất token / tra cứu người dùng tùy chỉnh
        // extractToken: (req) => req.headers.get('x-api-key'),
        // validateUser: async (payload) => usersService.findById(payload.sub),
      },
      isGlobal: true, // mặc định true
    }),
  ],
})
export class AppModule {}
```

`AuthModule.forRoot(options?)` (và `forRootAsync({ imports?, useFactory, inject?, isGlobal? })`) cung cấp và export `JwtService`, `PasswordService`, `AuthGuard` và `JwtAuthGuard`. Ngoài ra có `JwtModule.register(options)` / `registerAsync(...)` cho module chỉ dùng JWT.

`AuthModuleOptions`: `{ jwt?: JwtModuleOptions, password?: PasswordHashOptions, guard?: Omit<AuthGuardOptions, 'jwtService'>, isGlobal? }`. `JwtModuleOptions`: `{ secret?, publicKey?, privateKey?, signOptions?, verifyOptions? }`; `signOptions` nhận `algorithm`, `expiresIn`, `issuer`, `audience`, `subject`, `jwtid`, `notBefore`; `verifyOptions` nhận `algorithms`, `issuer`, `audience`, `subject`, `clockTolerance`, `maxTokenAge`. Gói `jose` cần có lúc chạy để ký/xác minh.

## Băm mật khẩu

`PasswordService` băm bằng API mật khẩu gốc của Bun (`Bun.password`, mặc định bcrypt; Argon2 khi có sẵn):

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

`PasswordHashOptions`: `{ algorithm?: 'bcrypt' | 'argon2id' | 'argon2d' | 'argon2i', memoryCost?, timeCost? }`. `hash(password, options?)` và `verify(password, hash)` đều trả về Promise; `needsRehash(hash, options?)` cho biết hash hiện tại có dùng tham số cũ hay không.

## Dịch vụ JWT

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

Phương thức `JwtService`: `sign(payload, options?)`, `verify<T>(token, options?)`, `decode<T>(token)`, `signAsync(payload, options?)`, `verifyAsync<T>(token, options?)` — tất cả đều async (trả về Promise; `decode` trả về `T | null`).

### Tùy chọn ký

```typescript
await jwtService.sign(payload, {
  expiresIn: '1h',        // hoặc số giây
  issuer: 'my-app',
  audience: 'my-api',
  subject: user.id,
  notBefore: '10s',       // token chưa hợp lệ trước 10 giây
});
```

### Tùy chọn xác minh

```typescript
await jwtService.verify(token, {
  issuer: 'my-app',
  audience: 'my-api',
  clockTolerance: 60,     // dung sai 60 giây
});
```

## JwtAuthGuard

Dùng guard có sẵn (được `AuthModule.forRoot` đăng ký):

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

`JwtAuthGuard` đọc header `Authorization: Bearer <token>` từ request (`Request` Web hoặc object mock thường), xác minh bằng `JwtService`, gắn payload vào `request.user` và thực thi `@Public()` / `@Roles(...)`. Khi từ chối sẽ ném `UnauthorizedException` (401) hoặc `ForbiddenException` (403).

Cũng hỗ trợ khởi tạo độc lập:

```typescript
import { JwtAuthGuard } from '@galaxy-stack/orbit-auth';

const guard = new JwtAuthGuard({ secret: process.env.JWT_SECRET });
// hoặc: new JwtAuthGuard(jwtService)
// hoặc: new JwtAuthGuard({ jwtService, extractToken, validateUser })
```

`JwtAuthGuardOptions`: `{ jwtService?, secret?, publicKey?, privateKey?, signOptions?, verifyOptions?, extractToken?, validateUser? }`. `AuthGuard` là lớp cơ sở (`new AuthGuard({ jwtService, extractToken?, validateUser? })`); `JwtAuthGuard` nhận `JwtAuthGuardOptions | JwtService`.

## Refresh Token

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

## Decorator

`CurrentUser` là param decorator dựa trên `createParamDecorator`; truyền tên thuộc tính để lấy một trường: `@CurrentUser('id')`. `Public()` và `Roles(...roles)` áp dụng được ở cấp lớp hoặc phương thức.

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

## Xuất khẩu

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
