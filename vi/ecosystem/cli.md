# Orbit CLI

Giao diện dòng lệnh chính thức của Orbit: tạo dự án, sinh mã, bọc lệnh dev/build/test và công cụ di chuyển NestJS.

`@galaxy-stack/orbit-cli` là CLI **chỉ chạy trên Bun** — dùng `Bun.spawn`, `Bun.Transpiler` và `fs/promises.exists`; Node không được hỗ trợ làm runtime. Binary phát hành là `./dist/index.js` với shebang `#!/usr/bin/env bun`.

## Cài đặt

```bash
# Cài trong dự án
bun add -d @galaxy-stack/orbit-cli

# Hoặc cài toàn cục
bun add -g @galaxy-stack/orbit-cli

# Chạy không cần cài
bunx @galaxy-stack/orbit-cli <command>
# sau khi cài trong dự án:
./node_modules/.bin/orbit <command>
```

## Tham chiếu nhanh

| Lệnh | Mô tả |
|------|-------|
| `orbit new <name>` | Tạo dự án mới (template `api`, `graphql`, `microservice`) |
| `orbit generate <schematic> <name>` | Sinh thành phần |
| `orbit dev` | Chạy `bun run --watch` trên file entry |
| `orbit build` | Đóng gói bằng `bun build --target bun` |
| `orbit test` | Bọc `bun test` |
| `orbit migrate [path]` | Di chuyển dự án NestJS (lệnh con `analyze`, `imports`) |
| `orbit info` | In phiên bản CLI, Bun, OS/arch và mặc định |

## Tạo dự án

```bash
orbit new my-app
cd my-app
bun run dev
```

Tùy chọn:

| Tùy chọn | Mô tả |
|---|---|
| `-d, --directory <directory>` | Thư mục đích (mặc định `<name>`) |
| `-t, --template <template>` | `api` (mặc định) \| `graphql` \| `microservice`. Giá trị khác thoát lỗi trước khi ghi file. |
| `--skip-install` | Không chạy `bun install` sau khi tạo |

Alias: `orbit n`.

Mỗi template ghi:

- **api** — `src/main.ts`, `src/app.module.ts`, `src/app.controller.ts`, `src/app.service.ts`; `GET /` trả JSON chào.
- **graphql** — `src/main.ts`, `src/app.module.ts`, `src/app.resolver.ts`. Module dựng schema với `GraphQLModule.forRoot({ path: '/graphql', playground, introspection, security: { maxDepth: 10, maxComplexity: 1000, maxAliases: 30 }, resolvers: [AppResolver] })`; `main.ts` resolve `GraphQLHandler` từ container và chuyển request `/graphql` tới đó (GraphQLModule không tự mount HTTP). Playground và introspection bị tắt khi `NODE_ENV=production`.
- **microservice** — `src/main.ts`, `src/app.module.ts`, `src/app.handler.ts`, `src/app.service.ts`. Import `@galaxy-stack/orbit-microservices-tcp` để đăng ký transport, tạo server TCP bằng `MicroserviceFactory.create({ transport: Transport.TCP, options })` và gắn `AppHandler`.

Mọi template cũng ghi `package.json` (script `dev`, `start`, `build`, `test`), `tsconfig.json` (decorator + `emitDecoratorMetadata`), `.gitignore` và `README.md`. Dải phụ thuộc trong `package.json` được resolve từ registry (dist-tag `latest`) lúc tạo dự án với fallback cố định khi offline trong `src/utils/orbit-versions.ts` (CLI 0.1.20: `@galaxy-stack/orbit-core ^0.4.1`, `@galaxy-stack/orbit-common ^0.3.0`, `@galaxy-stack/orbit-graphql ^0.1.18`, `@galaxy-stack/orbit-microservices ^0.1.12`, `@galaxy-stack/orbit-microservices-tcp ^0.1.11`), nên dự án mới không bao giờ trỏ vào số phiên bản cũ. `src/main.ts` sinh ra có sẵn gợi ý dạng comment cho API versioning (`app.enableVersioning()`, mặc định URI versioning với prefix `v`, kèm ví dụ `VersioningType.HEADER`) và global prefix (`app.setGlobalPrefix('api')`, `{ exclude: ['health'] }`), và `README.md` sinh ra có mục `API Versioning` cùng `Global Prefix` minh họa `@Controller({ version: '1' })`, `@Version('1')` và `VersioningType` từ `@galaxy-stack/orbit-core` — cả hai vẫn tắt theo mặc định.

Bố cục dự án được tạo (template `api`):

```text
my-app/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── app.controller.ts
│   └── app.service.ts
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md
```

## Sinh mã

```bash
orbit g co user            # controller
orbit g s user             # service
orbit g mo user            # module
orbit g gu auth            # guard
orbit g pi validation      # pipe
orbit g in logging         # interceptor
orbit g mi cors            # middleware
orbit g f http-exception   # filter
orbit g res user           # REST resource
orbit g resolver user      # GraphQL resolver
orbit g graphql-resource user        # resolver + service + entity + input + module
orbit g handler user       # microservice handler
orbit g microservice-resource user   # handler + service + module + client
```

Mỗi schematic được ghi thành `src/<kebab-name>/<kebab-name>.<schematic>.ts` (kèm `.spec.ts` trừ khi có `--no-spec`). Schematic `resolver` cũng ghi `<name>.service.ts`, `<name>.entity.ts` và `<name>.input.ts` (resolver template import chúng). Schematic dạng resource ghi nhiều file:

- `resource` — `<name>.controller.ts`, `<name>.service.ts`, `<name>.module.ts`, `<name>.dto.ts`
- `graphql-resource` — `<name>.resolver.ts`, `<name>.service.ts`, `<name>.entity.ts`, `<name>.input.ts`, `<name>.module.ts`
- `microservice-resource` — `<name>.handler.ts`, `<name>.service.ts`, `<name>.module.ts`, `<name>.client.ts`

Template `filter` bảo vệ `catch()` bằng `instanceof HttpException` và trả `undefined` nếu không khớp, nên nó chọn lọc ngay cả khi core đang cài bỏ qua metadata `@Catch`. Spec sinh ra là test dựng tối giản (spec controller dùng service stub, spec resolver stub service được inject). File đã tồn tại không bao giờ bị ghi đè — bị bỏ qua với `SKIP <path> (already exists)`.

### Tùy chọn

| Tùy chọn | Mô tả |
|---|---|
| `-p, --path <path>` | Thư mục đích (mặc định `src`) |
| `--flat` | Ghi file trực tiếp vào `--path` thay vì `<path>/<name>/` (áp dụng cho mọi schematic, kể cả resource nhiều file) |
| `--no-spec` | Không sinh `.spec.ts` |
| `-d, --dry-run` | In các file và thay đổi module dự kiến, không ghi |
| `--skip-import` | Không sửa file module gần nhất |
| `-m, --module <module>` | File module cần cập nhật |

Generator tự import lớp mới vào `*.module.ts` gần nhất (hoặc file truyền qua `-m`; resource được thêm vào `imports` của module gốc). File đã tồn tại bị bỏ qua, không ghi đè. Mã sinh ra dùng cách chia package đã phát hành: decorator route và pipe từ `@galaxy-stack/orbit-core`, decorator tham số/phương thức và `Catch` từ `@galaxy-stack/orbit-common`, decorator GraphQL từ `@galaxy-stack/orbit-graphql`, decorator microservice từ `@galaxy-stack/orbit-microservices`.

## Máy chủ phát triển

```bash
orbit dev
orbit dev --port 3000
orbit dev --entry src/main.ts
orbit dev --transpile     # transpile một lần bằng Bun.Transpiler và báo thời gian
```

Chạy `bun run --watch <entry>` với stdio kế thừa; `--port` đặt `process.env.PORT`. Không có cờ `--watch` — watch mode là mặc định. Alias: `orbit d`.

## Xây dựng

```bash
orbit build
orbit build --minify
orbit build --entry src/main.ts --outdir dist
```

Chạy `bun build <entry> --outdir <outdir> --target bun` (`--minify` thêm `--minify`). Target cố định là Bun. Tùy chọn: `-e, --entry`, `-o, --outdir`, `--minify`. Alias: `orbit b`.

## Kiểm thử

```bash
orbit test
orbit test --watch
orbit test --coverage
orbit test --pattern user
```

Bọc `bun test` và trả đúng exit code. Tùy chọn: `-w, --watch`, `-c, --coverage`, `-p, --pattern <pattern>`. Alias: `orbit t`.

## Công cụ di chuyển NestJS

CLI có công cụ di chuyển để chuyển dự án NestJS sang Orbit.

### Phân tích dự án

```bash
orbit migrate analyze ./my-nestjs-app
```

Hiển thị phụ thuộc NestJS và tương đương Orbit, số file cần xử lý, các mục cần xem xét thủ công (TypeORM, Passport, bcrypt, …) và tổng quan tương thích.

### Di chuyển toàn bộ

```bash
orbit migrate ./my-nestjs-app --dry-run      # xem trước, không ghi hay tạo backup
orbit migrate ./my-nestjs-app                # áp dụng
orbit migrate ./my-nestjs-app --skip-backup  # không tạo file *.bak
orbit migrate ./my-nestjs-app --verbose
```

### Chỉ di chuyển import

```bash
orbit migrate imports ./my-nestjs-app
orbit migrate imports ./my-nestjs-app --dry-run
```

### Những gì được di chuyển

Công cụ viết lại:

- Import `@nestjs/*` thành `@galaxy-stack/orbit-*` (`@nestjs/common` tách thành core + common; adapter platform map sang `@galaxy-stack/orbit-platform-bun`; `@nestjs/testing` → `@galaxy-stack/orbit-testing`; `@nestjs/cqrs` → `@galaxy-stack/orbit-cqrs`; `@nestjs/mapped-types` → `@galaxy-stack/orbit-mapped-types`). Helper mapped-type của Swagger (`PartialType`, `PickType`, `OmitType`, `IntersectionType`) được tách khỏi `@nestjs/swagger` sang `@galaxy-stack/orbit-mapped-types`; import namespace của `@nestjs/cqrs`, `@nestjs/mapped-types` hoặc `@nestjs/swagger` được map kèm cảnh báo rằng không phải mọi symbol đều có trong package Orbit.
- **Symbol không có tương đương Orbit được báo chứ không âm thầm bỏ**: lớp CQRS `Command`/`Query` (dùng lớp thường implement `ICommand`/`IQuery`), `AsyncContext`, `Publishable`, `WithAggregateRoot`, `InvalidEventsHandlerException` (Orbit export số ít `InvalidEventHandlerException`), `DeepPartialType`/`DeepPartial`, `getSchemaPath`, `ApiExtraModels` (truyền `extraModels` vào `SwaggerModule.createDocument`), helper class-validator của mapped-types, và decorator Swagger mà `orbit-swagger` không export. Symbol bị bỏ được liệt kê trong comment tại chỗ import và trong cảnh báo theo file; `CqrsModuleOptions` được giữ kèm cảnh báo khác dạng (Orbit chỉ nhận `{ handlers?, sagas?, global? }`). `setGlobalPrefix(...)` giờ **được hỗ trợ** bởi Orbit (`app.setGlobalPrefix(prefix, { exclude })`, cùng thứ tự ghép route NestJS) và được giữ nguyên thay vì cảnh báo — cũng như định tuyến theo Host (`@Controller({ host })`, `@Get({ path, host })`, `@HostParam`), vòng tròn DI với `@Inject(forwardRef(() => X))` (constructor hoặc property) và dạng viết tắt pipe ở tham số (`@Body(pipe)`, `@Body({ pipes, schema })`, `@Query(pipe)`).
- `NestFactory.create` thành `OrbitFactory.create` (đổi tên import, bỏ tham số generic); `NestFactory.createMicroservice` và `createApplicationContext` được báo kèm thay thế thật (`MicroserviceFactory.create`, hoặc `OrbitFactory.create` + `app.close()`).
- `bcrypt.hash` / `bcrypt.compare` thành `Bun.password.hash` / `Bun.password.verify`.
- `AuthGuard('jwt')` thành `JwtAuthGuard` do DI cung cấp từ `@galaxy-stack/orbit-auth` (đổi tên import `AuthGuard` nếu không còn dùng), kèm cảnh báo cấu hình `AuthModule.forRoot({ jwt: { secret } })`; `JwtAuthGuard` đọc `Authorization: Bearer <token>`, thực thi `@Public()` / `@Roles()`, và `UnauthorizedException` / `ForbiddenException` được pipeline core map thành 401/403, không cần filter. Strategy không phải JWT được cảnh báo cần guard tự viết (không có `LocalAuthGuard`).
- Kiểu platform `NestExpressApplication` / `NestFastifyApplication` thành `OrbitApplication`.
- `package.json` (thêm `@galaxy-stack/orbit-*`, bỏ `@nestjs/cli` / `@nestjs/schematics`, đổi `@nestjs/testing` sang `@galaxy-stack/orbit-testing`; thêm `reflect-metadata ^0.2.2` chỉ khi có phụ thuộc Nest bị xoá; `@nestjs/typeorm` / `@nestjs/mongoose` / `@nestjs/sequelize` được giữ lại và cảnh báo cần xem xét thủ công; dự án không có phụ thuộc NestJS được giữ nguyên) và import bootstrap trong `src/main.ts`.
- Sao lưu file đã sửa thành `<file>.bak` trừ khi có `--skip-backup`; chấp nhận đường dẫn tương đối hoặc tuyệt đối.

`orbit migrate` **không** viết lại module, controller, DTO hay code database, và **không** ghi file hướng dẫn migration — nó in cảnh báo theo từng file (thêm `--verbose` để liệt kê mọi file và thay đổi). Import `@nestjs/common` được tách tự động: decorator route/DI (`Controller`, `Get`, `Module`, `Injectable`, `Inject`, `Optional`, `Scope`, ...) **và symbol API versioning** (`Version`, `VERSION_NEUTRAL`, `VersioningType`, `VersioningOptions`; `Version`/`VERSION_NEUTRAL` cũng có trong `@galaxy-stack/orbit-common` nhưng type versioning chỉ có ở core) sang `@galaxy-stack/orbit-core`, còn decorator tham số/phương thức, enhancer, ngoại lệ và `Catch` sang `@galaxy-stack/orbit-common`. Cảnh báo `@InjectRepository` dạy đúng constructor DI (`@InjectRepository(Entity)` + `DatabaseModule.forFeature([Entity], tableMap)` / `getRepositoryToken(Entity)`, orbit-database 0.1.13+; trang trí property chỉ ghi metadata), và `orbit migrate analyze` cũng flag `CqrsModule`, lớp CQRS `Command`/`Query`, helper chỉ có ở NestJS và helper mapped-type của Swagger. `setGlobalPrefix` cùng các API NestJS mới được hỗ trợ khác không còn bị flag. Code throttler được giữ nguyên khi migrate (import `@nestjs/throttler` được viết lại thành `@galaxy-stack/orbit-throttler`) nhưng các khác biệt ngữ nghĩa thật sự sẽ có cảnh báo trong `orbit migrate` và được `orbit migrate analyze` tóm tắt: giá trị `ttl`/`blockDuration` dạng mili-giây (kể cả số học `15 * 60 * 1000`; file gốc Nest cảnh báo từ ≥ 1000, file Orbit đã migrate chỉ cảnh báo bội số của 60000 nên 60/300/3600 vẫn sạch), import helper thời gian NestJS (`seconds()`/`minutes()`/`hours()`/`days()`/`weeks()` không được export — dùng giây trực tiếp), tùy chọn `generateKey` hoặc override kiểu Nest trên guard so với `keyGenerator(context, suffix?)` (key của Orbit đọc được, không băm SHA-256), `setHeaders` (tùy chọn `boolean` của NestJS; Orbit luôn ghi header), `ThrottlerStorageService` hoặc `ThrottlerStorage`/`storage: new CustomX` tùy chỉnh (dùng `ThrottlerMemoryStorage`/`ThrottlerRedisStorage` hoặc contract storage của Orbit), và các export `@nestjs/throttler` mà Orbit không có (`InjectThrottlerOptions`, `InjectThrottlerStorage`, `throttlerMessage`, `getOptionsToken`, `getStorageToken`, `DEFAULT_SWEEP_INTERVAL`, một số type alias).

### Các mục cần xem xét thủ công

| Mẫu | Hành động đề xuất |
|-----|-------------------|
| TypeORM | Chuyển sang Drizzle ORM với `@galaxy-stack/orbit-database`; `@InjectRepository(Entity)` nay hoạt động như decorator tham số constructor (orbit-database 0.1.13+), nên constructor repository kiểu TypeORM giữ nguyên dạng — `getRepositoryToken(Entity)` / `REPOSITORY_<Entity>` là cách thủ công tương đương |
| Mongoose | Chuyển sang Drizzle ORM |
| PassportStrategy | Dùng guard của `@galaxy-stack/orbit-auth` |
| class-validator | Dùng Zod với `@galaxy-stack/orbit-validation` |
| Kiểu đặc thù platform | Đã xem xét đổi sang `OrbitApplication` / `Bun.serve` |

### Bước sau di chuyển

1. `bun install`
2. Đảm bảo `tsconfig.json` bật `experimentalDecorators` và `emitDecoratorMetadata`
3. `bun run dev` (hoặc `orbit dev`)
4. `bun test`

### Ví dụ di chuyển

```typescript
// Trước (NestJS)
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';

@Module({
  imports: [
    ConfigModule.forRoot(),
    TypeOrmModule.forRoot({...}),
  ],
})
export class AppModule {}

// Sau (Orbit)
import { Module } from '@galaxy-stack/orbit-core';
import { ConfigModule } from '@galaxy-stack/orbit-config';
import { DatabaseModule } from '@galaxy-stack/orbit-database';

@Module({
  imports: [
    ConfigModule.forRoot(),
    DatabaseModule.forRoot({...}),
  ],
})
export class AppModule {}
```

```typescript
// Trước (NestJS + Passport)
import { UseGuards } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@UseGuards(AuthGuard('jwt'))
@Controller('users')
export class UsersController {}

// Sau (Orbit)
import { UseGuards } from '@galaxy-stack/orbit-core';
import { JwtAuthGuard } from '@galaxy-stack/orbit-auth';

@UseGuards(JwtAuthGuard)
@Controller('users')
export class UsersController {}
```

Xem [Hướng dẫn di chuyển](/vi/guide/migration) để biết thêm chi tiết và [@galaxy-stack/orbit-cli](/vi/packages/cli) cho tài liệu tham khảo package.

## Phát hành & yêu cầu

`@galaxy-stack/orbit-cli` nằm ở repository riêng [`galaxy-orbit/orbit-cli`](https://github.com/galaxy-orbit/orbit-cli) (dòng hiện tại **0.1.20**): push lên `main` sẽ chạy `.github/workflows/publish.yml`, version changeset đang chờ (`bunx changeset version`), commit bump trở lại, rồi xuất bản bằng `bunx changeset publish` qua npm OIDC trusted publishing (`id-token: write`, `NPM_CONFIG_PROVENANCE: true`) — không cần `NPM_TOKEN`. Monorepo `galaxy-orbit/packages` là workspace phát triển của các package framework và không phải nguồn phát hành CLI; xem [Phát hành & xuất bản](/vi/guide/architecture#phat-hanh-xuat-ban) cho luồng phát hành package.

Chỉ Bun — CLI và mọi dự án được tạo đều nhắm tới Bun. Bộ benchmark nằm trong [repo orbit-cli](https://github.com/galaxy-orbit/orbit-cli) (`benchmarks/`) và không thuộc package CLI phát hành.
