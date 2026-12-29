# Tải GwaiBot

| Máy của bạn | Tải xuống |
|---|---|
| **Windows** (64-bit) | [GwaiBot-Windows.exe](https://github.com/vanphappi/gwaibot-download/releases/latest/download/GwaiBot-Windows.exe) |
| **Mac** (macOS 13 trở lên, chip Apple hoặc Intel) | [GwaiBot-Mac.dmg](https://github.com/vanphappi/gwaibot-download/releases/latest/download/GwaiBot-Mac.dmg) |
| **Linux** (64-bit) | [GwaiBot-Linux.AppImage](https://github.com/vanphappi/gwaibot-download/releases/latest/download/GwaiBot-Linux.AppImage) |

## Cần chuẩn bị

- **Docker**: cài [Docker Desktop](https://www.docker.com/products/docker-desktop/) trên Windows và Mac, hoặc Docker kèm Docker Compose trên Linux. Mở Docker trước khi mở GwaiBot.
- **Khoá API gwai** để đăng nhập.
- **Mạng ổn định**: lần mở đầu tiên GwaiBot tải thêm vài GB.

## Cài đặt

Bản cài chưa có chữ ký số nên máy sẽ hiện cảnh báo ở lần mở đầu.

**Windows**
1. Chạy `GwaiBot-Windows.exe`.
2. Nếu hiện "Windows protected your PC", bấm **More info**, rồi **Run anyway**.

**Mac**
1. Mở `GwaiBot-Mac.dmg` và kéo GwaiBot vào thư mục Applications.
2. Mở GwaiBot. Khi máy báo không xác minh được, đóng thông báo.
3. Vào **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**, kéo xuống và bấm **Vẫn mở**.

**Linux**
```sh
chmod +x GwaiBot-Linux.AppImage
./GwaiBot-Linux.AppImage
```

## Cập nhật

Từ bản 0.46.2, GwaiBot tự kiểm tra bản mới:

- **Windows và Linux**: ứng dụng tự tải bản mới. Bấm **Khởi động lại để cập nhật** khi được hỏi.
- **Mac**: ứng dụng báo **Có bản cập nhật**. Bấm **Tải xuống**, thoát GwaiBot, rồi kéo bản mới vào Applications để thay bản cũ.

Đang dùng bản 0.46.1 trở về trước thì tải bản mới ở trang này và cài đè một lần. Dữ liệu của bạn vẫn giữ nguyên.

## Kiểm tra file

Mã SHA-256 của từng file nằm trong [SHA256SUMS.txt](https://github.com/vanphappi/gwaibot-download/releases/latest/download/SHA256SUMS.txt).

## Giấy phép

Xem [LICENSE](LICENSE) và [NOTICE](NOTICE).
