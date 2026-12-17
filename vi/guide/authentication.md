# Xác thực

Orbit cung cấp xác thực JWT với băm mật khẩu gốc qua `@galaxy-stack/orbit-auth`.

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
        signOptions: { expiresIn: '7d' },
      },
    }),
  ],
})
export class AppModule {}
```

`AuthModule.forRoot(options?)` / `forRootAsync({ imports?, useFactory, inject?, isGlobal? })` cung cấp và export `JwtService`, `PasswordService`, `AuthGuard` và `JwtAuthGuard`. `AuthModuleOptions`: `{ jwt?, password?, guard?, isGlobal? }` (xem thêm [@galaxy-stack/orbit-auth](/vi/packages/auth)).

## Băm mật khẩu

`PasswordService` dùng API mật khẩu gốc của Bun (`Bun.password`, bcrypt mặc định; Argon2 khi có):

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

## Dịch vụ JWT

`JwtService` yêu cầu gói `jose` lúc chạy; `sign`/`verify`/`decode` đều trả về Promise:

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

## Guard xác thực

Dùng `JwtAuthGuard` có sẵn (không cần tự viết lại). `@UseGuards` import từ core; guard đọc `Authorization: Bearer <token>`, gắn payload vào `request.user`, và hỗ trợ `@Public()` / `@Roles()`:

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

Có thể khởi tạo độc lập: `new JwtAuthGuard({ secret: process.env.JWT_SECRET })`, `new JwtAuthGuard(jwtService)`, hoặc `new JwtAuthGuard({ jwtService, extractToken, validateUser })`. Từ chối sẽ ném `UnauthorizedException` (401) hoặc `ForbiddenException` (403).

## Decorator người dùng hiện tại

`CurrentUser` của `orbit-auth` dùng `createParamDecorator`; truyền tên thuộc tính để lấy một trường:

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

## Token làm mới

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
      throw new UnauthorizedException('Token làm mới không hợp lệ');
    }

    const user = await this.userService.findOne(payload.sub);
    return this.generateTokens(user);
  }
}
```

## Controller xác thực

```typescript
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

`JwtAuthGuard`, `@Public()`, `@Roles()` và `@CurrentUser()` cũng hoạt động trên resolver và subscription GraphQL: đăng ký `{ provide: APP_GUARD, useExisting: JwtAuthGuard }` và gắn decorator trực tiếp lên resolver (xem [Guard và interceptor GraphQL](/vi/guide/graphql#guard-va-interceptor)). Với subscription WebSocket, trả context có `request` mang header Authorization từ `onConnect`.

Xem [Phân quyền](/vi/guide/authorization) cho vai trò và quyền, và [@galaxy-stack/orbit-auth](/vi/packages/auth) cho API đầy đủ.
