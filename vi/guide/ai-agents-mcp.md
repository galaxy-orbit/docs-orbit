# MCP & Skills cho AI Agents

Orbit cung cấp **MCP server dạng stdio** (`@galaxy-stack/orbit-mcp`) và **skill file** di động để các AI coding agent (Claude, Cursor, Codex, Copilot Workspace…) làm việc trực tiếp với codebase Orbit: tra cứu bề mặt API thật của framework, lấy công thức wiring đã kiểm chứng, sinh module và rà soát bảo mật.

## Package

```bash
# chạy không cần cài
npx -y @galaxy-stack/orbit-mcp
# hoặc
bunx @galaxy-stack/orbit-mcp

# hoặc cài toàn cục
bun add -g @galaxy-stack/orbit-mcp
```

Server có **không phụ thuộc runtime**, chạy dưới Bun hoặc Node ≥ 18, nói MCP `2025-03-26` qua stdio (JSON-RPC 2.0 phân tách dòng). Trên Node 18–22 entry point được nhận diện bằng cách so `process.argv[1]` với đường dẫn module (`import.meta.main` chỉ đảm bảo trên Bun và Node ≥ 24.2). **Không có endpoint HTTP hosted** — đây là tiến trình stdio cục bộ. Ngoài ra có bundle `.mcpb` (`orbit-mcp.mcpb`) và listing trên Smithery. Dòng hiện tại là **0.4.5**; bề mặt API được sinh từ 12 package đã phát hành (`orbit-core` 0.4.1, `orbit-common` 0.3.0, `orbit-database` 0.1.14, `orbit-security` 0.1.12, `orbit-throttler` 0.2.0, `orbit-graphql` 0.1.18, `orbit-validation` 0.2.0, `orbit-microservices` 0.1.12, `orbit-swagger` 0.2.0, `orbit-cqrs` 0.2.1, `orbit-compression` 0.2.1, `orbit-mapped-types` 0.2.1 — 60.359 ký tự / 709 symbol) và skill đi kèm là v1.6.0.

## Kết nối với AI agent

### Claude Desktop

Thêm vào `claude_desktop_config.json`:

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

### Cursor / Windsurf

Thêm vào `.cursor/mcp.json` (hoặc cấu hình MCP tương ứng):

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

### Codex CLI

Thêm vào `~/.codex/config.toml`:

```toml
[mcp_servers.orbit]
command = "npx"
args = ["-y", "@galaxy-stack/orbit-mcp"]
```

Có thể dùng `bunx @galaxy-stack/orbit-mcp` thay cho `npx -y @galaxy-stack/orbit-mcp`. Từ bản git checkout hãy chạy `bun run src/server.ts` (không cần build) hoặc chạy `bun run build` trước rồi `node dist/cli.js` — `dist/` là artifact build và không được commit, còn tarball npm và bundle `orbit-mcp.mcpb` đều kèm `dist/cli.js` đã build.

## Tools

| Tool | Chức năng |
|---|---|
| `orbit_knowledge_topics` | Liệt kê chủ đề kiến thức kèm tóm tắt |
| `orbit_knowledge_read` | Đọc `{ id }`, `{ id, section }`, alias `{ section }`, hoặc `{ symbol }` để lấy package và khai báo của một export |
| `orbit_recipe` | Trả một công thức wiring đã kiểm chứng theo task: `throttle-per-route`, `rate-limit`, `security-baseline`, `csrf`, `database-wiring`, `migrations`, `middleware`, `cors`, `filters`, `guards`, `zod-validation`, `e2e-test`, `versioning` / `api-versioning`, `cqrs` / `saga` / `sagas`, `compression` / `streaming-compression`, `mapped-types` / `dto-mapping`, `graphql`, `microservices` |
| `orbit_environment` | So sánh phiên bản `@galaxy-stack/orbit-*` đang cài với phiên bản knowledge base được sinh từ — nêu đúng chênh lệch phiên bản trên một dòng |
| `orbit_scaffold_module` | Sinh module tính năng (module, controller có Zod validation, service, tùy chọn file test `bun:test` cho service + controller — test controller có ca từ chối theo schema Zod) |
| `orbit_scaffold_graphql` | Sinh resolver, object/input type và wiring module kèm giới hạn bảo mật và ghi chú wiring guard (tùy chọn DataLoader) |
| `orbit_security_review` | Chạy checklist tĩnh trên code dán vào: thiếu validation, guard, rate limit, GraphQL limit, secret cứng, HTML chưa làm sạch, mutation/subscription GraphQL thiếu auth… (nhận diện `sanitizeHtml`/`stripHtml`/`escapeHtml`/`SanitizationPipe`/`XssPipe`; review chỉ GraphQL bỏ qua finding về header bảo mật) |

Chủ đề kiến thức gồm bề mặt API được sinh của 12 package được index (chữ ký, thành viên interface, method class) — cùng các chủ đề pattern (`module-pattern`, `controller-pattern`, `di-pattern`, `graphql-pattern`, `validation-pattern`, `testing-pattern`, `microservices-pattern`, `database-pattern`, `versioning-pattern`, `cqrs-pattern`, `compression-pattern`, `mapped-types-pattern`), `package-map`, `recipes`, `pitfalls`, `absent` (tên không tồn tại) và `security-checklist`. Mỗi chủ đề cũng được expose thành resource `orbit://knowledge/<id>`.

`orbit_scaffold_module` chỉ tạo khung khởi đầu — không nối database. Với database thật, dùng `orbit_recipe({ task: "database-wiring" })` hoặc `"migrations"`.

::: info Kiến thức theo phiên bản
Bề mặt kiến thức MCP được sinh từ các package đã phát hành (ví dụ `orbit-core 0.4.1`, `orbit-graphql 0.1.18`, `orbit-throttler 0.2.0`, `orbit-cqrs 0.2.1`, `orbit-compression 0.2.1`, `orbit-mapped-types 0.2.1`), nên nó báo các hành vi theo phiên bản — như `@Catch` bị bỏ qua trên ≤ 0.2.4 và khớp bằng `instanceof` từ 0.3.0, `@UseGuards()` trên resolver GraphQL chạy từ `orbit-graphql` 0.1.17 (chỉ metadata trên 0.1.16 trở về trước), dedupe module động + `@InjectRepository()` constructor DI được sửa từ `orbit-core 0.3.2` / `orbit-database 0.1.13`, `strictModuleBoundaries` tùy chọn từ `orbit-core 0.3.2`, API versioning tùy chọn (`enableVersioning` / `@Version` / `VersioningType`) từ `orbit-core` 0.3.2, CQRS saga (`@Saga()` + `ofType()`) từ `orbit-cqrs` 0.2.0, nén streaming (`stream: true`) từ `orbit-compression` 0.2.0, và `IntersectionType` variadic từ `orbit-mapped-types` 0.2.0. Các tính năng hoàn thiện có mốc phiên bản rõ ràng: global prefix (`app.setGlobalPrefix()`), định tuyến theo Host (`@Controller({ host })` / `@Get({ path, host })` / `@HostParam`), DI vòng tròn (`forwardRef`), re-export module, property injection và helper DI `app.get(token)` / `app.resolve()` / `app.getHttpServer()` cần **`orbit-core` 0.4.1+**; dạng viết tắt decorator tham số, schema metadata cùng exception mới/`HttpStatus` cần **`orbit-common` 0.3.0+** (được core 0.4.1+ re-export); chặn throttler, nhóm subnet IPv6 và options dạng mảng/async cần **`orbit-throttler` 0.2.0+**. `app.get(token)` là helper DI kiểu NestJS — **không phải** đăng ký route (`app.get(route, handler)` không tồn tại; hãy đăng ký route bằng controller), và nên import `forwardRef` từ `@galaxy-stack/orbit-core` (cũng được `orbit-common` export). Bản publish hoàn thiện đầu tiên `orbit-core` 0.4.0 khai báo `RequestMethod` và `isAppEnhancerToken` trong `.d.ts` nhưng làm rơi runtime re-export ở bundle externalized — đã sửa ở 0.4.1 (cả hai cũng được `orbit-common` export ở mọi phiên bản, còn `MiddlewareConsumer`/`NestModule` chỉ là type), nên ghim `0.4.1+` khi dùng các value export này. Gọi `orbit_environment` để xem bản cài của bạn có khác phiên bản được index không.
:::

## Prompts

Server expose sẵn các prompt:

- `build_orbit_feature` — thiết kế và hiện thực một feature module end-to-end (tham số: `feature`, tùy chọn `storage`)
- `harden_graphql_api` — audit và gia cố GraphQL API (introspection, depth limit, auth)
- `migrate_from_nestjs` — map decorator/khái niệm NestJS sang Orbit và lập kế hoạch migration (tham số: `nest_code`)

## Cài skill cho AI agent

Skill file dạy agent quy ước framework (dùng Bun thay Node, cấu trúc module, security baseline, các tên không tồn tại…). Có 2 cách:

### Cách 1 — Copy skill file

```bash
# Từ package đã cài (trong orbit-mcp)
cp node_modules/@galaxy-stack/orbit-mcp/skills/orbit-framework/SKILL.md ~/.claude/skills/orbit-framework/

# Hoặc clone repo MCP
git clone https://github.com/galaxy-orbit/orbit-mcp.git
cp orbit-mcp/skills/orbit-framework/SKILL.md ~/.claude/skills/orbit-framework/
```

Với Cursor copy vào `.cursor/skills/`; với Codex copy vào `~/.codex/skills/`. Cùng skill này được đăng trên [Smithery](https://smithery.ai/skills/galaxy-stack/orbit-framework) với tên `galaxy-stack/orbit-framework`.

## Kiểm tra kết nối

Khởi động lại agent và thử:

```
Liệt kê các knowledge topics của Orbit framework
```

Agent gọi `orbit_knowledge_topics` và trả danh sách chủ đề — xác nhận MCP đã kết nối. Muốn chắc phiên bản khớp với project, gọi thêm `orbit_environment`.

## Khắc phục sự cố

**`npx` không tìm thấy package:** kiểm tra đã đăng nhập npm hoặc dùng `bunx @galaxy-stack/orbit-mcp`.

**Tool không hiện trong agent:** đảm bảo JSON nằm đúng file config agent đó đọc; khởi động lại agent sau khi sửa.

**Lỗi stdio trên Windows:** dùng `cmd /c npx -y @galaxy-stack/orbit-mcp` làm command.

Xem thêm: [@galaxy-stack/orbit-mcp](/vi/packages/mcp).
