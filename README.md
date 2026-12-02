# PQM Scanner

Máy quét tài liệu cá nhân cho Android. Tài liệu được lưu hoàn toàn trên thiết bị:
không tài khoản, không backend, không tự động tải tài liệu lên mạng.

## Tải ứng dụng

**[Tải APK mới nhất](https://github.com/PhamQuangMien/pqm_scanner/releases/latest/download/PQMScanner-latest.apk)**

- Trang phát hành: <https://github.com/PhamQuangMien/pqm_scanner/releases>
- Phiên bản mới nhất: xem trang Releases hoặc `update.json`.
- Yêu cầu: Android 7.0+ (API 24), Google Play Services cho ML Kit Document Scanner,
  CPU ARM (`arm64-v8a` hoặc `armeabi-v7a`). Bản phát hành không hỗ trợ emulator x86.
- SHA-256 và ghi chú phát hành: xem trong GitHub Release tương ứng hoặc
  [`update.json`](https://github.com/PhamQuangMien/pqm_scanner/blob/main/update.json).

## Tính năng

- Quét bằng camera trong ứng dụng; tự nhận diện mép, cắt phối cảnh bằng OpenCV,
  chụp thủ công nhiều trang, thumbnail, xoay và bộ lọc ảnh.
- Lưu nhanh PDF A4/auto/Letter, JPEG nhúng trực tiếp, PDF tìm kiếm được.
- OCR tiếng Việt trên thiết bị, trích số ký hiệu/ngày/trích yếu có xác nhận.
- Quản lý thư mục, tìm kiếm, thùng rác; công cụ ghép/tách/xóa/sắp xếp/nén/mật
  khẩu PDF.
- Sao lưu mã hóa AES-256-GCM + Argon2id; khóa ứng dụng PIN/sinh trắc học.
- Không telemetry, không quảng cáo, không tự tải tài liệu lên máy chủ.

## Cập nhật

Ứng dụng kiểm tra GitHub Releases tối đa 24 giờ/lần (hoặc kiểm tra thủ công trong
Cài đặt). Bản cập nhật được xác minh SHA-256, package ID và chứng chỉ ký trước khi
mở system installer; ứng dụng không tự cài im lặng.

Nếu bản cũ báo **“GitHub API không cung cấp versionCode/SHA-256”**, hãy tải APK
mới nhất ở trên và cài thủ công một lần. Từ bản 1.0.2, ứng dụng tự đọc manifest
qua GitHub API khi `raw.githubusercontent.com` bị chặn; các bản sau tự cập nhật.

## Quyền riêng tư

- Dữ liệu nằm trong vùng riêng của ứng dụng; `allowBackup=false`.
- Ứng dụng xin quyền camera để mở màn hình quét; ảnh được xử lý cục bộ (bao gồm
  OpenCV nhận diện mép) và lưu trên thiết bị. Tệp nhập đi qua Storage Access
  Framework; không yêu cầu quyền đọc/ghi toàn bộ bộ nhớ.
- Kết nối mạng chỉ dùng để kiểm tra/tải bản cập nhật từ GitHub.
