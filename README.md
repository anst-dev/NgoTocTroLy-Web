# Ngô Tộc AI — Web App / PWA

Ứng dụng Web / PWA độc lập (React 19 + Vite + TypeScript) tách từ `NgoTocTroLy/web` (commit `2be35a9`) để dễ đưa thẳng lên **Google AI Studio** và triển khai web riêng.

## Kiến trúc backend — 3 tầng nghiêm ngặt

```
Web / PWA (Google AI Studio / ngotoc.tuananh.io.vn)
        │  REST + OpenIddict Bearer Token (credentials: 'omit')
        ▼
ABP Backend (https://abp.tuananh.io.vn)
        │  EF Core
        ▼
PostgreSQL 17 (VPS, local-only)
```

- **Không** chứa khóa DB, **không** dùng `@supabase/supabase-js` hay Firestore trực tiếp cho dữ liệu gia phả.
- Xác thực cross-origin qua OpenIddict Bearer Token (`src/data/abpTokenStore.ts`, `src/data/abpAuth.ts`, `src/data/abpApiAdapter.ts`):
  - Đăng nhập: `POST /connect/token` (`grant_type=password`, `client_id=AbpSupabaseApp_App`, tự làm mới qua `refresh_token`).
  - Đăng ký: `POST /api/account/register` (JSON trực tiếp, không cần cookie/CSRF).
  - Đăng xuất: `POST /connect/revocat`.
- Tự động loại bỏ dữ liệu mẫu cũ khi phát hiện bản ghi thật hoặc khi kết nối backend ABP.

## Cấu hình môi trường

Xem `.env.production` và `.env.example`:

- `VITE_API_BASE_URL`: mặc định là `https://abp.tuananh.io.vn` (khi không có file `.env` trên Google AI Studio).
- Đặt `VITE_API_BASE_URL=http://127.0.0.1:5000` khi phát triển cục bộ với proxy trong `vite.config.ts`.
- Đặt `VITE_API_BASE_URL=` (rỗng) hoặc `off` / `none` để chạy chế độ cục bộ hoàn toàn.

## Lệnh phát triển nhanh

```bash
npm ci
npm run dev        # chạy dev server (Vite)
npm run typecheck  # kiểm tra TypeScript
npm test           # chạy unit tests (Vitest)
npm run build      # kiểm tra kiểu + build production ra dist/
```

## Đề xuất nâng cấp cho Google AI Studio

Xem chi tiết tại [DE_XUAT_TINH_NANG_AI_STUDIO.md](./DE_XUAT_TINH_NANG_AI_STUDIO.md) (kèm prompt mẫu copy-paste sẵn).
