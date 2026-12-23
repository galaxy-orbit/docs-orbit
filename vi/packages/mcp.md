# @galaxy-stack/orbit-mcp

Model Context Protocol server đưa kiến thức framework, công thức wiring đã kiểm chứng, sinh code và rà soát bảo mật vào tay các AI coding agent qua [Model Context Protocol](https://modelcontextprotocol.io).

[![npm version](https://img.shields.io/npm/v/@galaxy-stack/orbit-mcp.svg)](https://www.npmjs.com/package/@galaxy-stack/orbit-mcp)

## Cung cấp những gì

| Năng lực | Tools / Resources | Mục đích |
|---|---|---|
| Kiến thức | `orbit_knowledge_topics`, `orbit_knowledge_read`, `orbit://knowledge/*` | Bề mặt export được sinh của **12 package được index** — `orbit-core` 0.4.1, `orbit-common` 0.3.0, `orbit-database` 0.1.14, `orbit-security` 0.1.12, `orbit-throttler` 0.2.0, `orbit-graphql` 0.1.18, `orbit-validation` 0.2.0, `orbit-microservices` 0.1.12, `orbit-swagger` 0.2.0, `orbit-cqrs` 0.2.1, `orbit-compression` 0.2.1 và `orbit-mapped-types` 0.2.1 (chữ ký, thành viên interface, method class) — cùng các chủ đề pattern (`module-pattern`, `controller-pattern`, `di-pattern`, `graphql-pattern`, `validation-pattern`, `testing-pattern`, `microservices-pattern`, `versioning-pattern`, `cqrs-pattern`, `compression-pattern`, `mapped-types-pattern`, `database-pattern`), `package-map`, `pitfalls` đo được, `absent` (tên không tồn tại), `security-checklist` và `recipes` |
| Công thức | `orbit_recipe` | Một công thức wiring đã kiểm chứng theo task (throttle-per-route, rate-limit, database-wiring, migrations, security-baseline, filters, middleware, versioning/api-versioning, cqrs/saga/sagas, compression/streaming-compression, mapped-types/dto-mapping, graphql, microservices, …) |
| Môi trường | `orbit_environment` | Phiên bản `@galaxy-stack` đang cài cạnh phiên bản bề mặt được sinh từ — nêu đúng chênh lệch phiên bản trên một dòng |
| Sinh code | `orbit_scaffold_module`, `orbit_scaffold_graphql` | Tạo module hoàn chỉnh với validation, guard, test (module: test service + controller, có ca từ chối theo schema Zod; GraphQL: `@ObjectType`/`@InputType`, resolver, ghi chú wiring loader và guard) |
| Rà soát bảo mật | `orbit_security_review` | Checklist tĩnh trên code dán vào — thiếu validation, guard, rate limit, GraphQL limit, secret cứng, HTML chưa làm sạch, mutation/subscription GraphQL thiếu auth (nhận diện `sanitizeHtml`/`stripHtml`/`escapeHtml`/`SanitizationPipe`/`XssPipe`; review chỉ GraphQL bỏ qua finding header bảo mật) |
| Prompts | `build_orbit_feature`, `harden_graphql_api`, `migrate_from_nestjs` | Prompt mẫu cho agent |

## Cài đặt

```bash
bun add -g @galaxy-stack/orbit-mcp
# hoặc chạy không cần cài:
npx -y @galaxy-stack/orbit-mcp
bunx @galaxy-stack/orbit-mcp
```

Server không có phụ thuộc runtime, chạy dưới Bun hoặc Node ≥ 18 (trên Node 18–22 entry point được nhận diện bằng cách so `process.argv[1]` với đường dẫn module, vì `import.meta.main` chỉ đảm bảo trên Bun và Node ≥ 24.2). Server nằm ở repository riêng [`galaxy-orbit/orbit-mcp`](https://github.com/galaxy-orbit/orbit-mcp), xuất bản từ `.github/workflows/publish.yml` theo changeset (OIDC trusted publishing, build lại bundle `.mcpb` trước khi publish); dòng hiện tại là **0.4.5** (bề mặt API 12 package — 60.359 ký tự / 709 symbol — và skill đi kèm v1.6.0 được sinh từ đợt phát hành 0.4.1 / 0.3.0 / 0.1.14 / 0.2.0 / 0.2.1).

## Kết nối với AI agent

```json
{
  "mcpServers": {
    "orbit": {
      "command": "npx",
      "args": ["-y", "@galaxy-stack/orbit-mcp"]
    }
  }
}
```

`bunx @galaxy-stack/orbit-mcp` cũng chạy được. Đây là server **stdio** — không có endpoint HTTP hosted (listing Smithery cũng cấu hình lệnh stdio này). Từ git checkout hãy chạy `bun run src/server.ts` (không cần build) hoặc `bun run build` rồi `node dist/cli.js` — `dist/` là artifact build và không được commit, còn tarball npm và bundle `orbit-mcp.mcpb` đều kèm `dist/cli.js` đã build. Package phát hành `LICENSE`, `README.md`, `skills/` và `dist/`.

## Skill đi kèm

`skills/orbit-framework/SKILL.md` (đi kèm package, v1.6.0) là skill định nghĩa di động cùng nội dung, cho agent thích skill hơn MCP — gồm API versioning tùy chọn, global prefix, định tuyến theo Host, DI vòng tròn/`forwardRef`, re-export module, dạng viết tắt decorator tham số, CQRS `@Saga()` + `ofType()`, nén streaming, `strictModuleBoundaries` và mapped DTO types. Copy vào thư mục skill của agent, hoặc dùng [listing Smithery](https://smithery.ai/skills/galaxy-stack/orbit-framework) (`galaxy-stack/orbit-framework`).

## Giao thức

Implement MCP `2025-03-26` qua stdio (JSON-RPC 2.0 phân tách dòng): `initialize`, `ping`, `tools/list`, `tools/call`, `resources/list`, `resources/read`, `prompts/list`, `prompts/get`.

Resource được expose dưới dạng `orbit://knowledge/<id>`; prompt gồm `build_orbit_feature` (tham số `feature`, tùy chọn `storage`), `harden_graphql_api` và `migrate_from_nestjs` (tham số `nest_code`). `prompts/get` thiếu tham số bắt buộc trả JSON-RPC error `-32602` kèm tên tham số thiếu; URI resource hoặc tên prompt không tồn tại cũng trả `-32602`.

::: info Kiến thức theo phiên bản
Bề mặt kiến thức được sinh từ các package đã phát hành (ví dụ `orbit-core@0.4.1`, `orbit-graphql@0.1.18`, `orbit-throttler@0.2.0`, `orbit-cqrs@0.2.1`, `orbit-compression@0.2.1`, `orbit-mapped-types@0.2.1`), nên nó báo hành vi của bản phát hành — như `@Catch` bị bỏ qua trên ≤ 0.2.4 và khớp bằng `instanceof` từ 0.3.0, `@UseGuards()` trên resolver GraphQL chạy từ `orbit-graphql` 0.1.17 (chỉ là metadata trên 0.1.16 trở về trước), API versioning tùy chọn từ `orbit-core` 0.3.2, CQRS saga (`@Saga()` + `ofType()`) từ `orbit-cqrs` 0.2.0, nén streaming (`stream: true`) từ `orbit-compression` 0.2.0, và `IntersectionType` variadic từ `orbit-mapped-types` 0.2.0. Các tính năng hoàn thiện được ghi rõ mốc: `orbit-core 0.4.1+` cho global prefix, định tuyến theo Host, DI vòng tròn/`forwardRef`, re-export module, property injection và helper DI `app.get(token)`/`app.resolve()`/`app.getHttpServer()` (helper DI, **không phải** `app.get(route, handler)`); `orbit-common 0.3.0+` cho dạng viết tắt decorator tham số, schema metadata và exception mới/`HttpStatus`; `orbit-throttler 0.2.0+` cho chặn, nhóm subnet IPv6 và options dạng mảng/async. Bản publish đầu tiên `orbit-core` 0.4.0 làm rơi runtime re-export `RequestMethod`/`isAppEnhancerToken` (chỉ có trong `.d.ts`); sửa ở 0.4.1, và cả hai cũng được `orbit-common` export (`MiddlewareConsumer`/`NestModule` chỉ là type, không phải giá trị runtime). Topic `absent` giới hạn khoảng trống setGlobalPrefix/host cũ ở `orbit-core` 0.3.2 trở về trước và vẫn đánh dấu `app.get(route, handler)` là không tồn tại (các helper DI có từ 0.4.1+). Gọi `orbit_environment` để đối chiếu bản cài với phiên bản được index.
:::

Xem [MCP & Skills cho AI Agents](/vi/guide/ai-agents-mcp) để biết cách cấu hình cho từng agent.
