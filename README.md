# Landing page — Dueloop / Nhắc gia hạn

Tên app (chủ dự án chốt 2026-12-21): **Dueloop: Subscription Tracker** (tiếng Anh, viết tắt "Dueloop", gói Pro "Dueloop Pro") và **Nhắc gia hạn** (tiếng Việt, gói Pro "Nhắc gia hạn Pro"). "Renew" chỉ còn là tên project/code.

Trang giới thiệu tĩnh (HTML + CSS, không JavaScript, không build). Thiết kế: `docs/design-for-code/Landing page@1x.png`.

Thư mục này nằm ở gốc repo, ngoài `Renew/`, nên không bị Xcode đóng gói vào app.

```
landing/
  index.html        # trang giới thiệu (tiếng Việt)
  index-en.html     # trang giới thiệu (tiếng Anh), link "English"/"Tiếng Việt" ở menu
  privacy.html      # chính sách quyền riêng tư (tiếng Việt)
  privacy-en.html   # chính sách quyền riêng tư (tiếng Anh), nút chuyển ngôn ngữ ở header
  styles.css        # token màu giống app (CLAUDE.md)
  assets/logo.svg   # logo + favicon, cùng hình học với RenewLogo.swift
```

## Xem thử

Mở thẳng `landing/index.html` trong trình duyệt, hoặc:

```bash
python3 -m http.server 8000 --directory landing   # rồi mở http://localhost:8000
```

## Cần thay trước khi đăng

| Chỗ giữ | Ở đâu | Thay bằng |
|---|---|---|
| `APP_STORE_URL` | 3 nút tải trong `index.html` và `index-en.html` | Link App Store của app |
| `[TÊN NHÀ PHÁT TRIỂN]` / `[DEVELOPER NAME]` | footer mọi trang, mục "Chúng tôi là ai" | Tên hiển thị trên App Store |
| `[EMAIL HỖ TRỢ]` / `[SUPPORT EMAIL]` | footer, chính sách (có `mailto:`) | Email hỗ trợ |

Sau khi đăng, điền `AppLinks.privacyPolicy` (URL của `privacy.html` hoặc `privacy-en.html`) và `AppLinks.support` trong app.

## Nguyên tắc

- **Không tải gì từ bên ngoài**: không Google Fonts, không analytics, không pixel, không script. Trang nói "không theo dõi" thì chính trang cũng không theo dõi. Font dùng font hệ thống (SF Pro trên máy Apple).
- **Nội dung phải khớp app thật.** Đã sửa so với mockup:
  - Xuất CSV miễn phí → nằm ở cột Miễn phí, không ở Pro.
  - Chưa bật đồng bộ iCloud → không quảng cáo iCloud (thẻ quyền riêng tư ghi "Chỉ nằm trên máy bạn").
  - Chủ đề và icon app thay thế chưa có → bỏ khỏi danh sách Pro. Danh sách Pro giống `PaywallView`.
  - Màn Thêm vẽ theo bản mới: gợi ý cuộn ngang, "+ Tự nhập" hàng riêng.
  Khi bật iCloud hoặc thêm tính năng Pro, sửa lại bảng giá, thẻ quyền riêng tư và câu hỏi "Đổi iPhone".
- **Chính sách quyền riêng tư phải mô tả đúng app đang phát hành.** Đã sửa so với mockup:
  - Không có đồng bộ iCloud (CloudKit chưa bật): bỏ phần CloudKit và cách xoá dữ liệu iCloud, thay bằng "Sao lưu của iOS".
  - Bỏ mục "Ảnh" và "ghi chú", "màu" khỏi danh sách dữ liệu: app chưa có chỗ chọn ảnh làm icon hay nhập ghi chú (model có trường nhưng chưa có giao diện); màu theo danh mục.
  - "Thông báo trong app trước khi chính sách đổi" → "trên trang này và trong ghi chú phiên bản trên App Store" (app không kết nối mạng nên không tự báo được).
  Khi bật iCloud, thêm chọn ảnh hay ô ghi chú: sửa **cả hai bản** chính sách, đổi ngày cập nhật, và kiểm tra lại `PrivacyInfo.xcprivacy` + nhãn quyền riêng tư trên App Store Connect.
- Giá Pro trên trang (`9,99 US$`) là giá tham khảo, kèm dòng "Giá trên App Store có thể khác theo khu vực". Đổi giá trên App Store Connect thì sửa ở đây.
- **Tên tiếng Việt trùng cụm từ thường dùng:** khi nói về tính năng, viết "lời nhắc trước ngày gia hạn" chứ không viết "nhắc gia hạn", để không lẫn với tên app.
- **Hai ngôn ngữ đi theo cặp:** `index.html` ↔ `index-en.html`, `privacy.html` ↔ `privacy-en.html`. Sửa nội dung thì sửa cả hai bản. Bản tiếng Anh dùng đúng chuỗi tiếng Anh của app (String Catalog) và số liệu mẫu bằng USD (tổng $86.40; các danh mục cộng lại đúng tổng).
- Màn hình app trong khung iPhone vẽ bằng HTML/CSS và icon tự vẽ, không dùng SF Symbols hay logo dịch vụ (cùng quy tắc 5.2.1 của app).
