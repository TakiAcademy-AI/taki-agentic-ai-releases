# TAKI Agentic AI — Cài đặt từ bản tải về

Bản này chỉ có mã nguồn. Không có cơ sở dữ liệu, `.env`, token hay đăng nhập của bất kỳ ai. Cài xong, máy của bạn có hệ thống mới tinh.

## 1. Cài công cụ nền (làm 1 lần)

| Công cụ | Bắt buộc | Tải |
|---|---|---|
| Node.js **24 trở lên** | Có | https://nodejs.org |
| Git | Có | https://git-scm.com |
| Claude Code CLI | Có | Mở Terminal/PowerShell: `npm i -g @anthropic-ai/claude-code`, rồi gõ `claude` để đăng nhập |
| PostgreSQL 17 | Chỉ khi dùng ZL-CRM (Zalo) | https://www.postgresql.org/download |
| Google Chrome, Python 3, ffmpeg | Chỉ khi dùng video Flow | |

**Mac** có thể cài nhanh bằng Homebrew:

```bash
brew install node@24 git postgresql@17 ffmpeg python && brew link --overwrite node@24
brew services start postgresql@17
npm i -g @anthropic-ai/claude-code && claude
```

**Windows 11** có thể dùng winget (PowerShell):

```powershell
winget install OpenJS.NodeJS Git.Git
npm i -g @anthropic-ai/claude-code; claude
```

## 2. Cài hệ thống

1. Giải nén file vừa tải vào thư mục **ngắn, không dấu** (Windows: `C:\TAKI`; Mac: `~/TAKI-Agentic-AI`).
2. Mở Terminal/PowerShell **trong thư mục đó** và chạy:

```bash
node scripts/bootstrap.mjs
```

Lệnh này cài thư viện, tạo `.env`, chép skill, cài công cụ video và ZL-CRM, rồi tự kiểm tra. Chạy lại bao nhiêu lần cũng an toàn.

Bỏ bớt phần nặng nếu không cần:

```bash
node scripts/bootstrap.mjs --no-video-ai      # bỏ video AI (~3 GB)
node scripts/bootstrap.mjs --no-zlcrm          # bỏ ZL-CRM (Zalo), không cần PostgreSQL
```

**Windows:** thêm vào `.env` đường dẫn thẳng tới Claude CLI:
`CLAUDE_CLI_PATH=C:/Users/<tên>/AppData/Roaming/npm/node_modules/@anthropic-ai/claude-code/bin/claude.exe`

## 3. Chạy

```bash
pnpm dev
```

Mở http://localhost:5173 (ZL-CRM: http://localhost:5174). Windows có thể nhấp đúp `start-taki.cmd`.

Sau đó kết nối Facebook, TikTok, Zalo và tài khoản AI trong **Trung tâm tích hợp**.
