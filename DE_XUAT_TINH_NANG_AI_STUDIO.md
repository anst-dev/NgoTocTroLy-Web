# Đề xuất Cải tiến & Bổ sung Tính năng — Ngô Tộc AI Web (gửi Google AI Studio)

> Tài liệu này được lập dựa trên việc rà soát trực tiếp mã nguồn `NgoTocTroLy-Web/` (commit `6e98392`) và backend ABP đang chạy tại `https://abp.tuananh.io.vn`.
> Mục tiêu: giúp cô chú, anh chị trong chi họ — đặc biệt người lớn tuổi — **dễ hiểu, mở lên dùng được ngay, mọi nút quan trọng đều hiện rõ**, không phải mò sâu vào các menu ẩn.

---

## 1. Tổng quan & Đánh giá hiện trạng

### 1.1. Điểm mạnh đã có
- **Kiến trúc 3 tầng chặt chẽ:** `Web (React/Vite PWA) → ABP REST API + OpenIddict (https://abp.tuananh.io.vn) → PostgreSQL 17 (VPS)`. Không có khóa DB trong client.
- **Xác thực cross-origin ổn định:** Đã chuyển sang OpenIddict Bearer Token (`POST /connect/token`, tự làm mới `refresh_token`, thu hồi qua `POST /connect/revocat`), không bị chặn bởi third-party cookie hay cross-origin CSRF trong Google AI Studio.
- **Đủ 4 phân hệ cốt lõi:** `Trợ lý AI (Chat)`, `Sơ đồ cây`, `Chi họ` (5 mục: Ngày giỗ, Chúc Tết, Mentor, Hỗ trợ, Lịch sử), `Đóng góp` (giọng nói + phỏng vấn từng bước).
- **Nền tảng tốt sẵn có:** Quy đổi Âm–Dương lịch, đọc TTS, ghi âm/nhận diện giọng nói, hỗ trợ PWA (`manifest`, service worker `vite-plugin-pwa`, `platform/pwa.ts`), hỗ trợ giao diện Sáng/Tối (`platform/theme.ts`), cỡ chữ lớn (`+18%`).

### 1.2. Các hạn chế UX & kỹ thuật phát hiện trong code hiện tại

| Vấn đề | Vị trí trong mã nguồn | Tác động tới người dùng |
|---|---|---|
| **Trộn dữ liệu mẫu và dữ liệu thật** | `src/domain/seed.ts`, `src/data/localRepository.ts`, `src/data/cloudSync.ts` | Khi chưa đăng nhập hoặc khi `localStorage` cũ đã lưu lẫn bản ghi mẫu (`Ngô Đình Khôi`, `Ngô Văn Phúc`, `Ngô Đức Minh`...) cùng bản ghi thật (`Ngô Sỹ Nhường`, `Ngô Sỹ Bình`...), Sơ đồ cây vẽ **song song 2 cây gia phả**. *(Đã kiểm tra DB Postgres thật: `AppCloudDocuments` chỉ có đúng 13 thành viên họ Ngô Sỹ, 11 quan hệ và 5 bài tri thức — không hề có dữ liệu mẫu trong DB.)* |
| **Đăng nhập ẩn sâu 3 bước** | `src/ui/shell/ProfileSheet.tsx` | Người dùng mới mở app không thấy nút đăng nhập đâu: phải bấm icon Hồ sơ góc phải → cuộn xuống đáy → bấm *"Hoặc đăng nhập bằng Email / Mật khẩu"* mới lộ form. Nút *"Đăng nhập bằng Google"* hiện không hoạt động với ABP. |
| **Nút cài app (PWA) giấu tận đáy sheet** | `src/ui/shell/ProfileSheet.tsx` | Không có popup/modal nhắc người dùng chưa cài; cô chú lớn tuổi không biết có thể thêm app ra màn hình chính như app điện thoại thật. |
| **Nhiều chức năng bị ẩn bên trong** | `ProfileSheet.tsx`, `TreeScreen.tsx`, `TopBar.tsx`, `BottomNav.tsx` | - Chọn danh tính *"Tôi đang tra cứu"* bị cắt cứng `.slice(0, 5)` nên **mất hết các thành viên đời 4**.<br>- Nút *"Duyệt đóng góp"* và số phiếu chờ duyệt giấu trong `ProfileSheet`.<br>- Nút đổi **Sáng / Tối** hoàn toàn chưa có trên UI dù `platform/theme.ts` đã viết sẵn.<br>- Nút tăng **cỡ chữ lớn** giấu trong sheet.<br>- Danh bạ A–Z trên điện thoại bị thu gọn thành thanh nhỏ ở đáy. |
| **Còn sót thuật ngữ kỹ thuật / cũ** | `ProfileSheet.tsx`, `ChatScreen.tsx`, `controller.ts` | Vẫn hiện chữ `"Firebase google-services.json"`, `"Cloud Firestore"`, `"Room"`, nhãn debug `"Tool: ..."`, `"AI mẫu • Cần Firebase cho Gemini"` — dễ gây bối rối cho người dùng cuối. |
| **Tên thành viên dài trên thẻ Sơ đồ cây bị cắt cụt** | `src/ui/tree/TreeScreen.tsx`, `tree.module.css` | Các tên như `Nguyễn Thị H...`, `Ngô Quang N...`, `Ngô Thị Thươ...` bị cắt dấu `...` gây khó đọc. |
| **Backend có sẵn tính năng nhưng Web chưa nối** | `abp-supabase` API | - Chuông thông báo realtime: `GET/POST /api/app/notification`, `GET /api/app/notification/unread-count`, SignalR `/signalr-hubs/notifications`.<br>- Xóa bản ghi (Admin): `DELETE /api/app/cloud-document/{collection}/{id}`.<br>- Quyền Admin: UI đang cho phép tự gạt công tắc `toggleAdminOrElder()` thay vì khóa theo role thật từ ABP. |

---

## 2. Nhóm P0 — Bắt buộc làm ngay (Cốt lõi trải nghiệm & dữ liệu sạch)

### P0.1. Màn hình Đăng nhập đầu tiên (Login-First / Welcome Gate)
- **Khi nào hiện:** Tự động hiển thị toàn màn hình ngay khi mở app nếu `isAbpApiConfigured && !auth.isSignedIn` (và người dùng chưa chọn *"Xem thử dữ liệu mẫu"*).
- **Thiết kế giao diện (thân thiện với người lớn tuổi):**
  - Nền trang trọng tông đỏ son / vàng đồng giống nhận diện Ngô Tộc AI, logo Nhà thờ họ + tiêu đề rõ ràng: **"Ngô Tộc AI — Sổ Gia Phả & Trợ Lý Họ Ngô"**.
  - **Form hiển thị trực diện ngay, KHÔNG giấu sau nút bấm mở rộng:**
    - Ô **Tài khoản hoặc Email** (chấp nhận cả `admin` lẫn `email@domain.com` — khớp OpenIddict `/connect/token`).
    - Ô **Mật khẩu** có nút con mắt hiện/ẩn mật khẩu.
    - Nút chính **"Đăng nhập"** to, rõ, cao tối thiểu `52px`.
    - Chuyển tab gọn **"Đăng nhập" | "Đăng ký tài khoản mới"** (thêm ô Họ tên khi đăng ký).
    - **Bỏ nút "Đăng nhập bằng Google"** khi đang chạy backend ABP (vì backend chưa hỗ trợ Google OAuth — tránh bấm vào báo lỗi).
  - Một nút phụ nhỏ bên dưới: **"Xem thử dữ liệu mẫu (không cần đăng nhập)"**. Nếu chọn chế độ này, hiện một thanh nhắc mảnh phía trên: *"Đang xem dữ liệu mẫu — [Đăng nhập] để xem gia phả thật"*.
  - Ghi nhớ phiên đăng nhập tự động qua `abpTokenStore` (chỉ yêu cầu đăng nhập lại khi đăng xuất hoặc refresh token hết hạn).
  - **Sau khi đăng nhập thành công:** Hiện trạng thái ngắn *"Đang đồng bộ gia phả từ máy chủ…"* trong lúc kéo dữ liệu thật từ ABP rồi mới mở vào app (không để nháy dữ liệu mẫu).

### P0.2. Modal mời cài App vào Màn hình chính (PWA Install Modal)
- **Điều kiện hiển thị tự động:**
  - Chỉ hiện khi **`!isStandalone()`** (tức là người dùng chưa cài hoặc đang mở bằng trình duyệt web thay vì icon ngoài màn hình chính).
  - Khi người dùng bấm **"Để sau"**, lưu mốc thời gian vào `localStorage` (vd: `ngotoc.pwaModalDismissedAt`) và **không tự hiện lại trong 7 ngày**.
  - Nên hiện sau khi đăng nhập xong (hoặc khi người dùng vào màn hình chính được 2–3 giây) để không chồng chéo với form đăng nhập.
  - Ngoài modal tự động, đặt thêm nút nhỏ dễ thấy **"Cài app"** trên `TopBar` (chỉ hiện khi `!isStandalone()`) để người dùng mở lại modal bất cứ lúc nào.
- **Nội dung thông điệp (giải tỏa nỗi ngại tải app của cô chú lớn tuổi):**
  - Tiêu đề: **"Thêm Ngô Tộc AI vào Màn hình chính"**
  - Phụ đề: *"Mở nhanh như ứng dụng điện thoại — không cần vào App Store hay CH Play"*
  - 3 dòng lợi ích nổi bật kèm icon rõ ràng:
    1. **Siêu nhẹ, không chiếm dung lượng máy:** *"Chỉ nhẹ khoảng **1 tấm hình (~1–2 MB)**, không làm đầy bộ nhớ điện thoại."*
    2. **Mở 1 chạm, chữ to toàn màn hình:** *"Chạm biểu tượng Ngô Tộc AI ngay ngoài màn hình chính, không vướng thanh địa chỉ trình duyệt."*
    3. **Xem cả khi mạng yếu / mất sóng:** *"Sơ đồ gia phả & lịch giỗ đã lưu sẵn để tra cứu lúc về quê."*
- **Hành vi riêng theo 3 loại trình duyệt thực tế ở Việt Nam:**
  1. **Android / Chrome / Edge (`beforeinstallprompt` sẵn sàng):**
     - Nút chính lớn **"Thêm vào Màn hình chính ngay"** → gọi `install()` 1 chạm.
     - Nút phụ **"Để sau (7 ngày)"**.
  2. **iPhone / iPad (iOS Safari — không có `beforeinstallprompt`):**
     - Hiển thị hướng dẫn trực quan 3 bước kèm icon minh họa:
       1. Nhấn nút **Chia sẻ (ô vuông mũi tên lên ↑)** ở thanh dưới Safari.
       2. Cuộn chọn **"Thêm vào Màn hình chính"**.
       3. Nhấn **"Thêm"** ở góc trên bên phải.
     - Kèm nút **"Đã hiểu, để sau"**.
  3. **Trình duyệt nhúng trong Zalo / Facebook (rất phổ biến khi gửi link cho họ hàng):**
     - Nhận diện User-Agent chứa `Zalo`, `FBAN`, `FBAV`, `FB_IAB`, `Messenger`.
     - Hiển thị nhắc rõ: *"Bạn đang mở link trong Zalo/Facebook nên chưa cài được trực tiếp. Hãy bấm nút **⋯** ở góc trên → chọn **Mở bằng Safari / Chrome** rồi thêm vào màn hình chính nhé."*
     - Kèm nút **"Sao chép đường dẫn"** để dự phòng.
- **Tái sử dụng:** Tận dụng sẵn hook `useInstallPrompt()`, `isIos()`, `isStandalone()` tại `src/platform/pwa.ts`.

### P0.3. Làm sạch triệt để dữ liệu mẫu bị trộn lẫn (Clean Seed & Sync Hygiene)
- **Nguyên nhân lỗi 2 cây song song:** `cloudSync.ts` chỉ loại `SAMPLE_SEED_IDS` khi nhận snapshot có bản ghi thật, nhưng trước khi đăng nhập (hoặc nếu `localStorage` đã lưu lẫn mẫu + thật) `localRepository.ts` vẫn giữ dữ liệu mẫu.
- **Cách sửa dứt điểm:**
  1. Trong `localRepository.ts` (`loadDb()`): nếu danh sách `members` đã có bất kỳ bản ghi nào **không** thuộc `SAMPLE_SEED_IDS`, tự động lọc bỏ toàn bộ bản ghi mẫu cũ trên tất cả collection (`members`, `relationships`, `tetSchedules`, `supportRequests`, `knowledge`).
  2. Khi ở chế độ kết nối ABP backend đã đăng nhập: không tự chèn dữ liệu mẫu vào `db` khi cloud chưa tải xong; nếu một collection trên server đang trống (vd `tet_schedules`, `support_requests`), hiển thị trạng thái trống rõ ràng (*"Chưa có tuyến chúc Tết nào — bấm + để tạo"*) thay vì hiện dữ liệu giả.
  3. Trong màn Hồ sơ / Cài đặt, thêm nút **"Đồng bộ lại từ máy chủ"** (xóa cache `ngotoc.db.v1` rồi kéo toàn bộ dữ liệu mới nhất từ ABP API) để cô chú nào bị kẹt cache cũ xử lý 1 chạm là sạch.
  4. Lưu ý ở `controller.ts`: khi `members` chỉ có dữ liệu thật (`m_ngo_sy_tuan_anh`...), đảm bảo `activeMember` chọn đúng thành viên thật, không nhắc lại `m_anh_minh`.

---

## 3. Nhóm P1 — Hiển thị trực diện, không ẩn phía trong

### P1.1. Thanh TopBar & Trạng thái trực quan
- Hiện rõ trên thanh trên cùng (tùy kích thước màn hình, không gây chật):
  - **Trạng thái tài khoản & đồng bộ:** Chip ngắn (`Đã đồng bộ` / `Ngoại tuyến` / `Dữ liệu mẫu`), nếu chưa đăng nhập thì hiện thẳng nút **"Đăng nhập"**.
  - **Nút tăng/giảm cỡ chữ nhanh (`A+`)**: đưa ra ngoài thay vì giấu trong `ProfileSheet`.
  - **Nút chuyển giao diện Sáng / Tối** (mặt trời / mặt trăng): nối vào `applyTheme()` đã có sẵn ở `src/platform/theme.ts`.
  - **Nút "Cài app"** gọn (chỉ hiện khi `!isStandalone()`), bấm để mở lại Modal P0.2.
  - **Chuông Thông báo** kèm badge số chưa đọc — nối trực tiếp tới backend ABP:
    - `GET /api/app/notification/unread-count`
    - `GET /api/app/notification`
    - `POST /api/app/notification/{id}/mark-as-read`
    - `POST /api/app/notification/mark-all-as-read`
    - Realtime qua SignalR `/signalr-hubs/notifications` (dùng access token Bearer hoặc polling dự phòng).

### P1.2. Bộc lộ đầy đủ thao tác trên Sơ đồ cây & Danh bạ
- **Thanh chuyển 3 chế độ trực diện** (thay vì 2 chế độ và giấu Danh bạ ở đáy trên điện thoại):
  - **`Sơ đồ cây` | `Danh bạ A–Z` | `Theo từng đời`**
- **Cải thiện thẻ thành viên trên Sơ đồ cây:**
  - Cho phép **họ tên xuống 2 dòng** (hoặc nới rộng nhẹ chiều rộng node) để hết lỗi cắt chữ `Nguyễn Thị H...`, `Ngô Quang N...`, `Ngô Thị Thươ...`.
  - Gắn nhãn rõ các thao tác thanh công cụ cây: **`Thu phóng (+ / -)`**, **`Căn giữa / Xem hết`**, **`+ Thêm thành viên`** (kích thước vùng chạm tối thiểu `48×48px`).
- **Sheet chi tiết thành viên** (khi chạm vào 1 người trên cây hoặc danh bạ):
  - Hiện dãy nút hành động lớn ngay đầu sheet: **Gọi điện**, **Zalo**, **Facebook**, **Chỉ đường mộ phần** (chỉ hiện/bật khi có dữ liệu tương ứng), **Sửa thông tin**, **Đặt làm "Tôi"**.
  - Thêm nút **Xóa thành viên** (chỉ hiện cho `ADMIN_ELDER`, có hộp thoại xác nhận nhập/bấm lại lần 2) — nối tới endpoint có sẵn `DELETE /api/app/cloud-document/members/{id}` và xóa các `relationships` liên quan.

### P1.3. Badge trực tiếp, chọn danh tính đủ người & phân quyền chuẩn
- **Badge số đỏ trực tiếp trên tab `Đóng góp`** ở BottomNav / NavigationRail khi `ADMIN_ELDER` có phiếu `PENDING` chờ duyệt (không giấu nút duyệt trong `ProfileSheet`).
- **Chọn danh tính "Tôi là ai":**
  - Bỏ giới hạn `.slice(0, 5)` trong `ProfileSheet.tsx` (đang cắt mất toàn bộ con cháu đời 4 như Ngô Sỹ Tuấn Anh, Thương, Phong...).
  - Thêm ô tìm kiếm nhanh + hiển thị tất cả thành viên còn sống.
  - Lưu `linked_member_id` lên document `users/{uid}` trên ABP backend để đồng bộ danh tính giữa điện thoại và máy tính.
- **Khóa quyền Admin theo role thật của backend:**
  - Khi `auth.isSignedIn`, quyền `isAdminOrElder` lấy tuyệt đối từ `auth.role === 'ADMIN_ELDER'`, **ẩn công tắc tự gạt quyền Admin** để tránh người thường tưởng mình có quyền duyệt rồi lưu bị lỗi 403 từ backend.
  - Chỉ giữ công tắc mô phỏng Admin khi người dùng đang ở chế độ xem thử dữ liệu mẫu.

### P1.4. Làm sạch ngôn ngữ giao diện (thân thiện với gia đình)
- Thay toàn bộ thuật ngữ kỹ thuật còn sót trong `ProfileSheet.tsx`, `ChatScreen.tsx`, `controller.ts`, `cloudSync.ts`:
  - `"Firebase google-services.json"` → `"Máy chủ Gia phả Họ Ngô"`
  - `"Cloud Firestore"` → `"Máy chủ Gia phả (Cloud)"`
  - `"Room + Cloud Firestore"` → `"Lưu trên máy & đồng bộ máy chủ"`
- Với người dùng thường, **ẩn nhãn debug** `"Tool: ..."` và `"AI mẫu • Cần Firebase cho Gemini"` trên bong bóng chat (chỉ giữ badge nhỏ dễ hiểu hoặc chuyển vào mục "Thông tin kỹ thuật" trong cài đặt).

### P1.5. Nhập / Đồng bộ người từ Danh bạ điện thoại, Gọi nhanh & Mở Zalo 1 chạm
- **Giới hạn thực tế của trình duyệt (bảo mật):** Trình duyệt web **không cho phép** tự động đọc/đồng bộ ngầm toàn bộ danh bạ điện thoại trong nền. Vì vậy cần hỗ trợ **2 cách chọn lọc do người dùng chủ động cho phép**:
  1. **Contact Picker API (`navigator.contacts.select(['name', 'tel'], { multiple: true })`)** — hoạt động trên **Android Chrome / Edge**:
     - Thêm nút **"Chọn từ danh bạ điện thoại"** ở màn Danh bạ / Thêm thành viên / Đóng góp.
     - Cho phép chọn nhiều người thân 1 chạm → tự điền `fullName`, `phone`, và tự tạo `zaloLink = https://zalo.me/<SĐT đã chuẩn hóa>`.
  2. **Nhập file danh bạ vCard (`.vcf`) / `.csv`** — hoạt động trên **iPhone / iPad Safari & máy tính** (đọc & phân tích 100% cục bộ bằng JS, không upload cả danh bạ riêng tư lên máy chủ):
     - Tự lọc gợi ý theo họ (vd: `"Ngô"`) hoặc đối chiếu trùng tên / SĐT với thành viên sẵn có trong gia phả.
     - Hiện danh sách tích chọn để người dùng **chỉ thêm đúng người trong họ** hoặc **cập nhật nhanh SĐT / link Zalo** cho thành viên đã có.
- **Gọi nhanh & kiểm tra / mở Zalo 1 chạm:**
  - Tái sử dụng nút **Gọi điện (`tel:`)** và **Zalo (`https://zalo.me/<SĐT>`)** đã có sẵn ở `DirectoryView.tsx` và `platform/intents.ts`.
  - *Lưu ý:* Zalo không có API web công khai để kiểm tra ngầm xem một SĐT có tài khoản Zalo hay chưa — bấm thẳng `https://zalo.me/<SĐT>` là cách chuẩn và an toàn nhất để xem/nhắn tin ngay trên app Zalo.

---

## 4. Nhóm P2 — Nâng cấp tính năng giá trị cao (Giai đoạn tiếp theo)

1. **Kết nối Gemini AI trực tiếp:** Bổ sung tùy chọn gọi Gemini qua proxy endpoint trên ABP backend (bảo mật API key trên VPS) hoặc biến cấu hình trên AI Studio, thay vì phụ thuộc Firebase AI Logic (`firebase/ai`).
2. **Quản lý quan hệ linh hoạt:** Cho phép thêm/sửa/xóa quan hệ (`Cha`, `Mẹ`, `Vợ / Chồng`) trực tiếp trong màn chi tiết thành viên (hiện chỉ chọn được 1 quan hệ khi tạo mới).
3. **Cập nhật ngày giỗ & mộ phần 1 chạm:** Trong form thêm/sửa thành viên, cho bật "Đã khuất", chọn ngày/tháng Âm lịch (có tháng nhuận), nhập tiểu sử ngắn và nút **"Lấy tọa độ GPS vị trí mộ hiện tại"**.
4. **Xuất & chia sẻ tiện ích cho dòng họ:**
   - Xuất Sơ đồ gia phả ra ảnh PNG chất lượng cao hoặc PDF để in treo ở nhà thờ họ / gửi nhóm Zalo.
   - Xuất danh sách ngày giỗ ra file lịch `.ics` để cô chú thêm 1 lần vào Lịch iPhone / Google Calendar nhắc giỗ hàng năm.
5. **Tối ưu Sơ đồ cây khi gia phả lớn:** Bộ lọc theo nhánh/đời, nút thu gọn/mở rộng từng nhánh con khi số lượng thành viên vượt 50–100 người.
6. **Gắn ảnh đại diện & album kỷ niệm:** Cho phép tải ảnh chân dung trực tiếp từ điện thoại ở màn sửa thành viên (nén canvas ≤200KB như đã làm sẵn ở tab `Đóng góp`).

---

## 5. Ràng buộc kiến trúc BẮT BUỘC khi sửa trên Google AI Studio

Để không làm hỏng kết nối tới VPS và giữ an toàn cho DB, Google AI Studio **phải tuân thủ**:

1. **Kiến trúc 3 tầng nghiêm ngặt:** `Web → ABP REST API (https://abp.tuananh.io.vn) → PostgreSQL`.
   - **KHÔNG** cài `@supabase/supabase-js`, không dùng Firestore/Firebase làm DB gia phả, không nhúng thông tin kết nối Postgres vào code Web.
2. **Giữ nguyên các module kết nối ABP đã kiểm chứng:**
   - `src/data/backendConfig.ts` (`VITE_API_BASE_URL` mặc định `https://abp.tuananh.io.vn`, hỗ trợ tắt cloud khi rỗng/`off`/`none`).
   - `src/data/abpTokenStore.ts` (lưu token an toàn trong iframe + single-flight auto-refresh).
   - `src/data/abpAuth.ts` (OpenIddict `POST /connect/token`, `POST /api/account/register` không cần CSRF, `POST /connect/revocat` khi đăng xuất, `credentials: 'omit'`).
   - `src/data/abpApiAdapter.ts` (gắn `Authorization: Bearer <token>`, retry 1 lần khi 401; giữ phương thức `deleteDoc` gọi `DELETE /api/app/cloud-document/{collection}/{id}` nếu bổ sung tính năng xóa).
3. **Không làm vỡ các test và build hiện có:**
   - Nếu đổi chuỗi text đã có test assert (như `shell.test.tsx`), cập nhật lại test tương ứng.
   - Sau mỗi đợt thay đổi phải pass: `npm run typecheck && npm test && npm run build`.
4. **Không đẩy file bí mật:** Không tạo/hardcode mật khẩu `admin`, API key riêng tư hoặc file `.env` cục bộ lên repo.

---

## 6. Lộ trình triển khai đề xuất

- **Đợt 1 (Ưu tiên cao nhất — P0):**
  1. Màn hình Đăng nhập đầu tiên (Welcome Gate — bỏ nút Google trên ABP, hiện thẳng form tài khoản/mật khẩu).
  2. Modal mời cài App PWA (nhấn mạnh siêu nhẹ ~1 tấm hình, không tốn dung lượng, hướng dẫn riêng Android / iOS / Zalo-Facebook, nhớ 7 ngày).
  3. Lọc sạch hoàn toàn dữ liệu mẫu trộn lẫn + nút *"Đồng bộ lại từ máy chủ"*.
- **Đợt 2 (Tối ưu hiển thị trực diện — P1):**
  1. TopBar thêm nút `Cài app`, `A+`, `Sáng/Tối`, `Đăng nhập` rõ ràng, và Chuông thông báo nối ABP `/api/app/notification` + SignalR.
  2. Sơ đồ cây thêm tab trực tiếp `Danh bạ A–Z`, hiển thị tên 2 dòng không bị cắt cụt, thêm nút Xóa (Admin) nối `DELETE /api/app/cloud-document/...`.
  3. Badge đỏ đếm phiếu chờ duyệt trên tab `Đóng góp`; bỏ `.slice(0, 5)` ở danh sách chọn danh tính; khóa quyền Admin theo role thật.
  4. Dọn sạch toàn bộ chữ `"Firebase"`, `"Firestore"`, `"Room"`, `"Tool:"` khỏi UI người dùng thường.
- **Đợt 3 (Mở rộng — P2):**
  1. Proxy Gemini AI qua backend, quản lý quan hệ đa dạng, xuất PNG/PDF & lịch giỗ `.ics`, lọc/thu gọn nhánh cây, ảnh kỷ niệm.

---

## 7. Prompt mẫu sẵn dùng (copy-paste thẳng vào Google AI Studio)

```text
Hãy đọc kỹ file DE_XUAT_TINH_NANG_AI_STUDIO.md và triển khai ĐỢT 1 (P0) trước, sau đó báo cáo để tôi duyệt trước khi làm Đợt 2 (P1).

Yêu cầu bắt buộc trong Đợt 1 (P0):
1. Màn hình Đăng nhập đầu tiên (Welcome Gate):
   - Hiện ngay khi mở app nếu backend ABP đã cấu hình (isAbpApiConfigured) và người dùng chưa đăng nhập (không giấu trong ProfileSheet).
   - Hiển thị thẳng ô Tài khoản/Email + Mật khẩu (có nút hiện/ẩn mật khẩu), nút "Đăng nhập" lớn (>=52px), tab "Đăng ký mới". Bỏ nút "Đăng nhập bằng Google" khi chạy backend ABP.
   - Có nút phụ "Xem thử dữ liệu mẫu (không cần đăng nhập)" kèm thanh nhắc rõ khi đang ở chế độ xem thử.
   - Sau khi đăng nhập thành công, hiển thị trạng thái "Đang đồng bộ gia phả từ máy chủ..." và chỉ hiển thị dữ liệu thật từ ABP (không nháy dữ liệu mẫu).

2. Modal mời cài App vào Màn hình chính (PWA Install Modal):
   - Tự hiện khi !isStandalone() và người dùng chưa bấm "Để sau" trong vòng 7 ngày (lưu localStorage).
   - Hiện thêm nút "Cài app" trên TopBar khi chưa cài để mở lại bất cứ lúc nào.
   - Thông điệp rõ ràng, dễ hiểu cho người lớn tuổi: "Thêm Ngô Tộc AI vào Màn hình chính — Siêu nhẹ, không chiếm dung lượng máy (chỉ nhẹ bằng 1 tấm hình ~1–2 MB), không cần App Store / CH Play, mở 1 chạm như ứng dụng thật, xem được cả khi mất mạng."
   - Xử lý riêng 3 trường hợp: Android/Chrome (nút gọi beforeinstallprompt), iPhone/iPad Safari (hướng dẫn 3 bước Chia sẻ -> Thêm vào Màn hình chính -> Thêm), trình duyệt nhúng Zalo/Facebook (hướng dẫn bấm ⋯ -> Mở bằng Safari/Chrome + nút sao chép link).

3. Xử lý sạch dữ liệu mẫu bị trộn lẫn:
   - Sửa localRepository.ts: khi phát hiện có bản ghi thật trong localStorage, tự lọc bỏ toàn bộ SAMPLE_SEED_IDS cũ khỏi mọi collection.
   - Khi đã đăng nhập ABP, không tự chèn gia phả mẫu vào dữ liệu thật.
   - Thêm nút "Đồng bộ lại từ máy chủ" (xóa cache local và tải lại toàn bộ từ ABP).

Ràng buộc kiến trúc:
- Giữ nguyên kiến trúc 3 tầng Web -> ABP Backend (https://abp.tuananh.io.vn) -> Postgres.
- KHÔNG thêm Supabase hay Firestore client cho dữ liệu gia phả.
- Giữ nguyên src/data/backendConfig.ts, src/data/abpTokenStore.ts, src/data/abpAuth.ts, src/data/abpApiAdapter.ts (OpenIddict Bearer token, credentials: 'omit').
- Sau khi sửa xong, đảm bảo pass `npm run typecheck`, `npm test` (cập nhật test nếu đổi text UI), và `npm run build`.
```
