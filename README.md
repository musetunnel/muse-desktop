# Muse Desktop — Trial Edition

Ứng dụng desktop all-in-one cho Windows giúp quản lý nhiều tài khoản **Muse.ai**, trò chuyện trực tiếp, điều phối nhóm **Multi-Agent (Orchestrator)**, xem **Cloud Browser**, quản lý **Muse Files / Spaces**, **Local Skills** và **MCP**.

> **Tải về bản mới nhất:** [GitHub Releases](https://github.com/musetunnel/muse-desktop/releases)

---

## Tính năng chính trong bản Trial

- **Đa tài khoản & Proxy riêng:** Quản lý nhiều tài khoản Muse.ai song song, cấu hình HTTP/SOCKS5 proxy độc lập cho từng tài khoản và tự động làm mới cookie.
- **Chat & Multi-Agent Orchestrator:** Tạo Team (Lead + thành viên theo vai trò), giao việc song song, theo dõi tiến độ từng bước và tổng hợp kết quả.
- **Cloud Browser Live View:** Xem trực tiếp trình duyệt trên VM của Muse và tương tác khi cần.
- **Muse Files & Spaces:** Duyệt, tải lên nhiều file cùng lúc, tải xuống và xem trước không gian làm việc trên VM.
- **Local Skills & MCP:** Quản lý thư viện `SKILL.md` cục bộ (đồng bộ lên VM) và kết nối máy chủ Model Context Protocol (MCP).
- **Cập nhật tự động (Auto-Update):** Tự kiểm tra bản mới, xác thực mã **SHA-256** và cập nhật ngay trong ứng dụng.
- **Song ngữ & Giao diện:** Hỗ trợ đầy đủ Tiếng Việt / English và chế độ Sáng / Tối (Light / Dark Mode).

---

## So sánh bản Trial và bản Chính thức (Pro)

| Tính năng | Trial | Pro |
|---|:---:|:---:|
| Số tài khoản Muse tối đa | **Tối đa 5 tài khoản** | Không giới hạn |
| Chat, Multi-Agent Orchestrator & Teams | Có | Có |
| Cloud Browser, Muse Files & Spaces | Có | Có |
| Local Skills & MCP | Có | Có |
| Tự động cập nhật (Auto-Update) | Có (kênh Trial) | Có (kênh Pro) |
| Terminal (Local PowerShell & Cloud VM) | — | Có |
| Event Hooks & tự động cài Terminal Server | — | Có |
| Sao lưu & Khôi phục mã hóa (`.musebackup`) | — | Có |
| Extensions (tự tiến hóa) & Plugins | — | Có |
| Thời hạn sử dụng | Theo hạn dùng thử của bản build | Không giới hạn |

---

## Yêu cầu hệ thống

- **Hệ điều hành:** Windows 10 / Windows 11 (64-bit)
- **Runtime:** Không cần cài đặt Node.js hay .NET (đã đóng gói sẵn trong 1 file `.exe` duy nhất)
- **Microsoft Edge WebView2 Runtime:** Có sẵn trên Windows 10/11
- **Kết nối Internet:** Bắt buộc để đăng nhập Muse.ai và xác minh thời hạn dùng thử

---

## Cài đặt & Sử dụng nhanh

1. Vào trang [Releases](https://github.com/musetunnel/muse-desktop/releases) và tải file **`MuseDesktop-Trial.exe`**.
2. Đặt file ở bất kỳ thư mục nào và chạy trực tiếp (lần mở đầu mất khoảng 1–2 giây để giải nén runtime nội bộ).
3. Nếu Windows SmartScreen hiện cảnh báo ứng dụng chưa ký số, chọn **More info → Run anyway**.
4. Tại màn hình **Tài khoản & Teams**, nhấn **+ Thêm tài khoản** để đăng nhập tài khoản Muse.ai đầu tiên (có thể gắn proxy riêng nếu cần).
5. Bắt đầu chat hoặc tạo Team / Project để điều phối nhiều agent làm việc song song.

---

## Cập nhật ứng dụng

- App tự động kiểm tra bản Trial mới sau khi khởi động. Khi có bản mới, một chấm thông báo màu hồng sẽ hiện ở nút **Cài đặt (☰)** góc dưới bên trái.
- Mở **Cài đặt → Cập nhật ứng dụng** để xem phiên bản hiện tại, thời hạn dùng thử còn lại, tải bản mới và nhấn **Khởi động lại để cập nhật**.

---

## Lưu trữ dữ liệu & Quyền riêng tư

- Toàn bộ cấu hình và dữ liệu người dùng được lưu **cục bộ trên máy tính của bạn** tại:
  ```text
  %LOCALAPPDATA%\MuseDesktop\userdata\
  ```
- File log hoạt động (khi cần gửi báo lỗi):
  ```text
  %LOCALAPPDATA%\MuseDesktop\app-server.log
  ```
- Không chia sẻ thư mục `userdata\data\accounts.json` cho người khác vì file chứa cookie phiên đăng nhập và thông tin proxy của bạn.

---

## Hỗ trợ & Nâng cấp bản Pro

- Báo lỗi hoặc góp ý: tạo issue tại [GitHub Issues](https://github.com/musetunnel/muse-desktop/issues).
- Liên hệ nâng cấp bản **Pro** (mở khóa không giới hạn tài khoản, Terminal, Hooks, Backup/Restore, Extensions & Plugins): `admin@musetunnel.site`.
