# Đơn nghỉ phép: hướng dẫn cho trợ lý AI

<!-- Ví dụ AGENTS.md đã điền đủ, cho một app dựng từ bản sao thư mục bo-khung. Đặt cạnh CLAUDE.md mẫu (dòng @AGENTS.md và quy tắc nền tảng Vibe Hosting). -->

## Về app này

- App: phòng hành chính ghi và duyệt đơn nghỉ phép, thay cho việc gửi đơn qua Zalo và cộng ngày phép bằng tay trong Excel.
- Người dùng: 1 trưởng phòng, 11 nhân viên. Họ là người làm nghiệp vụ, không phải lập trình viên.
- Ai được làm gì: nhân viên tạo đơn, sửa hoặc huỷ đơn của mình khi đơn còn "Chờ duyệt", xem số ngày phép còn lại của mình; trưởng phòng
  xem đơn cả phòng, duyệt hoặc từ chối kèm lý do, xuất danh sách đơn theo tháng. Nhân viên không xem được đơn của người khác.
- Dữ liệu nhạy cảm: lý do nghỉ (có thể liên quan sức khoẻ), số ngày phép còn lại. Không lưu số CCCD, không lưu giấy khám bệnh.
- Đề bài và tiêu chí đạt: `docs/de-bai.md`. Kế hoạch: `docs/ke-hoach.md`.

## Đã có sẵn, không làm lại

- Đăng nhập, hai vai trò (Trưởng phòng, Nhân viên), kiểm quyền, nhật ký thao tác, xoá mềm, giao diện tiếng Việt, cấu hình Vibe Hosting:
  lấy nguyên từ bộ khung CRM Mini. Không sửa `src/lib/auth.ts`, `src/lib/access.ts`; trong `src/lib/roles.ts` chỉ đã đổi tên hiển thị
  "Nhân viên kinh doanh" thành "Nhân viên".
- Bảng `leave_request` (đơn nghỉ) và `leave_balance` (ngày phép mỗi năm) trong `src/db/schema.ts`. Không đổi tên cột.

## Bản đồ mã (đọc đúng tệp cần, không đọc cả thư mục)

| Cần | Tệp |
|---|---|
| Bảng và cột | `src/db/schema.ts` |
| Kiểm đăng nhập, vai trò | `src/lib/access.ts`: `requireUser()`, `requireRole(ROLES.MANAGER)`; vai trò ở `src/lib/roles.ts` |
| Nhật ký thao tác | `src/lib/audit-log.ts`: `writeAuditLog(...)` |
| Xoá mềm | `src/db/soft-delete.ts`: `notDeleted(bang)`, `softDeleteById(bang, id)` |
| Trang mẫu có kiểm quyền | `src/app/(app)/nhan-vien/page.tsx` |
| Menu | `NAV_ITEMS` trong `src/components/app-header.tsx` |
| Thành phần giao diện | `src/components/ui/` |
| Biểu mẫu giữ chữ đã nhập khi máy chủ báo lỗi | `useSubmitKeepingValues(action)` trong `src/components/crm/form-bits.tsx` |

Trang mới đặt trong `src/app/(app)/<ten-trang>/page.tsx`, đường link tiếng Việt không dấu có gạch nối: `/don-nghi-phep`,
`/don-nghi-phep/[id]`, `/duyet-don`.

## Lệnh

`npm run dev` (chạy thử, cổng 3000) · `npm run typecheck` (kiểm nhanh) · `npm run check` (kiểm đầy đủ trước khi đưa lên) ·
`npm run db:generate` (sau khi sửa `src/db/schema.ts`, rồi khởi động lại app).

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
8. Giao diện tiếng Việt, người mới nhìn là biết làm gì; nút ghi rõ việc sẽ xảy ra ("Gửi đơn nghỉ", không ghi "Submit").
9. Sửa lỗi thì làm lại đúng các bước người dùng gặp lỗi, sửa xong chạy lại đúng các bước đó.
10. Lưu phiên bản bằng Git từ dòng mã đầu tiên; mỗi lần chạy ổn lưu một mốc có ghi chú rõ. Mỗi lần mắc lỗi, ghi một dòng vào
    `docs/so-tay-bai-hoc.md` để không mắc lại.

## Quy tắc riêng của app

- Ngày theo giờ Việt Nam, hiện dạng 11/12/2026; nửa ngày ghi "Sáng" hoặc "Chiều".
- Không tính Thứ Bảy, Chủ Nhật vào số ngày nghỉ.
- Đơn đã duyệt không sửa được; muốn đổi thì huỷ và tạo đơn mới, nhật ký ghi rõ ai huỷ.

## Tiết kiệm hạn mức

- Đọc đúng tệp cần theo bản đồ mã, không đọc cả thư mục. Không đọc `node_modules/`, `.next/`, tệp khoá thư viện.
- Chạy kiểm nhanh khi xong một bước; chỉ kiểm đầy đủ một lần trước khi đưa lên.
- Không in cả log dài; chỉ xem vài dòng cuối hoặc dòng có lỗi.
