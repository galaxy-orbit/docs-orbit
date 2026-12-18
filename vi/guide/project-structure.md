# Cấu trúc dự án

Một dự án Orbit điển hình tuân theo cấu trúc module tương tự NestJS. `orbit new my-app` tạo khung bên dưới (xem [Bắt đầu nhanh](/vi/guide/quick-start)).

## Cấu trúc cơ bản

```text
my-app/
├── src/
│   ├── main.ts              # Điểm vào ứng dụng
│   ├── app.module.ts        # Module gốc
│   ├── app.controller.ts    # Controller gốc (template api)
│   ├── app.service.ts       # Service gốc
│   ├── app.resolver.ts      # Resolver gốc (template graphql)
│   ├── app.handler.ts       # Message handler (template microservice)
│   └── users/
│       ├── user.module.ts
│       ├── user.controller.ts
│       ├── user.service.ts
│       └── dto/
│           └── create-user.dto.ts
├── test/
│   └── app.e2e.test.ts      # Test e2e với @galaxy-stack/orbit-testing
├── .gitignore
├── package.json
├── tsconfig.json
└── bun.lock
```

`orbit generate` tạo mỗi thành phần trong thư mục riêng (`src/<name>/<name>.<schematic>.ts`) trừ khi có `--flat`; schematic dạng resource ghi nhiều file. Xem [Orbit CLI](/vi/ecosystem/cli).

## Điểm vào

```typescript
// src/main.ts
import 'reflect-metadata';
import { OrbitFactory } from '@galaxy-stack/orbit-core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await OrbitFactory.create(AppModule, {
    port: Number(process.env.PORT ?? 3000),
    logger: true,
  });
  await app.listen();
}

bootstrap().catch(console.error);
```

`BunFactory` là alias của `OrbitFactory`. Với template GraphQL, `main.ts` resolve `GraphQLHandler` từ container và chuyển request `/graphql` tới đó vì `GraphQLModule` không tự mount HTTP; với microservice, `main.ts` tạo server TCP qua `MicroserviceFactory`.

## Module gốc

```typescript
// src/app.module.ts
import { Module } from '@galaxy-stack/orbit-core';
import { UsersModule } from './modules/users/users.module';
import { PostsModule } from './modules/posts/posts.module';

@Module({
  imports: [UsersModule, PostsModule],
})
export class AppModule {}
```

## Module tính năng

```typescript
// src/modules/users/users.module.ts
import { Module } from '@galaxy-stack/orbit-core';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';

@Module({
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

## Quy ước

- **Một module cho mỗi tính năng** — giữ controller/provider liên quan cùng nhau.
- **Module chia sẻ** — đánh dấu module xuyên suốt bằng `@Global()` hoặc `{ global: true }` để provider của nó được đăng ký toàn cục (`exports` là metadata; container dùng chung theo mặc định, còn `strictModuleBoundaries: true` kiểm tra imports/exports lúc bootstrap).
- **DTO** — dùng schema Zod / `createZodDto` (tùy chọn suy dẫn bằng `@galaxy-stack/orbit-mapped-types`) để xác thực đầu vào.
- **Phân tách mối quan tâm** — controller xử lý HTTP, service giữ logic nghiệp vụ, repository/data-source xử lý lưu trữ.
- **Pipeline** — đặt guard/pipe/interceptor/filter dùng chung trong `src/common/` và đăng ký toàn cục bằng provider `APP_*` (thu thập từ mọi module) hoặc `app.useGlobal*()`.

## Script đề xuất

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

Cấu hình TypeScript nên bật `experimentalDecorators` và `emitDecoratorMetadata` (`tsconfig.json` được sinh đã bật sẵn).
