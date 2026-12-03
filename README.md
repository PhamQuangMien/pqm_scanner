# PQM Scanner

Máy quét tài liệu cá nhân cho Android. Tài liệu được lưu hoàn toàn trên thiết bị:
không tài khoản, không backend, không tự động tải tài liệu lên mạng.

## Tải ứng dụng

**[Tải APK mới nhất](https://github.com/PhamQuangMien/pqm_scanner/releases/latest/download/PQMScanner-latest.apk)**

- Trang phát hành: <https://github.com/PhamQuangMien/pqm_scanner/releases>
- Phiên bản mới nhất: xem trang Releases hoặc `update.json`.
- Yêu cầu: Android 7.0+ (API 24), CPU ARM (`arm64-v8a` hoặc `armeabi-v7a`).
  Google Play Services cần cho Quick Scanner (ML Kit Document Scanner).
- SHA-256 và ghi chú phát hành: xem GitHub Release tương ứng hoặc
  [`update.json`](https://github.com/PhamQuangMien/pqm_scanner/blob/main/update.json).

> **2.0.0 là Release Candidate**, chưa nghiệm thu trên thiết bị thật. Hãy sao lưu
> dữ liệu trước khi nâng cấp. Application ID, chữ ký và dữ liệu được giữ nguyên.

## Tính năng chính

- **Quét**: Quick Scanner Google ML Kit (mặc định) hoặc Smart Scanner CameraX
  (beta) với overlay mép, chụp nhiều trang, chỉnh 4 góc, auto capture tùy chọn.
- **Chất lượng ảnh**: preview 1600–2048 px, bộ lọc native Tự động/Màu đẹp/Văn bản/
  Trắng đen/Xám/Hóa đơn/Sách/Thẻ/Tùy chỉnh; khử bóng, làm trắng nền, giữ dấu đỏ
  và chữ ký; kiểm tra chất lượng ảnh.
- **Chỉnh sửa không phá hủy**: crop 4 góc, xoay, filter, sáng/tương phản/nét/bão
  hoà; ảnh gốc luôn được giữ.
- **PDF**: A4/auto/Letter, 150/200/300/400 DPI hoặc ảnh gốc, PDF tìm kiếm được,
  watermark, số trang, mật khẩu; nén thật và báo dung lượng trước/sau.
- **OCR tiếng Việt on-device**: số ký hiệu, ngày, cơ quan, trích yếu, loại văn bản,
  người ký, chức vụ; luôn có bước xác nhận/sửa.
- **Thư viện**: thư mục, yêu thích, tìm kiếm có/không dấu, thùng rác.
- **Công cụ PDF**: ghép, tách, xóa/sắp xếp trang, nén, PDF→ảnh, ảnh→PDF, mật khẩu.
- **Backup**: mã hóa AES-256-GCM + Argon2id; restore có kiểm tra và rollback.
- **Bảo mật**: PIN/sinh trắc học, chặn screenshot khi khóa; không telemetry,
  không quảng cáo.

## Cập nhật

Ứng dụng kiểm tra GitHub Releases tối đa 24 giờ/lần (hoặc kiểm tra thủ công trong
Cài đặt). Bản cập nhật được xác minh SHA-256, package ID và chứng chỉ ký trước khi
mở system installer; ứng dụng không tự cài im lặng.

## Quyền riêng tư

- Dữ liệu nằm trong vùng riêng của ứng dụng; `allowBackup=false`.
- Quyền camera chỉ dùng cho Smart Scanner; Quick Scanner dùng giao diện Google.
- Tệp nhập đi qua Storage Access Framework; không yêu cầu quyền đọc/ghi toàn bộ
  bộ nhớ.
- Kết nối mạng chỉ dùng để kiểm tra/tải bản cập nhật từ GitHub.

## Phạm vi repository

Repo này **chỉ chứa** `README.md`, `update.json` và APK trong GitHub Releases.
**Mã nguồn và khóa ký không được công bố** tại đây.
