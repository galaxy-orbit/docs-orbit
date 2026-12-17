# Tiện ích VS Code

Hỗ trợ IDE cho Orbit: snippet, tự động hoàn thành decorator, chẩn đoán nhẹ và lệnh. Extension nằm trong repo packages tại `packages/vscode-snippets` (tên package `orbit-vscode`, phiên bản `0.1.0`, publisher `orbit`, tương thích VS Code `^1.74.0`).

## Cài đặt

Extension hiện cài từ checkout cục bộ / VSIX (chưa lên Marketplace):

```bash
cd packages/vscode-snippets
bun install
bun run compile
# sau đó đóng gói hoặc cài thư mục thành VSIX:
code --install-extension orbit-vscode-0.1.0.vsix
```

Hoặc copy thư mục extension vào `~/.vscode/extensions/` rồi reload VS Code. Extension kích hoạt trên file TypeScript và khi workspace chứa `orbit.config.ts`.

## Tính năng

### Đoạn mã (Snippets)

Nhập tiền tố trong file TypeScript và nhấn Tab:

| Tiền tố | Mô tả |
|---------|-------|
| `bgcontroller` | Controller Orbit |
| `bgservice` | Service Orbit |
| `bgmodule` | Module Orbit |
| `bgguard` | Guard Orbit |
| `bgpipe` | Pipe Orbit |
| `bginterceptor` | Interceptor Orbit |
| `bgmiddleware` | Middleware Orbit |
| `bgfilter` | Exception filter Orbit |
| `bgresolver` | GraphQL resolver |
| `bgobjecttype` | GraphQL ObjectType |
| `bginputtype` | GraphQL InputType |
| `bghandler` | Message handler microservice |
| `bggateway` | WebSocket gateway |
| `bgcron` | Tác vụ định kỳ |
| `bghealth` | Controller health check |
| `bgconfig` | Config service |
| `bgtest` | Unit test |
| `bge2e` | E2E test |
| `bgget` / `bgpost` / `bgput` / `bgdelete` | Decorator route HTTP |

### Tự động hoàn thành Decorator

Gõ `@` để xem gợi ý `Module`, `Controller`, `Injectable`, `Get`, `Post`, `Put`, `Delete`, `Patch`, `UseGuards`, `UsePipes`, `UseInterceptors`.

### Chẩn đoán

Khi `orbit.enableDiagnostics` bật, extension kiểm tra tài liệu TypeScript đang mở:

- Thêm gợi ý khi khối `@Module({ controllers: [...] })` có `controllers` nhưng không có `providers`
- Thu thập tên lớp `@Injectable()` cho inline hint

Chẩn đoán cố tình đơn giản (dùng regex); đây là gợi ý, không phải trình biên dịch.

### Lệnh

Mở Command Palette:

| Lệnh | Tiêu đề palette | Hành động |
|---|---|---|
| `orbit.generateModule` | Orbit: Generate Module | Hỏi tên rồi chạy `orbit generate module <name>` trong terminal tích hợp |
| `orbit.generateController` | Orbit: Generate Controller | Chạy `orbit generate controller <name>` |
| `orbit.generateService` | Orbit: Generate Service | Chạy `orbit generate service <name>` |
| `orbit.showDiGraph` | Orbit: Show DI Graph | Mở webview mô tả đồ thị DI (trỏ tới devtools) |
| `orbit.showRoutes` | Orbit: Show Routes | Mở webview bảng route |

Các lệnh generate cần Orbit CLI trên `PATH` (`bun add -g @galaxy-stack/orbit-cli`). Webview DI Graph và Routes hiển thị hướng dẫn/bảng mẫu, không phải dữ liệu sống — muốn dữ liệu sống hãy chạy [dashboard Devtools](/vi/ecosystem/devtools).

### Cấu hình

```json
{
  "orbit.enableDiagnostics": true,
  "orbit.showInlineHints": true,
  "orbit.formatOnSave": false
}
```

### Phím tắt

Manifest không đóng góp phím tắt mặc định. Hãy tự gán trong Keyboard Shortcuts (ví dụ `Ctrl+Shift+G` / `Cmd+Shift+G` → `orbit.generateModule`).

## Mẹo

1. Dùng snippet `bgcontroller` / `bgmodule` để dựng nhanh, rồi chạy `orbit generate` cho resource đầy đủ.
2. Muốn xem route và DI thật, dùng [dashboard Devtools](/vi/ecosystem/devtools).
3. Snippet `bge2e` và `bgtest` theo phong cách `bun:test` + `@galaxy-stack/orbit-testing`.
