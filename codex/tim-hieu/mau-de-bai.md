# Đề bài: <tên app>

<!--
Mẫu đề bài cho một app nội bộ. Điền từng mục bằng lời của bạn, ngắn gọn. Có thể nhờ AI điền giúp bằng câu lệnh
"Tìm hiểu" trong 3-cau-lenh-mau.md, nhưng phải tự đọc lại và sửa cho đúng việc của phòng mình.
Mục quan trọng nhất là "Kiểm như thế nào": viết xong mục đó rồi mới bảo AI làm.
Ví dụ đầy đủ: docs/de-bai.md trong thư mục bo-khung (CRM Mini).
-->

## Vấn đề hiện nay

<Hiện đang làm việc này bằng gì (Excel, Zalo, sổ tay), vướng ở đâu. Ví dụ: khách hỏi giá qua Zalo rồi trôi, không ai nhớ đã báo giá
chưa; nhân viên nghỉ là mất danh sách khách.>

## Ai dùng

| Vai trò | Số người | Được làm gì | Không được làm gì |
|---|---|---|---|
| <Trưởng phòng> | <1> | <Xem hết, đổi người phụ trách, xuất dữ liệu> | <Xoá hẳn dữ liệu> |
| <Nhân viên> | <5> | <Xem và sửa khách mình phụ trách> | <Xem khách của người khác> |

## Ba việc chính

1. <Việc dùng nhiều nhất, ví dụ: xem danh sách khách của mình, tìm theo tên hoặc số điện thoại.>
2. <Việc thứ hai.>
3. <Việc thứ ba.>

## Dữ liệu cần lưu

Mỗi bảng giống một sheet Excel. Ghi tên trường, kiểu (chữ, số, ngày, lựa chọn) và trường nào bắt buộc.

| Bảng | Trường | Ghi chú |
|---|---|---|
| <Khách hàng> | <tên (bắt buộc), người liên hệ, điện thoại, nguồn (lựa chọn), người phụ trách> | <Mỗi khách có một người phụ trách> |
| <Cơ hội> | <tên, giá trị (số), giai đoạn (lựa chọn), ngày hẹn gọi lại> | <Một cơ hội thuộc một khách> |

Dữ liệu cá nhân nào thật sự cần? <Ví dụ: tên và số điện thoại người liên hệ. Không cần số CCCD, ngày sinh.>

## Kiểm như thế nào

Mỗi dòng là một lần thử cụ thể: đăng nhập ai, làm gì, phải thấy gì. Luôn có ít nhất một dòng thử mở dữ liệu của người khác và một
dòng thử nhập dữ liệu sai.

| Đăng nhập | Làm gì | Phải thấy |
|---|---|---|
| <nhân viên A> | <Mở danh sách khách> | <Đúng N khách của A> |
| <nhân viên A> | <Gõ thẳng đường link khách của nhân viên B> | <Trang "Không có quyền"> |
| <trưởng phòng> | <Mở danh sách khách> | <Tất cả khách> |
| <nhân viên A> | <Thêm khách với số điện thoại sai dạng> | <Câu báo rõ, chữ đã nhập vẫn còn> |

## Ngoài phạm vi lần này

<Những việc để làm sau, ví dụ: gửi email cho khách, báo giá, kéo thả thẻ, app điện thoại.>

## Ý kiến

<AI ghi ở bước "Xin ý kiến": rủi ro lớn nhất, chỗ làm đơn giản hơn được, việc nên bỏ khỏi lần làm đầu.>
