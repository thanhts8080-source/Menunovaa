# Nova Menu Android UI concept

Đây là project Android Studio độc lập dựng lại bố cục menu theo ảnh/video tham chiếu:
- Aim, Play, Queue, Effects, Skins, Account, Tools
- Tab điều hướng, công tắc, lựa chọn và thanh trượt hoạt động trong giao diện.

## Giới hạn hiện tại
- Đây **không phải APK 8 Ball Pool đã được chỉnh sửa**.
- Project không chèn mã vào game, không hook tiến trình và không cung cấp tính năng tự động chơi/nhắm bắn trong trận trực tuyến.
- IPA chứa thư viện Mach-O dành cho iOS; không thể đưa trực tiếp `.dylib` sang Android. Muốn tích hợp hợp lệ cần mã nguồn Android tương ứng và điểm mở rộng được nhà phát triển cho phép.

## Mở project
1. Giải nén ZIP.
2. Mở thư mục `NovaMenuAndroid` bằng Android Studio.
3. Chờ Gradle Sync.
4. Chạy cấu hình `app` trên thiết bị Android hoặc emulator.

## Build APK bằng điện thoại (GitHub Actions)
1. Tạo repository GitHub mới, đặt tên `NovaMenuAndroid`.
2. Giải nén ZIP này trên điện thoại.
3. Tải toàn bộ nội dung thư mục lên repository GitHub (giữ nguyên thư mục `.github/workflows`).
4. Mở tab **Actions**, chọn workflow **Build Android APK**, rồi nhấn **Run workflow**.
5. Khi chạy xong, mở lần chạy mới nhất, kéo xuống **Artifacts**, tải `NovaMenuAndroid-debug`.
6. Giải nén artifact và cài `app-debug.apk` trên điện thoại.

Nếu GitHub hỏi bật Actions, chọn **I understand my workflows, go ahead and enable them**.
