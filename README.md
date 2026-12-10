# Muse Desktop

Ứng dụng desktop all-in-one cho Windows giúp quản lý nhiều tài khoản **Muse.ai**, trò chuyện trực tiếp, điều phối nhóm **Multi-Agent (Orchestrator)**, xem **Cloud Browser**, quản lý **Muse Files / Spaces**, **Terminal**, **Event Hooks**, **Sao lưu & Khôi phục mã hóa**, **Local Skills**, **MCP**, **Extensions** và **Plugins**.

> **Tải về bản mới nhất:** [GitHub Releases](https://github.com/musetunnel/muse-desktop/releases)

---

## Video Demo

<video src="./muse-desktop-demo.mp4" controls width="100%" poster="./demo-preview.png"></video>

[![Xem video demo Muse Desktop (1080p · 1:50)](./demo-preview.png)](./muse-desktop-demo.mp4)

> [▶ Xem / Tải video demo đầy đủ (Full HD 1080p · 1:50 · Có thuyết minh tiếng Việt)](./muse-desktop-demo.mp4)

---

## Tính năng nổi bật

- **Đa tài khoản & Proxy độc lập:** Quản lý song song nhiều tài khoản Muse.ai, gắn HTTP/SOCKS5 proxy riêng từng tài khoản, tự động làm mới cookie, theo dõi Quota & Giới hạn trực tiếp từ Muse.
- **Multi-Agent Orchestrator & Teams:** Tạo Team (Lead + thành viên theo vai trò), giao việc song song, tự nối lại tiến trình sau khi khởi động lại, chia sẻ ảnh chụp màn hình / artifact giữa các agent và xem log lệnh chạy trực tiếp (có nút dừng ngay).
- **Cloud Browser Live View:** Xem trực tiếp trình duyệt Chromium trên VM qua noVNC ngay trong side panel khi agent thao tác và tiếp quản điều khiển khi cần.
- **Muse Files & Spaces:** Duyệt thư mục VM, tải lên nhiều file cùng lúc, tải xuống và xem trước Spaces trực tiếp trong app.
- **Terminal & Event Hooks:** Terminal Local PowerShell + Cloud VM, quản lý Event Hooks 24/7 và cài nhanh Terminal Server + Media API lên VM tự động theo UID riêng của từng tài khoản (`term-<id>`, `media-<id>`).
- **Sao lưu & Khôi phục mã hóa:** Xuất/nhập toàn bộ tài khoản, hội thoại, task, team thành 1 file `.musebackup` mã hóa bằng mật khẩu (có safety backup trước khi khôi phục và nhắc sao lưu định kỳ).
- **Extensions, Plugins, Local Skills & MCP:** Quản lý bộ công cụ tự tiến hóa của Lead, hệ thống plugin mở rộng `@`/`/` mentions, thư viện `SKILL.md` đồng bộ PC ↔ VM và kết nối MCP server cục bộ.
- **Windows Desktop Automation:** Hỗ trợ agent tương tác cửa sổ Windows kể cả ở chế độ nền theo handle mà không chiếm chuột/phím của người dùng.
- **Cập nhật tự động (Auto-Update):** Tự kiểm tra bản mới từ GitHub Releases, xác thực mã **SHA-256**, tự thay thế `.exe` an toàn và khởi động lại ngay trong ứng dụng.
- **Song ngữ & Giao diện:** Hỗ trợ đầy đủ Tiếng Việt / English, chế độ Sáng / Tối (Light / Dark Mode), thanh kéo đổi kích thước panel linh hoạt và cửa sổ xem trước ảnh nội bộ.

---

## Lịch sử phiên bản (Changelog)

### `v1.0.0` (2026-12-10)
- **Đóng gói All-in-One Single-File `.exe`:** Nhúng sẵn Node.js runtime + backend biên dịch V8 bytecode + Web UI trong 1 file duy nhất (`MuseDesktop.exe`, ~109 MB), không cần cài Node.js hay .NET.
- **Auto-Update tích hợp:** Tự kiểm tra bản mới qua `latest.json` trên GitHub Releases, xác thực SHA-256 và tự cập nhật tại chỗ.
- **Hệ sinh thái đầy đủ:** Multi-Agent Orchestrator, Live Agent Commands Drawer, Cloud Browser noVNC, Muse Files (multi-upload), Spaces, Backup & Restore mã hóa, Local Skills, MCP, Extensions, Plugins, Terminal Server & Event Hooks, Windows Automation nền theo handle.
- **Chuẩn hóa i18n (Tiếng Việt / English)** và đồng bộ giao diện Light / Dark Mode trên toàn bộ ứng dụng.

---

## Yêu cầu hệ thống

- **Hệ điều hành:** Windows 10 / Windows 11 (64-bit)
- **Runtime:** Không cần cài đặt Node.js hay .NET (đã đóng gói sẵn trong `MuseDesktop.exe`)
- **Microsoft Edge WebView2 Runtime:** Có sẵn trên Windows 10/11
- **Kết nối Internet:** Cần thiết để đăng nhập và làm việc với Muse.ai

---

## Cài đặt & Sử dụng nhanh

1. Vào trang [GitHub Releases](https://github.com/musetunnel/muse-desktop/releases) và tải file **`MuseDesktop.exe`**.
2. Đặt file ở bất kỳ thư mục nào và chạy trực tiếp (lần mở đầu mất khoảng 1–2 giây để giải nén runtime nội bộ).
3. Nếu Windows SmartScreen hiện cảnh báo ứng dụng chưa ký số, chọn **More info → Run anyway**.
4. Tại màn hình **Tài khoản & Teams**, nhấn **+ Thêm tài khoản** để đăng nhập tài khoản Muse.ai đầu tiên (có thể gắn proxy riêng nếu cần).

---

## Cập nhật ứng dụng

- App tự động kiểm tra bản mới sau khi khởi động. Khi có bản cập nhật, một chấm thông báo màu hồng sẽ hiện trên nút **Cài đặt (☰)** góc dưới bên trái.
- Mở **Cài đặt → Cập nhật ứng dụng** để xem phiên bản hiện tại, tải bản mới (xác thực SHA-256) và nhấn **Khởi động lại để cập nhật**.

---

## Hỗ trợ & Liên hệ

- Báo lỗi hoặc góp ý: [GitHub Issues](https://github.com/musetunnel/muse-desktop/issues)
