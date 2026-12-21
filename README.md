# TAKI Agentic AI — bản cài đặt

Hệ thống AI Agent vận hành Marketing & Bán hàng cho TAKI: Claude CLI + Jev, AI Agent Ads, Follow-up Zalo/ZL-CRM, Bản đồ điều phối.

Repo này chỉ chứa **bản tải về để cài đặt**. Mã nguồn phát triển nằm ở repo riêng (private). Không cần tài khoản GitHub hay quyền truy cập để tải.

## ⬇️ Tải về

**[Tải bản mới nhất](https://github.com/TakiAcademy-AI/taki-agentic-ai-releases/releases/latest)**, rồi chọn tệp ở mục **Assets**:

| Máy | Tệp |
|---|---|
| Windows 10/11 | `TAKI-Agentic-AI-<phiên bản>.zip` |
| macOS, Linux | `TAKI-Agentic-AI-<phiên bản>.tar.gz` (hoặc bản `.zip`) |

`SHA256SUMS.txt` để kiểm tra tệp tải về không bị hỏng.

## Cài đặt nhanh

Cần: **Node.js 24+**, **Git**, **Claude Code CLI** đã đăng nhập.

```bash
# giải nén, mở Terminal trong thư mục TAKI-Agentic-AI, rồi:
node scripts/bootstrap.mjs
pnpm dev        # mở http://localhost:5173
```

Hướng dẫn đầy đủ (Windows, Mac, tuỳ chọn bỏ video AI / ZL-CRM): `HUONG-DAN-CAI-DAT.md` trong file tải về.

Bản tải về **không** chứa cơ sở dữ liệu, `.env`, token hay đăng nhập của ai. Sau khi cài, kết nối Facebook, TikTok, Zalo và tài khoản AI trong **Trung tâm tích hợp**.
