# @galaxy-stack/orbit-cli

Công cụ dòng lệnh để tạo dự án, sinh mã, bọc lệnh dev/build/test và di chuyển NestJS.

## Cài đặt

```bash
# Cài trong dự án
bun add -d @galaxy-stack/orbit-cli

# Hoặc cài toàn cục
bun add -g @galaxy-stack/orbit-cli

# Chạy không cần cài
bunx @galaxy-stack/orbit-cli <command>
```

CLI **chỉ chạy trên Bun** (dùng `Bun.spawn`, `Bun.Transpiler` và `fs/promises.exists`; Node không được hỗ trợ làm runtime cho CLI). Binary `orbit` là `./dist/index.js` với shebang `#!/usr/bin/env bun`. CLI nằm ở repository riêng [`galaxy-orbit/orbit-cli`](https://github.com/galaxy-orbit/orbit-cli), xuất bản lên npm từ `.github/workflows/publish.yml` theo changeset (OIDC trusted publishing); dòng hiện tại là **0.1.20** (`0.1.19` là đợt hoàn thiện — hỗ trợ migrate/analyze, gợi ý scaffold; `0.1.20` làm mới fallback offline sang `orbit-core ^0.4.1`, bản sửa re-export).

## Lệnh

### Tạo dự án mới

```bash
orbit new my-app
orbit new my-app --template graphql
orbit new my-app --template microservice
orbit new my-app --directory ./apps/orders --skip-install
```

Tùy chọn:

| Tùy chọn | Mô tả |
|---|---|
| `-d, --directory <directory>` | Thư mục đích (mặc định `<name>`) |
| `-t, --template <template>` | `api` (mặc định) \| `graphql` \| `microservice` |
| `--skip-install` | Không chạy `bun install` sau khi tạo |

Bố cục được tạo (template `api`):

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

`graphql` ghi `src/app.resolver.ts` thay cho cặp controller/service; `microservice` ghi `src/app.handler.ts` và `src/app.service.ts`. Mọi template ghi thêm script `package.json`: `dev` (`bun run --watch src/main.ts`), `start`, `build` (`bun build src/main.ts --outdir dist --target bun`), `test` (`bun test`), `tsconfig.json` bật decorator, `.gitignore` và `README.md`. Dải phụ thuộc được resolve từ registry (dist-tag `latest`) lúc tạo, với fallback cố định khi offline trong `src/utils/orbit-versions.ts` (CLI 0.1.20: `@galaxy-stack/orbit-core ^0.4.1`, `@galaxy-stack/orbit-common ^0.3.0`, `@galaxy-stack/orbit-graphql ^0.1.18`, `@galaxy-stack/orbit-microservices ^0.1.12`, `@galaxy-stack/orbit-microservices-tcp ^0.1.11`). `src/main.ts` sinh ra có sẵn gợi ý dạng comment cho **API versioning** (tùy chọn bật: `app.enableVersioning()` cho URI versioning với prefix `v`, kèm ví dụ `VersioningType.HEADER`) và **global prefix** (`app.setGlobalPrefix('api')` / `app.setGlobalPrefix('api', { exclude: ['health'] })`), và `README.md` sinh ra có mục `API Versioning` (`@Controller({ version: '1' })`, `@Version('1')`, `VersioningType` từ `@galaxy-stack/orbit-core`) cùng `Global Prefix`; cả hai tính năng vẫn tắt theo mặc định.

Không có tùy chọn `--skip-git` (không khởi tạo git repository).

### Sinh thành phần

```bash
orbit generate controller users          # alias: co
orbit generate service users             # alias: s
orbit generate module users              # alias: mo
orbit generate guard auth                # alias: gu
orbit generate pipe validation           # alias: pi
orbit generate interceptor logging       # alias: in
orbit generate middleware logger         # alias: mi
orbit generate filter http-exception     # alias: f
orbit generate resource users            # alias: res
orbit generate resolver users            # alias: r
orbit generate graphql-resource users    # alias: gql
orbit generate handler notifications     # alias: h
orbit generate microservice-resource orders  # alias: ms
```

Alias: `co`, `s`, `mo`, `gu`, `pi`, `in`, `mi`, `f`, `res`, `r`, `gql`, `h`, `ms`. Lệnh `generate` có alias `g`.

Schematic một file ghi `src/<kebab-name>/<kebab-name>.<schematic>.ts` kèm `<kebab-name>.<schematic>.spec.ts` trừ khi có `--no-spec`. Schematic `resolver` ghi thêm `<name>.service.ts`, `<name>.entity.ts` và `<name>.input.ts` (resolver template import chúng nên chỉ sinh resolver sẽ không compile). Schematic dạng resource ghi:

- `resource` — `<name>.controller.ts`, `<name>.service.ts`, `<name>.module.ts`, `<name>.dto.ts`
- `graphql-resource` — `<name>.resolver.ts`, `<name>.service.ts`, `<name>.entity.ts`, `<name>.input.ts`, `<name>.module.ts`
- `microservice-resource` — `<name>.handler.ts`, `<name>.service.ts`, `<name>.module.ts`, `<name>.client.ts`

Template `filter` bọc `catch()` bằng `if (!(exception instanceof HttpException)) return undefined;` rồi trả `Response` JSON — chọn lọc theo `instanceof` bất kể core có tôn trọng metadata `@Catch` hay không (≤ 0.2.4 bỏ qua; 0.3.0 khớp), và trả `undefined` để pipeline đi tiếp. File `.spec.ts` sinh ra là test dựng tối giản (spec controller dùng service stub, spec resolver stub service được inject); module sinh ra không được spec import.

File đã tồn tại luôn bị bỏ qua với `SKIP <path> (already exists)` và không bao giờ bị ghi đè. `--flat` áp dụng cho mọi schematic, kể cả resource nhiều file.

Tùy chọn:

| Tùy chọn | Mô tả |
|---|---|
| `-p, --path <path>` | Thư mục đích (mặc định `src`) |
| `--flat` | Ghi file trực tiếp vào `--path` thay vì `<path>/<name>/` (áp dụng cho mọi schematic, kể cả resource nhiều file) |
| `--no-spec` | Không sinh `.spec.ts` |
| `-d, --dry-run` | In file và thay đổi module dự kiến, không ghi |
| `--skip-import` | Không sửa file module gần nhất |
| `-m, --module <module>` | File module cần cập nhật |

Generator tự import lớp mới vào `*.module.ts` gần nhất (hoặc file truyền qua `-m`; resource được thêm vào `imports` của module gốc). File đã tồn tại bị bỏ qua, không ghi đè. Import sinh ra theo cách chia package đã phát hành: decorator route và pipe từ `@galaxy-stack/orbit-core`, decorator tham số/phương thức và `Catch` từ `@galaxy-stack/orbit-common`, decorator GraphQL từ `@galaxy-stack/orbit-graphql`, decorator microservice từ `@galaxy-stack/orbit-microservices`.

### Máy chủ phát triển

```bash
orbit dev
orbit dev --port 3000
orbit dev --entry src/main.ts
orbit dev --transpile
```

Chạy `bun run --watch <entry>` với stdio kế thừa; `--port` đặt `process.env.PORT`; `--transpile` transpile entry một lần bằng `Bun.Transpiler` và báo thời gian. Không có cờ `--watch` — watch mode là mặc định. Alias: `d`.

### Xây dựng

```bash
orbit build
orbit build --minify
orbit build --entry src/main.ts --outdir dist
```

Chạy `bun build <entry> --outdir <outdir> --target bun`. Tùy chọn: `-e, --entry`, `-o, --outdir`, `--minify`. Alias: `b`.

### Kiểm thử

```bash
orbit test
orbit test --watch
orbit test --coverage
orbit test --pattern user
```

Bọc `bun test` và trả đúng exit code. Tùy chọn: `-w, --watch`, `-c, --coverage`, `-p, --pattern <pattern>`. Alias: `t`.

### Di chuyển

```bash
orbit migrate [path]                 # di chuyển toàn bộ (--dry-run, --verbose, --skip-backup)
orbit migrate analyze [path]         # phân tích tương thích
orbit migrate imports [path]         # chỉ viết lại import (--dry-run)
```

Viết lại import `@nestjs/*` thành `@galaxy-stack/orbit-*` (tự tách `@nestjs/common` thành core + common — kể cả symbol API versioning `Version`/`VERSION_NEUTRAL`/`VersioningType`/`VersioningOptions` → core; `@nestjs/cqrs` → `@galaxy-stack/orbit-cqrs`; `@nestjs/mapped-types` → `@galaxy-stack/orbit-mapped-types`; helper `PartialType`/`PickType`/`OmitType`/`IntersectionType` của Swagger tách sang `@galaxy-stack/orbit-mapped-types`), `NestFactory.create` thành `OrbitFactory.create`, bcrypt thành `Bun.password`, `AuthGuard('jwt')` thành `JwtAuthGuard` từ `@galaxy-stack/orbit-auth`, kiểu platform thành `OrbitApplication`, và cập nhật `package.json` cùng `src/main.ts`. Symbol không có tương đương Orbit (lớp CQRS `Command`/`Query`, `AsyncContext`, `Publishable`, `WithAggregateRoot`, `InvalidEventsHandlerException`, `DeepPartialType`/`DeepPartial`, `getSchemaPath`, `ApiExtraModels`, helper class-validator của mapped-types, decorator Swagger mà `orbit-swagger` thiếu) được bỏ kèm cảnh báo từng symbol và comment tại chỗ import thay vì thành lỗi runtime. Các API NestJS mà Orbit đã hỗ trợ được giữ nguyên — `app.setGlobalPrefix(prefix, { exclude })`, định tuyến theo Host (`@Controller({ host })`, `@Get({ path, host })`, `@HostParam`), vòng tròn DI với `@Inject(forwardRef(() => X))` (constructor hoặc property; `forwardRef` map sang `@galaxy-stack/orbit-core`) và dạng viết tắt pipe ở tham số (`@Body(pipe)`, `@Body({ pipes, schema })`, `@Query(pipe)`); `setGlobalPrefix` không còn bị cảnh báo. Code throttler được giữ nguyên (import được viết lại) nhưng các khác biệt ngữ nghĩa thật sự sẽ bị cảnh báo trong `migrate`/`analyze`: `ttl`/`blockDuration` mili-giây → giây (kể cả `N * 1000`), helper thời gian NestJS (`seconds()`/`minutes()`/… không được export), tùy chọn `generateKey`/override kiểu Nest → `keyGenerator(context, suffix?)` (key đọc được, không băm SHA-256), tùy chọn boolean `setHeaders` (Orbit luôn ghi header), `ThrottlerStorageService`/lớp storage tùy chỉnh, và các export `@nestjs/throttler` không hỗ trợ (`InjectThrottlerOptions`, `InjectThrottlerStorage`, `throttlerMessage`, `getOptionsToken`, `getStorageToken`, `DEFAULT_SWEEP_INTERVAL`, type alias). Các tính năng throttler được hỗ trợ (dạng mảng, `blockDuration`, `ipv6SubnetPrefix`, `forRootAsync` async, tier có tên, giá trị dạng hàm, `getTracker`/`skipIf`/`ignoreUserAgents`) không sinh cảnh báo. `@nestjs/typeorm`, `@nestjs/mongoose` và `@nestjs/sequelize` **không** được viết lại — các phụ thuộc đó giữ nguyên trong `package.json` và sinh cảnh báo cần xem xét thủ công; cảnh báo `@InjectRepository` dạy constructor DI của `@galaxy-stack/orbit-database` 0.1.13+ (`@InjectRepository(Entity)` + `DatabaseModule.forFeature([Entity], tableMap)` / `getRepositoryToken(Entity)`) và lưu ý trang trí property chỉ ghi metadata. `reflect-metadata` chỉ được thêm khi có phụ thuộc Nest bị xoá; dự án không có phụ thuộc NestJS được giữ nguyên. Sao lưu file đã sửa thành `<file>.bak` trừ khi có `--skip-backup`, không viết lại module/controller/DTO/code database, và **không** ghi file hướng dẫn migration — cảnh báo theo từng file được in ra (với `--verbose` liệt kê từng file). Đường dẫn không tồn tại hoặc thiếu/`package.json` không hợp lệ thoát với mã 1 (`analyze` cũng vậy). Xem [Orbit CLI](/vi/ecosystem/cli#cong-cu-di-chuyen-nestjs) để biết chi tiết.

### Thông tin

```bash
orbit info    # alias: i
```

In phiên bản CLI (đọc từ `package.json` lúc chạy), phiên bản Bun, OS/architecture, mặc định template và danh sách lệnh.

## Xuất khẩu theo chương trình

Entry point của CLI export:

```typescript
export { CLI_VERSION, parseTemplate, showInfo, createProgram };
export type { ProjectTemplate } from './commands/new';
```

Đây là chương trình Commander (`createProgram().parse()` khi chạy chính), không phải lớp `CLI`. Không có file cấu hình `orbit.json` hay tùy chọn `orbit generate --host`/`orbit dev --host`.

## Yêu cầu

- Chỉ Bun (CLI và mọi dự án được tạo đều nhắm tới Bun; `tsconfig.json` sinh ra bật `experimentalDecorators` và `emitDecoratorMetadata`).

Xem [Orbit CLI](/vi/ecosystem/cli) cho tài liệu tham khảo đầy đủ.
