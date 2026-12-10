# Đưa CRM Mini lên Vibe Hosting

Sau bài này, app của bạn chạy trên một đường link HTTPS thật, đồng nghiệp mở bằng điện thoại hay laptop đều được, và bạn biết cách
cập nhật, quay lại bản cũ khi bản mới có vấn đề.

Link `localhost:3000` chỉ mở được trên chính máy bạn. Muốn người khác dùng thì phải đưa app lên một nơi chạy (hosting). Trong buổi
học, nơi đó là Vibe Hosting của HVN GROUP.

## Cần có trước

- App đã chạy ổn trên máy và đã kiểm đạt các bước 1–4 trong `2-so-tay-thuc-hanh.md`.
- Tài khoản Vibe Hosting do bạn tự đăng ký ở https://hvn.vn/vibe-hosting bằng nút **Dùng thử miễn phí 3 ngày** (mỗi người một lần dùng thử).
- Đã kết nối Vibe Hosting ở phần chuẩn bị thực hành, trước khi xây app. Trước khi đưa lên, chạy skill `/soat-loi` (Codex: `$soat-loi`).

## Tổng quan 6 bước

Bước 1 thực hiện ở phút 30–42, trước khi xây app. Bước 2–6 thực hiện sau câu lệnh 4.

| Bước | Việc | Ai làm |
|---|---|---|
| 1 | Nối công cụ AI với dự án Vibe Hosting (một lần cho mỗi máy) | Bạn, trên trang Vibe Hosting và trong công cụ AI |
| 2 | Tải mã lên, tạo app | AI, hoặc bạn tải thư mục lên trang web |
| 3 | Tạo database PostgreSQL và nối vào app | AI, khi token có quyền **Tạo database**; không thì bạn bấm hai nút |
| 4 | Đặt 3 biến môi trường | AI tự đặt và báo bạn mật khẩu tài khoản mẫu; token thiếu quyền thì bạn đặt trên trang |
| 5 | Khởi động lại app, xem log | AI |
| 6 | Mở link, đăng nhập, kiểm lại | Bạn |

Lần đầu mất khoảng 10 phút. Các lần sau chỉ cần bước 2 và bước 6.

## Bước 1. Nối công cụ AI với dự án

Kết nối này cho AI quyền deploy vào đúng dự án của bạn và chạy lệnh kiểm bảo mật `security_check`. Cài một lần là dùng được ở mọi
thư mục trên máy đó.

### 1.1 Tạo token trên trang Vibe Hosting

1. Mở https://hvn.vn/vibe-hosting, bấm **Dùng thử miễn phí 3 ngày**, tự đăng ký tài khoản, tạo dự án, rồi mở tab **AI agent**.
2. Ở khung **Để AI deploy giúp bạn**, gõ **Tên gợi nhớ**, ví dụ "Laptop workshop".
3. Mở **Cho AI làm thêm (không bắt buộc)**, tích **Tạo database**.
4. Bấm **Tạo lệnh cài cho AI**. Ở ô **Công cụ AI bạn dùng**, chọn đúng công cụ; ở ô **Máy tính của bạn**, chọn hệ điều hành.

Các lệnh và giá trị chỉ hiện **một lần**. Lệnh chứa token, tức chìa khoá vào dự án của bạn: **không dán vào khung chat của AI**.
Lỡ đóng trang trước khi chép thì bấm **Tạo lại token** ở danh sách bên dưới.

Tên kết nối có dạng `hvn-vibe-<tên dự án>`, ví dụ `hvn-vibe-crm-lan`. Ghi lại tên này, các câu lệnh sau sẽ dùng.

### 1.2 Thêm kết nối vào công cụ AI

**ChatGPT Desktop (Codex)**

1. Chạy lệnh cài trong Terminal mà trang Vibe Hosting đưa ra, hoặc mở tệp `~/.codex/config.toml` bằng trình soạn thảo. Trên Windows là `%USERPROFILE%\.codex\config.toml`. Chưa có tệp thì tạo
   mới.
   - macOS: trong Finder bấm ⌘ Shift G rồi dán đường dẫn.
   - Windows: dán đường dẫn vào thanh địa chỉ của File Explorer.
2. Bấm **Sao chép** ở khối cấu hình trên trang, dán vào **cuối** tệp rồi lưu.
3. Trong ChatGPT, mở **Settings › MCP servers** và bấm **Restart**. Thấy `hvn-vibe-...` trong danh sách là xong.

**Claude Desktop (chế độ Code)**

1. Trong Claude Desktop, mở **Customize › Connectors**, bấm **+ Add › Add custom connector**.
2. Dán lần lượt ba giá trị trên trang: **Name**, **Remote MCP server URL**, và ở **Request headers** chọn `authorization` rồi dán
   giá trị bắt đầu bằng `Bearer`. Ở **Authentication** chọn **No sign in**.
3. Bấm **Add**, rồi bấm **Connect** nếu có nút đó.
4. Tự kiểm: mở chế độ Code ở thư mục app, gõ "Liệt kê các công cụ của hvn-vibe". Claude kể ra được các lệnh như deploy,
   `security_check` là đạt.

Gói Team mà bạn không phải chủ tổ chức thì có thể không thấy **Add custom connector**. Khi đó dùng cách B hoặc C ở bước 2, không cần
kết nối.

Quay lại trang Vibe Hosting và bấm **Xong, ẩn lệnh**.

## Bước 2. Tải mã lên

Chọn một trong ba cách. Trước khi tải mã, kiểm tệp `.env`, `node_modules`, `.git` và `.data/` không nằm trong gói tải lên; không đưa mật khẩu và dữ liệu thử trên máy lên mạng.

**Cách A. Dùng skill (khuyên dùng).** Mở công cụ AI ở `crm-mini`, gõ `/soat-loi` rồi `/dua-len crm-<tên bạn>` (Codex: `$soat-loi`, `$dua-len crm-<tên bạn>`). Đọc kết quả soát lỗi, sửa lỗi Nghiêm trọng và Cao, rồi để skill đưa app lên và trả link. Không đọc hoặc in giá trị `.env`. Lần build đầu mất vài phút.

**Cách B. Tải thư mục trên trang web.** Ở trang dự án, tab **Ứng dụng**, bấm **Thêm ứng dụng**, giữ **Tải mã nguồn lên**, bấm
**Chọn thư mục** và chọn thư mục app. Gõ **Tên ứng dụng**, thấy **Tên dùng được** thì bấm **Tạo và deploy**.

**Cách C. Dòng lệnh** (cần token ở biến môi trường, đã đặt ở lệnh 1 của bước 1.1):

```bash
npx @hvngroup/vibe-hosting deploy --app crm-<tên bạn> --yes --project <tên dự án>
```

Tên app cũng là địa chỉ: app `crm-lan-hvn` có link `https://crm-lan-hvn.hvn.cx`. Tên chỉ gồm chữ thường, số và dấu gạch ngang. Báo
tên đã có người dùng thì thêm hai số cuối điện thoại của bạn.

Lần deploy đầu, trang đăng nhập của app báo **"App chưa cài đặt xong"**. Đó là bình thường: app chưa có database và biến môi trường.
Làm tiếp bước 3 và 4.

## Bước 3. Tạo database và nối vào app

Nếu ở bước 1.1 bạn đã tích **Tạo database**, AI thường tự làm bước này khi deploy và báo lại. Kiểm ở tab **Biến môi trường** của app:
có dòng `DATABASE_URL` ghi "Tự điền từ database" là xong.

Tự làm thì:

1. Mở trang app. Nếu app chưa có database, bấm **Tạo database PostgreSQL**, đặt tên
   `crm_mini`, bấm **Tạo database**. Khoảng 15 giây sau, database báo **ĐANG CHẠY**.
2. Bấm **Dùng cho ứng dụng**, chọn **đúng app** vừa tạo, giữ tên biến `DATABASE_URL`, bấm **Lưu biến**.

Bạn không phải chép mật khẩu database. Hệ thống tự điền, và AI cũng không bao giờ thấy mật khẩu này.

## Bước 4. Đặt 3 biến môi trường

Skill `dua-len` tự làm bước này: đặt `BETTER_AUTH_URL`, sinh ngẫu nhiên `BETTER_AUTH_SECRET` và `SEED_PASSWORD`, giữ ở chế độ bí mật
(đặt xong không ai đọc lại được trên trang), rồi báo bạn mật khẩu `SEED_PASSWORD` một lần để đăng nhập. Lưu mật khẩu này vào trình
quản lý mật khẩu. Chỉ khi AI báo token thiếu quyền thì bạn tự đặt: mở tab **Biến môi trường** của app, bấm **Thêm biến môi
trường** cho từng biến, **giữ tích ô Bí mật**:

| Tên biến | Giá trị | Cách lấy |
|---|---|---|
| `BETTER_AUTH_SECRET` | Chuỗi ngẫu nhiên dài, dùng để ký "vé" đăng nhập | Mở Terminal, chạy lệnh dưới bảng, chép dòng kết quả |
| `BETTER_AUTH_URL` | Link của app, ví dụ `https://crm-lan-hvn.hvn.cx` | Chép đúng địa chỉ ở đầu trang app. Có `https://`, không có `/` ở cuối |
| `SEED_PASSWORD` | Mật khẩu chung cho 6 tài khoản mẫu, ít nhất 8 ký tự | Tự đặt. Nên khác mật khẩu bạn dùng trên máy |

Lệnh tạo chuỗi ngẫu nhiên (chạy được trên cả macOS và Windows vì máy đã có Node.js):

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

Không có Terminal thì dùng trình tạo mật khẩu của trình duyệt hoặc trình quản lý mật khẩu, độ dài từ 40 ký tự.

## Bước 5. Khởi động lại app và xem log

1. Sau khi lưu biến, dải vàng nhắc "Biến đã đổi nhưng ứng dụng chưa dùng". Bấm **Khởi động lại app** và xác nhận.
2. Khi khung tiến độ báo **Đã xong**, mở tab **Log**, chọn **Log chạy**. App đúng thì có các dòng bắt đầu bằng `[khoi-dong]`, ví
   dụ "Đã nhập từ Excel: 6 nhân viên, 15 lead, 30 khách hàng, 20 cơ hội, 24 ghi chú".

Khi khởi động lần đầu, app tự tạo bảng trong database, tạo 6 tài khoản mẫu và nhập dữ liệu từ tệp Excel. Khởi động lại các lần sau
không nhập trùng.

Muốn AI đọc log giúp thì dán: `Dùng hvn-vibe-<tên dự án> xem log chạy của app crm-<tên bạn>, chỉ báo các dòng [khoi-dong] và dòng lỗi.`

## Bước 6. Mở link và kiểm lại

Bấm **Mở ứng dụng**. Kiểm lại đúng như trên máy:

| Đăng nhập | Phải thấy |
|---|---|
| `lan@crm-mini.test` | 6 khách; gõ thêm `/khach-hang/1` vào cuối link thì bị chặn |
| `an@crm-mini.test` | 30 khách, 20 thẻ cơ hội |

Mở thêm trên điện thoại (quét QR link hoặc gõ link) để thấy app đã lên mạng thật.

## Các lần sau: cập nhật app

1. Sửa và kiểm đạt trên máy.
2. Lưu một mốc Git (câu lệnh mẫu mục 3 của `3-cau-lenh-mau.md`).
3. Chạy `/soat-loi` rồi `/dua-len` (Codex: `$soat-loi`, `$dua-len`) để đưa bản mới lên. Database và biến môi trường giữ nguyên, không làm lại bước 3, 4.

Nếu bạn đã thêm bảng hoặc cột (có tệp mới trong thư mục `drizzle/`), app tự cập nhật database khi khởi động. Dữ liệu cũ giữ nguyên.

## Bản mới có vấn đề: quay lại bản cũ

1. Mở trang app, tab **Deploy**. Mỗi dòng trong lịch sử ghi thời điểm, trạng thái **THÀNH CÔNG** hoặc **LỖI**.
2. Ở dòng bản đang tốt, bấm **Quay lại bản này** và xác nhận. Khoảng 30 giây sau app chạy lại bản đó, không phải build lại.

Quay lại bản cũ chỉ đổi mã đang chạy, không đổi dữ liệu trong database. Hệ thống chỉ giữ vài bản gần nhất.

## Gặp lỗi thường gặp

| Bạn thấy | Làm gì |
|---|---|
| AI nói không thấy `hvn-vibe-...` | Chưa thêm kết nối ở bước 1.2, hoặc chưa khởi động lại công cụ AI. Làm lại bước 1.2 rồi mở lại công cụ |
| AI báo lỗi 401 | Token bị thu hồi, hết hạn hoặc đã tạo lại. Ở tab **AI agent** bấm **Tạo lại token**, làm lại bước 1.2 |
| Trang đăng nhập báo "App chưa cài đặt xong" | Trang ghi tên biến còn thiếu. Đặt biến đó ở bước 4 rồi khởi động lại app |
| Trang đăng nhập báo "Chưa có tài khoản nào" | Chưa đặt `SEED_PASSWORD`, hoặc ngắn hơn 8 ký tự. Đặt lại rồi khởi động lại app |
| Đăng nhập báo "Địa chỉ đang mở chưa khớp biến BETTER_AUTH_URL" | Sửa `BETTER_AUTH_URL` cho đúng link đang mở (có `https://`, không có `/` cuối), khởi động lại |
| Đăng nhập báo "Bạn đã thử quá nhiều lần" | Mỗi địa chỉ mạng được thử 10 lần mỗi phút. Chờ một phút rồi thử lại |
| Log build có dòng `You are using the default secret` | Bình thường ở lần deploy đầu khi chưa có `BETTER_AUTH_SECRET`. Build vẫn xong |
| Hộp đỏ "Mã nguồn có thông tin bí mật ở ... dòng ..." | Có mật khẩu hoặc khoá viết thẳng trong mã. Nhờ AI chuyển giá trị đó sang biến môi trường rồi deploy lại |
| Deploy báo **LỖI** | Bấm **Sao chép lỗi để gửi cho AI** trong khung lỗi, dán cho AI và nói "Sửa lỗi này rồi deploy lại" |
| "Mỗi ngày deploy được tối đa ... lần" | Đã hết lượt deploy hôm nay của gói. Báo trợ giảng |
| Gói dùng thử báo hết hạn, app dừng | Gói Dùng thử chạy 3 ngày. Bấm **Nâng cấp**: app, dữ liệu và địa chỉ giữ nguyên |

## Không kịp làm xong app

Nhờ trợ giảng chép thư mục `ban-hoan-chinh` (app đã làm xong đủ tính năng) vào máy, rồi deploy từ bước 2 như trên. Bạn vẫn có đường link và vẫn thực hành đủ
các bước đưa lên.

---

HVN GROUP · www.hvn.vn
