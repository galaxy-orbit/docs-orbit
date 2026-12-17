# Hướng dẫn Deploy docs-orbit lên Vercel

Hướng dẫn chi tiết này giúp bạn deploy site tài liệu VitePress `docs-orbit` (tiếng Anh ở `/`, tiếng Việt ở `/vi/`) lên Vercel. Dự án đã có sẵn các file cấu hình cần thiết.

## Cách `docs-orbit` đang được deploy

Site đang chạy tại **[galaxy-orbit-framework.vercel.app](https://galaxy-orbit-framework.vercel.app/)** và được kết nối với repository `galaxy-orbit/docs-orbit`: **Vercel tự động build và deploy lại mỗi khi có push lên `main`** (nhánh production), dùng `vercel.json` ở gốc repository. Cập nhật tài liệu thông thường không cần chạy lệnh `vercel` thủ công.

`docs-orbit` được version và phát hành độc lập với các package npm: đây là dự án tài liệu riêng tư (không publish lên npm), và luồng phát hành framework (`changeset version` + `scripts/sync-repo.sh <pkg> push` cho các repository `orbit-<name>` riêng) không deploy nó — push thay đổi tài liệu lên `main` chính là deploy. Xem [Phát hành & xuất bản](/vi/guide/architecture#phat-hanh-xuat-ban) cho luồng phát hành package.

Phần còn lại của trang giữ hướng dẫn dashboard/CLI từ đầu (hữu ích khi fork, tạo project Vercel mới hoặc thiết lập lần đầu) cùng cách xử lý lỗi build.

## Kiểm tra cấu hình hiện tại

### `package.json`

```json
{
  "name": "orbit-docs",
  "version": "1.0.0",
  "type": "module",
  "private": true,
  "scripts": {
    "dev": "vitepress dev",
    "build": "vitepress build",
    "docs:build": "vitepress build",
    "preview": "vitepress preview"
  },
  "devDependencies": {
    "vitepress": "^1.0.0",
    "vue": "^3.4.0"
  }
}
```

### `vercel.json`

```json
{
  "buildCommand": "npm run docs:build",
  "outputDirectory": ".vitepress/dist",
  "installCommand": "npm install",
  "framework": "vitepress",
  "cleanUrls": true
}
```

VitePress được cài như devDependency; hãy chạy `bun install` / `npm install` trước khi build. Luôn kiểm tra cục bộ bằng `bun run build` (build sẽ fail nếu có link nội bộ chết) trước khi deploy.

## Phương pháp 1: Deploy qua giao diện Vercel (Khuyến nghị)

1. Truy cập [vercel.com](https://vercel.com) và đăng nhập.
2. Click **New Project**.
3. Import repository chứa `docs-orbit`:
   - Nếu đã kết nối GitHub, chọn repository từ danh sách.
   - Nếu chưa, kết nối tài khoản GitHub rồi chọn.
4. Trong **Configure Project**:
   - Framework Preset: **Other**
   - Build Command: `npm run docs:build`
   - Output Directory: `.vitepress/dist`
   - Install Command: `npm install`
5. Click **Deploy**. Khi build xong, bạn nhận được URL công khai cho trang tài liệu.

## Phương pháp 2: Deploy bằng Vercel CLI

### Cài đặt Vercel CLI

```bash
npm install -g vercel
```

### Đăng nhập vào Vercel

```bash
vercel login
```

### Deploy dự án

Chạy từ thư mục dự án docs:

```bash
cd docs-orbit
vercel
```

Trả lời các câu hỏi:
- "Set up and deploy?" → `Y`
- "Which scope do you want to deploy to?" → chọn scope phù hợp
- "Found project \"orbit-docs\". Link to it?" → `Y` ở các lần deploy sau
- Giá trị cấu hình:
  - Build Command: `npm run docs:build`
  - Output Directory: `.vitepress/dist`
  - Install Command: `npm install`

## Cấu hình Domain (Tùy chọn)

Sau khi deploy thành công:

1. Truy cập Dashboard của Vercel.
2. Chọn dự án vừa deploy.
3. Vào **Settings → Domains**.
4. Thêm domain mong muốn và làm theo hướng dẫn DNS.

## Auto-Deploy

Với `vercel.json` và project Vercel đã kết nối với `galaxy-orbit/docs-orbit`, Vercel tự động build và deploy mỗi khi push lên `main` (nhánh production). Pull request từ cùng repository có preview deployment; mỗi push lên `main` cập nhật production. Chỉ cây `docs-orbit/` đã commit được deploy — hãy chạy `bun run docs:build` cục bộ trước khi push để link chết lộ ra lúc review thay vì trong log build của Vercel.

## Troubleshooting

Nếu gặp lỗi trong quá trình deploy:

1. Kiểm tra lại các script trong `package.json`.
2. Đảm bảo `vercel.json` tồn tại và hợp lệ.
3. Xem log build trong Vercel Dashboard để xác định lỗi cụ thể.
4. Chạy `bun run build` cục bộ — link chết, trang thiếu hoặc sidebar sai sẽ hiện thành lỗi build.

## Liên kết hữu ích

- [Tài liệu Vercel](https://vercel.com/docs)
- [Tài liệu VitePress](https://vitepress.dev/)
