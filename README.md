# HVN Vibe Kit

8 skill tiếng Việt giúp người không viết code làm app nội bộ bằng AI theo vòng 8 bước: tìm hiểu, xin ý kiến, lên kế hoạch, làm,
kiểm thử, soát lỗi, đánh giá bảo mật, đưa lên. Dùng cho **Claude** (Claude Desktop chế độ Code, Claude Code) và **ChatGPT**
(Codex). Quà của HVN GROUP từ workshop "Vibe Coding: biến ý tưởng thành sản phẩm".

## Cài đặt: dán link này cho AI

Mở Claude Desktop (chế độ Code) hoặc ChatGPT (Codex), dán câu dưới rồi gửi:

```text
Cài bộ skill ở https://github.com/HVN-GROUP/hvn-vibe-kit cho tôi, làm theo mục "Hướng dẫn cài cho AI" trong README.
```

AI tự tải và cài. Máy hỏi xin phép tải tệp hay ghi tệp thì bấm **Cho phép**. Xong thì **thoát hẳn** công cụ AI rồi mở lại; gõ `/`
(Claude) hoặc `$` (Codex) thấy `tim-hieu` trong danh sách gợi ý là đạt.

Cập nhật bản mới: dán lại đúng câu trên.

## Khởi tạo bối cảnh cho app mới (AGENTS.md, CLAUDE.md)

Mỗi app nên có tệp `AGENTS.md` (Codex đọc) và `CLAUDE.md` (Claude đọc; mở đầu bằng `@AGENTS.md`, kèm quy tắc nền tảng triển khai là Vibe Hosting) ở thư mục gốc. Tệp này cho AI
biết app là gì, ai dùng, ai được làm gì, tệp nào làm việc gì và cách làm việc với bạn; AI đọc lại ở đầu mỗi phiên. Gọi
`/tim-hieu <ý tưởng>` (Codex: `$tim-hieu`) trong thư mục chưa có tệp này thì AI tự tạo cùng đề bài. Muốn tạo riêng, dán:

```text
Khởi tạo bối cảnh dự án cho thư mục này theo mẫu https://raw.githubusercontent.com/HVN-GROUP/hvn-vibe-kit/main/tai-lieu/mau-AGENTS.md:
hỏi tôi từng câu, tối đa 4 câu, để điền mục "Về app này"; thư mục đã có mã thì đọc package.json và cây thư mục để điền "Đã có sẵn",
"Bản đồ mã", "Lệnh". Ghi AGENTS.md (dưới khoảng 100 dòng, xoá dòng chú thích) và CLAUDE.md theo mẫu tai-lieu/mau-CLAUDE.md của repo; tệp đã có
thì không ghi đè. Đọc lại mục "Về app này" cho tôi duyệt. Chưa viết mã.
```

Mẫu: [`tai-lieu/mau-AGENTS.md`](tai-lieu/mau-AGENTS.md), [`tai-lieu/mau-CLAUDE.md`](tai-lieu/mau-CLAUDE.md). Ví dụ đã điền đủ cho
một app đơn nghỉ phép: [`tai-lieu/vi-du-AGENTS.md`](tai-lieu/vi-du-AGENTS.md).

## Tám skill

| Bước | Skill | Gọi trong Claude | Gọi trong Codex | Kết quả |
|---|---|---|---|---|
| 1. Tìm hiểu | `tim-hieu` | `/tim-hieu <ý tưởng>` | `$tim-hieu <ý tưởng>` | `docs/de-bai.md` |
| 2. Xin ý kiến | `xin-y-kien` | `/xin-y-kien` | `$xin-y-kien` | Mục "Ý kiến" trong `docs/de-bai.md` |
| 3. Lên kế hoạch | `len-ke-hoach` | `/len-ke-hoach` | `$len-ke-hoach` | `docs/ke-hoach.md`, chờ bạn duyệt |
| 4. Làm | `lam` | `/lam bước 1` | `$lam bước 1` | App chạy trên máy, một bước mỗi lần |
| 5. Kiểm thử | `kiem-thu` | `/kiem-thu` | `$kiem-thu` | `docs/kiem-thu.md` để bạn điền Đạt/Chưa đạt |
| 6. Soát lỗi | `soat-loi` | `/soat-loi` | `$soat-loi` | `docs/soat-loi.md` |
| 7. Đánh giá bảo mật | `danh-gia-bao-mat` | `/danh-gia-bao-mat` | `$danh-gia-bao-mat` | `docs/danh-gia-bao-mat.md`, chờ bạn chọn lỗi cần sửa |
| 8. Đưa lên | `dua-len` | `/dua-len` | `$dua-len` | Đường link app trên Vibe Hosting, `docs/dua-len.md` |

Skill chỉ chạy khi bạn gọi tên. Mỗi bước nên mở một phiên trò chuyện mới; kết quả các bước nằm trong thư mục `docs/` của app nên
phiên mới vẫn biết bước trước đã làm gì. Muốn sửa skill cho hợp phòng mình: mở `SKILL.md` của skill đó và sửa bằng lời thường, giữ
nguyên hai dòng `name` và `description` ở đầu tệp.

Đưa app lên mạng: bộ skill dùng [Vibe Hosting của HVN GROUP](https://hvn.vn/vibe-hosting) (dùng thử miễn phí 3 ngày). Hướng dẫn
nối công cụ AI với Vibe Hosting: [`tai-lieu/4-huong-dan-deploy.md`](tai-lieu/4-huong-dan-deploy.md). Trước khi cho dữ liệu khách
thật vào app: [`tai-lieu/checklist-10-diem.md`](tai-lieu/checklist-10-diem.md).

## Hướng dẫn cài cho AI

Phần này viết cho trợ lý AI đang cài bộ skill giúp người dùng. Người dùng không viết code: trước mỗi việc nói một câu tiếng Việt
ngắn là sắp làm gì; không bắt người dùng gõ lệnh.

1. **Xác định công cụ.** Bạn là Claude (Claude Desktop chế độ Code, Claude Code) thì dùng thư mục `claude/` của repo và cài vào
   `~/.claude/skills` (Windows: `%USERPROFILE%\.claude\skills`). Bạn là Codex (ChatGPT, Codex CLI) thì dùng thư mục `codex/` và cài
   vào `~/.agents/skills` (Windows: `%USERPROFILE%\.agents\skills`). Không rõ mình là công cụ nào thì hỏi người dùng.
2. **Tải repo** vào một thư mục tạm của hệ điều hành: có Git thì
   `git clone --depth 1 https://github.com/HVN-GROUP/hvn-vibe-kit.git`; không có Git thì tải
   `https://github.com/HVN-GROUP/hvn-vibe-kit/archive/refs/heads/main.zip` rồi giải nén (Windows dùng `Expand-Archive` của
   PowerShell, macOS dùng `unzip`). Không tải vào thư mục dự án người dùng đang mở.
3. **Kiểm** thư mục đã chọn ở bước 1 có đủ 8 thư mục con: `tim-hieu`, `xin-y-kien`, `len-ke-hoach`, `lam`, `kiem-thu`, `soat-loi`,
   `danh-gia-bao-mat`, `dua-len`, mỗi thư mục có `SKILL.md`. Thiếu thì dừng và báo người dùng.
4. **Chép** từng thư mục con đó vào thư mục skills ở bước 1 (tạo thư mục nếu chưa có), giữ nguyên mọi tệp bên trong. Skill cùng tên
   đã có: nếu tệp `SKILL.md` cũ có chữ "HVN Vibe Kit" thì đó là bản cũ của bộ này, ghi đè được; nếu không có thì hỏi người dùng
   trước khi ghi đè. Không xoá skill nào khác trong thư mục đó.
5. **Dọn** thư mục tạm ở bước 2.
6. **Báo** bằng một bảng ngắn: 8 skill, đường dẫn đã cài, Đạt hoặc Chưa đạt. Rồi nhắc người dùng thoát hẳn công cụ AI và mở lại,
   gõ `/` (Claude) hoặc `$` (Codex) để thấy `tim-hieu`; muốn bắt đầu thì mở thư mục app và gọi `/tim-hieu <ý tưởng>`.

Không cài thêm phần mềm nào khác, không đổi cài đặt khác của máy, không đọc hay gửi tệp nào ngoài repo này.

---

HVN GROUP · [hvn.vn](https://hvn.vn) · [Vibe Hosting](https://hvn.vn/vibe-hosting) · 024.9999.7777 · kinhdoanh@hvn.vn
