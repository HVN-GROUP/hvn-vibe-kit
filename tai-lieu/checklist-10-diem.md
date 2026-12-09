# Checklist 10 điểm: trước khi cho dữ liệu thật vào app

App làm trong buổi học chạy với dữ liệu giả. Thông tin khách hàng, nhân viên là dữ liệu cá nhân theo Nghị định 13/2023, nên chỉ nhập
dữ liệu thật khi đạt đủ 10 điểm dưới đây. Nên cho phòng dùng thử 1–2 tuần với dữ liệu giả trước.

Mỗi điểm có một cách tự kiểm cụ thể. Điểm nào chưa đạt thì chưa nhập dữ liệu thật.

| # | Điểm | Tự kiểm thế nào | Đạt |
|:-:|---|---|:-:|
| 1 | Mọi trang đều cần đăng nhập | Mở cửa sổ ẩn danh, dán link một trang bên trong (ví dụ `/khach-hang`): phải về trang đăng nhập | ☐ |
| 2 | Không ai xem hay sửa được dữ liệu không thuộc phạm vi của mình | Đăng nhập nhân viên A, đổi số trên đường link sang khách của nhân viên B, thử cả trang xem lẫn trang sửa: phải bị chặn. Thử cả các trang chỉ dành cho trưởng phòng | ☐ |
| 3 | Mỗi người một tài khoản riêng, mật khẩu mạnh | Đã bỏ tài khoản mẫu (`@crm-mini.test`) và biến `SEED_PASSWORD`; mỗi người dùng thật có tài khoản riêng; người nghỉ việc thì khoá tài khoản ngay. CRM Mini trong buổi học chưa có màn tạo và khoá tài khoản: nhờ AI làm thêm màn này cho trưởng phòng trước, rồi chạy lại đánh giá bảo mật | ☐ |
| 4 | Không có mật khẩu, khoá trong mã | `security_check` không còn lỗi Nghiêm trọng, Cao; mọi giá trị bí mật nằm ở tab **Biến môi trường** và có tích **Bí mật** | ☐ |
| 5 | Đã đánh giá bảo mật cả app | Chạy câu lệnh đánh giá bảo mật cho **cả app** (không chỉ phạm vi đăng nhập), đã sửa hết lỗi mức Cao | ☐ |
| 6 | Có sao lưu và đã thử khôi phục | Tab **Sao lưu** có bản hằng đêm; đã tải một bản về máy; biết khôi phục sẽ thay dữ liệu hiện tại bằng bản đã chọn | ☐ |
| 7 | Có đường lui khi bản mới hỏng | Mọi thay đổi đã lưu mốc Git; biết bấm **Quay lại bản này** ở tab **Deploy** | ☐ |
| 8 | Có nhật ký và xoá mềm | Thêm, sửa, xoá, đổi người phụ trách đều có dòng trong nhật ký; xoá một khách thử rồi khôi phục được | ☐ |
| 9 | Chỉ lưu dữ liệu cá nhân thật sự cần | Liệt kê mọi trường dữ liệu cá nhân app lưu; bỏ trường không dùng; ghi rõ ai được xem trường nào; không ghi số điện thoại, email vào nhật ký hay log | ☐ |
| 10 | Có người chịu trách nhiệm và gói chạy lâu dài | Có tên người phụ trách app và cách báo lỗi; app chạy trên gói trả phí (gói Dùng thử dừng app sau 3 ngày); có tên miền hoặc địa chỉ cố định gửi cho đồng nghiệp | ☐ |

Đạt đủ 10 điểm: nhập dữ liệu thật từ ít đến nhiều, bắt đầu với một nhóm khách nhỏ. Sau mỗi thay đổi lớn về đăng nhập hay phân quyền,
quay lại kiểm điểm 2 và điểm 5.

---

HVN GROUP · www.hvn.vn
