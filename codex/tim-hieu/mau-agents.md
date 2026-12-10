# <Tên app>: hướng dẫn cho trợ lý AI

<!--
Tệp bối cảnh dự án mẫu của HVN GROUP. AI đọc tệp này ở đầu mỗi phiên, nên mình không phải nhắc lại app là gì, ai dùng, làm việc
thế nào trong mỗi câu lệnh. Codex đọc AGENTS.md; Claude đọc CLAUDE.md, tệp đó mở đầu bằng dòng @AGENTS.md nên hai công cụ dùng chung,
kèm quy tắc nền tảng triển khai là Vibe Hosting.

Cách nhanh nhất: nhờ AI khởi tạo (câu lệnh "Khởi tạo bối cảnh dự án" ở mục 8 của 3-cau-lenh-mau.md, hoặc gọi skill /tim-hieu).
Tự điền tay: chép tệp này và CLAUDE.md vào thư mục gốc của app, điền các chỗ <...>. Ví dụ đã điền đủ: AGENTS-vi-du.md.
Giữ tệp ngắn, dưới khoảng 100 dòng: tệp dài thì tốn hạn mức. Mỗi lần AI làm sai một điều quan trọng, thêm một dòng vào mục
"Quy tắc riêng của app".
-->

## Về app này

- App: <làm gì, ví dụ: ghi và duyệt đơn nghỉ phép của phòng hành chính>.
- Người dùng: <vai trò và số người, ví dụ: 1 trưởng phòng, 11 nhân viên>. Họ là người làm nghiệp vụ, không phải lập trình viên.
- Ai được làm gì: <ví dụ: nhân viên tạo và xem đơn của mình; trưởng phòng xem đơn cả phòng và duyệt>.
- Dữ liệu nhạy cảm: <ví dụ: lý do nghỉ, số ngày phép còn lại; không lưu số CCCD>.
- Đề bài và tiêu chí đạt: `docs/de-bai.md`. Kế hoạch: `docs/ke-hoach.md`.

## Nền tảng triển khai: Vibe Hosting

- App chạy thật trên Vibe Hosting của HVN GROUP (https://hvn.vn/vibe-hosting), đưa lên qua kết nối `hvn-vibe-<tên dự án>` trong công
  cụ AI. Cấu hình phải chạy được trên đó ngay từ bước đầu: Node.js 24, `npm start` nghe trên `0.0.0.0`, database PostgreSQL qua biến
  `DATABASE_URL`, biến môi trường do skill `dua-len` tự đặt lần đầu (bí mật sinh ngẫu nhiên, không ghi vào mã hay Git), gói Dùng thử
  256 MB RAM.
- Không đổi sang nền tảng khác khi người dùng chưa yêu cầu.

## Đã có sẵn, không làm lại

<!-- Những phần app đã có và AI không được làm lại hay sửa khi chưa hỏi. Nếu app đã được xây, ghi những phần có sẵn ở đây; app mới từ Excel thì để trống. -->

- <ví dụ: đăng nhập, hai vai trò, kiểm quyền, nhật ký thao tác, xoá mềm, giao diện tiếng Việt, cấu hình Vibe Hosting>

## Bản đồ mã (đọc đúng tệp cần, không đọc cả thư mục)

<!-- AI điền khi khởi tạo: mỗi dòng một việc và tệp chính tương ứng. App chưa có mã thì để trống, điền sau bước làm đầu tiên. -->

| Cần | Tệp |
|---|---|
| <ví dụ: bảng và cột> | <`src/db/schema.ts`> |
| <ví dụ: kiểm đăng nhập, vai trò> | <`src/lib/access.ts`> |

## Lệnh

<chạy thử: `npm run dev`> · <kiểm nhanh: `npm run typecheck`> · <kiểm đầy đủ trước khi đưa lên: `npm run check`>

## Cách làm việc với tôi

- Chưa rõ thì hỏi tôi trước khi làm. Việc mới: lên kế hoạch ngắn, chờ tôi duyệt rồi mới viết mã.
- Làm từng bước nhỏ, chạy thử sau mỗi bước.
- Không sửa phần đăng nhập và các mục ở "Đã có sẵn" khi tôi chưa đồng ý.
- Giải thích bằng tiếng Việt, ngắn, cho người không biết code.
- Xong mỗi việc thì liệt kê những gì đã đổi.
- Không tự thêm tính năng ngoài đề bài. Không cài thư viện mới khi thứ có sẵn làm được.

## Mười quy tắc bắt buộc

1. Hỏi lại cho rõ trước khi làm; chưa rõ "thế nào là xong" thì chưa viết mã.
2. Mọi trang đều cần đăng nhập; quyền kiểm ở máy chủ, không chỉ ẩn nút.
3. Không viết mật khẩu, khoá vào mã; dùng biến môi trường. Không xin tôi dán khoá vào chat, không in giá trị trong `.env`.
4. Chạy soát lỗi và `security_check` của Vibe Hosting trước mỗi lần đưa lên; chạy đánh giá bảo mật trước khi cho người khác dùng.
   Lỗi Nghiêm trọng, Cao phải sửa trước.
5. Không xoá dữ liệu thật; thao tác xoá phải hỏi lại và mặc định là xoá mềm (khôi phục được).
6. Ghi lịch sử ai làm gì, lúc nào; dữ liệu quan trọng như lương, giá giữ lịch sử thay đổi.
7. Chỉ thu dữ liệu cá nhân thật sự cần (Nghị định 13/2023); dữ liệu thử dùng dữ liệu giả.
8. Giao diện tiếng Việt, người mới nhìn là biết làm gì; nút ghi rõ việc sẽ xảy ra ("Lưu khách hàng", không ghi "Submit").
9. Sửa lỗi thì làm lại đúng các bước người dùng gặp lỗi, sửa xong chạy lại đúng các bước đó.
10. Lưu phiên bản bằng Git từ dòng mã đầu tiên; mỗi lần chạy ổn lưu một mốc có ghi chú rõ. Mỗi lần mắc lỗi, ghi một dòng vào
    `docs/so-tay-bai-hoc.md` để không mắc lại.

## Quy tắc riêng của app

<!-- Ví dụ: "Tiền hiện dạng 45 triệu." · "Ngày theo giờ Việt Nam, dạng 11/12/2026." · "Số điện thoại hiện dạng 0912 345 678." -->

- <quy tắc 1>
- <quy tắc 2>
- <quy tắc 3>

## Tiết kiệm hạn mức

- Đọc đúng tệp cần theo bản đồ mã, không đọc cả thư mục. Không đọc `node_modules/`, `.next/`, tệp khoá thư viện.
- Chạy kiểm nhanh khi xong một bước; chỉ kiểm đầy đủ một lần trước khi đưa lên.
- Không in cả log dài; chỉ xem vài dòng cuối hoặc dòng có lỗi.
