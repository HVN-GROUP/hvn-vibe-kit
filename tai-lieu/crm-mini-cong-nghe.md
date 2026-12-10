# CRM Mini: công nghệ, nền tảng triển khai và bẫy đã biết

Tệp này dùng cho câu lệnh "Khởi tạo bối cảnh dự án" của workshop Vibe Coding (HVN GROUP): AI chép ba mục dưới vào `AGENTS.md`
của app CRM Mini, để mọi học viên dựng app trên cùng một nền công nghệ đã chạy thử và tránh các lỗi đã gặp. Đã chạy thử từ thư mục
chỉ có tệp Excel ngày 10/12/2026: dựng app, đăng nhập, khách hàng có phân quyền, bảng cơ hội đều đạt, build sạch.

## Nền tảng triển khai: Vibe Hosting

App chạy thật trên Vibe Hosting của HVN GROUP (https://hvn.vn/vibe-hosting), đưa lên qua kết nối `hvn-vibe-<tên dự án>` trong công cụ
AI (deploy, `security_check`, tạo database, đọc log). Mọi cấu hình phải chạy được trên Vibe Hosting ngay từ bước đầu, không để tới lúc
đưa lên mới sửa:

- Node.js 24. Vibe Hosting chạy `npm run build` rồi `npm start`; `npm start` là `next start -H 0.0.0.0`.
- Database: PostgreSQL của Vibe Hosting qua biến `DATABASE_URL` (hệ thống tự điền khi gắn database vào app). Trên máy, chưa có
  `DATABASE_URL` thì dùng PGlite lưu ở thư mục `.data/`. Cùng một mã chạy được cả hai.
- Biến môi trường (`DATABASE_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `SEED_PASSWORD`): lần đầu đưa lên, skill `dua-len` tự tạo
  database và đặt các biến trên Vibe Hosting (giá trị bí mật sinh ngẫu nhiên, để ở chế độ bí mật). Trên máy dùng tệp `.env`. Viết
  `.env.example` liệt kê tên biến kèm giải thích, không có giá trị thật. Không ghi giá trị bí mật vào mã, Git hay câu trả lời.
- Tên app chỉ gồm chữ thường, số, dấu gạch ngang và **không được chứa chữ `hvn`** (Vibe Hosting chặn để tránh nhầm với trang
  của HVN GROUP); ví dụ `crm-lan`.
- Gói Dùng thử: mỗi app 256 MB RAM. Không thêm dịch vụ chạy nền, không thư viện nặng.
- Không đổi sang nền tảng khác (Vercel, Netlify, Docker, máy chủ riêng) khi người dùng chưa yêu cầu.

## Công nghệ (đã chọn, không đổi)

Cài đúng các bản dưới (ghi chính xác số bản trong `package.json`, không dùng `^`), đã chạy thử cùng nhau. Các thư viện chạy trong app
không có cảnh báo lỗ hổng (`npm audit`, 10/12/2026; shadcn/ui và dnd-kit chạy thử cùng Next.js 16.5 ngày 10/12, build đạt). `drizzle-kit` chỉ dùng lúc làm app, đặt ở `devDependencies`; nó kéo theo một bản
`esbuild` cũ có cảnh báo mức trung bình về máy chủ phát triển của esbuild, không chạy trong app trên Vibe Hosting, nên giữ nguyên, không
hạ `drizzle-kit` xuống bản cũ theo gợi ý của `npm audit fix --force`.

| Thư viện | Bản | Dùng cho |
|---|---|---|
| `next`, `eslint-config-next` | 16.5.0 | App Router, TypeScript, Server Actions |
| `react`, `react-dom` | 19.3.1 | Giao diện |
| `tailwindcss`, `@tailwindcss/postcss` | 4.3.3 | Kiểu dáng giao diện |
| `shadcn` | 4.24.1 | Bộ thành phần giao diện mặc định (https://ui.shadcn.com): nút, thẻ, bảng, ô nhập, menu, hộp thoại. Khởi tạo bằng `npx shadcn@4.24.1 init -d -y -b radix`, thêm thành phần bằng `npx shadcn@4.24.1 add <tên>`; mã thành phần nằm ở `components/ui/`, sửa được như mã của app |
| `radix-ui` | 1.8.4 | Nền của các thành phần shadcn (lệnh khởi tạo tự cài) |
| `@dnd-kit/core`, `@dnd-kit/utilities` | 6.3.1 / 3.2.2 | Kéo thả thẻ trên bảng cơ hội (Kanban) |
| `drizzle-orm` / `drizzle-kit` | 0.45.4 / 0.31.11 | Database; drizzle-kit (`devDependencies`) sinh migration, app tự chạy migration khi khởi động |
| `@electric-sql/pglite` | 0.6.1 | Database trên máy khi chưa có `DATABASE_URL` |
| `pg` | 8.23.1 | PostgreSQL của Vibe Hosting khi có `DATABASE_URL` |
| `better-auth` | 1.7.29 | Đăng nhập email và mật khẩu. Không dùng các bản 1.7 cũ hơn (bản 1.7.0 có lỗ hổng mức nghiêm trọng) |
| `read-excel-file` | 9.3.24 | Đọc tệp Excel. Không dùng `exceljs`, `xlsx` (kéo theo gói có lỗ hổng) |
| `typescript` | 5 | Kiểm kiểu |

- Tài khoản lấy từ sheet "Nhân viên", mật khẩu chung lấy từ biến `SEED_PASSWORD` (chỉ cho dữ liệu thử).
- Tạo dự án ngay trong thư mục này bằng cách tự viết `package.json` và các tệp cần thiết. Không chạy `create-next-app` (lệnh đó đòi thư
  mục trống và tự sinh `AGENTS.md` đè lên tệp bối cảnh). Cài đúng các bản ở bảng trên.
- Giao diện dựng bằng thành phần shadcn/ui, không tự viết lại nút, bảng, menu, hộp thoại.

## Giao diện: phong cách Linear, bảng cơ hội kiểu Pipedrive

Giao diện gọn và sáng như Linear (linear.app); bảng cơ hội giống bảng giao dịch của Pipedrive. Dựng bằng thành phần shadcn/ui, theo
đúng các quy tắc dưới, không tự chế kiểu riêng.

- **Khung trang:** thanh bên trái dùng khối `npx shadcn@4.24.1 add sidebar-07` (thu gọn thành biểu tượng, trên điện thoại thành menu):
  logo chữ "CRM Mini", các mục Tổng quan, Lead, Khách hàng, Cơ hội, Báo cáo, Thành viên (mục nào không có quyền thì ẩn), dưới cùng là
  người đang đăng nhập (avatar chữ cái đầu, tên, vai trò, nút Đăng xuất). Đầu trang: đường dẫn (breadcrumb) và nút thao tác chính ở góc
  phải. Trang đăng nhập dùng khối `login-03`.
- **Màu và chữ:** nền trang `#FAFAFA`, thẻ và bảng nền trắng, viền mảnh `#EAEAEA`, chữ chính `#1F1F1F`, chữ phụ `#6B6B6B`. Một màu
  nhấn duy nhất `#EA4445` cho nút chính, mục đang chọn, số quan trọng; không tô màu đậm cả mảng lớn. Font Inter qua `next/font`,
  số tiền và số đếm dùng `tabular-nums`. Bo góc 8 px, bóng rất nhẹ, khoảng cách rộng rãi; tiêu đề trang 24 px đậm vừa.
- **Trạng thái bằng nhãn màu nhạt** (`Badge` nền nhạt, chữ đậm cùng màu): Mới xám, Đã liên hệ hoặc Đang tư vấn xanh dương, Đã báo giá
  vàng hổ phách, Đã chốt hoặc Chuyển thành khách xanh lá, Không phù hợp hoặc Mất đỏ nhạt.
- **Bảng danh sách** (Lead, Khách hàng, Thành viên): thanh trên có ô tìm và bộ lọc bên trái, nút chính bên phải; tiêu đề cột chữ nhỏ
  xám, hàng cao khoảng 44 px, rê chuột thì hàng sáng nhẹ, thao tác từng dòng gom vào menu "⋯". Danh sách trống thì có câu giải thích
  và nút tạo mới.
- **Bảng cơ hội kiểu Pipedrive:** mỗi cột nền xám nhạt, đầu cột ghi tên giai đoạn, số thẻ và tổng giá trị (ví dụ "Đã báo giá · 4 ·
  180 triệu"). Thẻ nền trắng: tên khách đậm, giá trị cơ hội, avatar chữ cái người phụ trách, ngày hẹn gọi lại (quá hẹn thì chữ đỏ),
  menu **Chuyển sang** ở góc. Lúc kéo, thẻ nghiêng nhẹ và nổi bóng (`DragOverlay`); cột đang được thả vào thì viền màu nhấn.
- **Tổng quan và Báo cáo:** hàng thẻ chỉ số (số lớn, nhãn nhỏ, ô biểu tượng nền nhạt), dưới là biểu đồ thanh vẽ bằng HTML và CSS, không
  cài thư viện biểu đồ.
- **Phản hồi thao tác:** lưu xong hiện thông báo nhỏ góc màn hình (`sonner`), đang tải hiện khung xám (`Skeleton`), thao tác xoá hay
  khoá tài khoản hỏi lại bằng hộp thoại. Biểu tượng dùng `lucide-react`.
- **Chuyển động** dùng hiệu ứng có sẵn của shadcn (thư viện `tw-animate-css`, lệnh khởi tạo shadcn đã cài), không cài thư viện
  chuyển động riêng như framer-motion. Nội dung trang hiện bằng `animate-in fade-in slide-in-from-bottom-2 duration-300`; menu, hộp
  thoại, ngăn kéo, thông báo dùng hiệu ứng mở và đóng sẵn của thành phần shadcn; thẻ và hàng bảng đổi nền, bóng bằng
  `transition-colors` hoặc `transition-shadow` 150 ms khi rê chuột; thẻ Kanban đang kéo `rotate-2 scale-105 shadow-lg`, thả xong
  trượt về chỗ mới; thanh biểu đồ mọc dần bằng `transition-[height]` 500 ms; danh sách tải xong hiện lần lượt (trễ 30 ms mỗi dòng,
  tối đa 10 dòng). Mọi chuyển động ngắn (150–300 ms, biểu đồ 500 ms) và tắt khi máy bật giảm chuyển động
  (`motion-reduce:animate-none motion-reduce:transition-none`).
- **Chữ:** toàn bộ tiếng Việt, tiền ghi gọn ("45 triệu", "1,2 tỷ"), ngày `dd/mm/yyyy`. Nút ghi rõ việc sẽ làm ("Lưu khách hàng").
- Thành phần shadcn cần thêm: `sidebar`, `breadcrumb`, `card`, `table`, `badge`, `button`, `input`, `select`, `dropdown-menu`,
  `dialog`, `alert-dialog`, `sheet`, `avatar`, `skeleton`, `sonner`, `tooltip`, `separator`, `tabs`.

## Bẫy đã biết (đã gặp khi dựng thử, làm đúng ngay từ đầu)

1. `next.config.ts` đặt `agentRules: false` và `experimental: { agentUpgrade: false }` (không để `next dev` sửa tệp này hay hỏi nâng
   cấp giữa buổi), `serverExternalPackages: ["@electric-sql/pglite", "pg", "read-excel-file"]`, `poweredByHeader: false`.
2. PGlite không tự tạo thư mục cha: tạo `.data/` (`mkdirSync(..., { recursive: true })`) trước khi mở.
3. Hàm lấy người đang đăng nhập gọi `await headers()` ngay dòng đầu, để trang cần đăng nhập chạy theo từng lượt truy cập, không bị đóng
   gói tĩnh lúc build. Không thêm `loading.tsx` ở nhóm trang cần đăng nhập (làm hỏng chuyển hướng ở máy chủ).
4. Biểu mẫu gửi bằng `onSubmit` + `startTransition` gọi server action, không dùng `<form action>`: React 19 xoá trắng chữ đã nhập mỗi
   lần gửi, kể cả khi máy chủ báo lỗi.
5. Excel: `read-excel-file` trả ô ngày là Date lúc 00:00 UTC, nên ô chỉ có ngày lấy `YYYY-MM-DD` theo UTC; ô công thức trả `null`,
   không nhập. Kiểm hết rồi mới nhập, trong một transaction; có lỗi thì không nhập gì và báo đúng sheet, dòng, cột. Database đã có dữ
   liệu thì không nhập lại. Nhập cả cột mã có sẵn thì đặt lại bộ đếm mã (`setval`), để bản ghi tạo mới không trùng mã.
6. Lúc build trên Vibe Hosting chưa có database: không kết nối database ở bước build, chỉ khi app chạy.
7. Mở bản ghi của người khác bằng mã trên đường link thì trả trang "Không có quyền", không lộ dữ liệu.
8. Better Auth tạm chặn khi đăng nhập nhiều lần liên tiếp (chống dò mật khẩu). Giữ nguyên giới hạn này, không tắt. Khi tự kiểm trên
   máy, đổi qua lại nhiều tài khoản mà bị chặn thì chờ khoảng một phút rồi thử lại, hoặc dùng phiên đăng nhập đã có.
9. shadcn bản 4 mặc định dựng trên Base UI, không có thuộc tính `asChild` như phần lớn ví dụ trên mạng: luôn khởi tạo với `-b radix`
   (kiểu `radix-nova`). Gặp lỗi kiểu "Property 'asChild' does not exist" là đang dùng nhầm Base UI.
10. Bảng cơ hội kéo thả bằng `@dnd-kit/core`: mỗi cột là vùng thả (`useDroppable`), mỗi thẻ kéo được (`useDraggable`); thả xong gọi
    server action đổi giai đoạn, máy chủ kiểm quyền và ghi ai đổi, lúc nào, không tin giai đoạn gửi lên từ trình duyệt. Dùng
    `PointerSensor` có `activationConstraint: { distance: 6 }` để bấm nút trên thẻ không bị hiểu là kéo. Giữ menu **Chuyển sang** trên
    thẻ cho điện thoại và người dùng bàn phím.
11. Thành phần chạy trên trình duyệt (`"use client"`, ví dụ bảng kéo thả) không được import tệp có mã database. Danh mục dùng chung
    (giai đoạn, trạng thái, vai trò) để ở tệp riêng chỉ có hằng số, ví dụ `src/lib/danh-muc.ts`; build báo lỗi kéo theo `pg`, `pglite`
    vào trình duyệt là đang import nhầm.
12. Mã lưu dạng chữ mà chứa số (mã khách "1", "10", "2") thì database xếp theo chữ cái: 1, 10, 11, 2. Sắp xếp theo độ dài mã
    rồi mới theo mã (thêm `length(ma)` vào đầu `orderBy`), hoặc lưu mã số bằng cột số nguyên.
13. Thẻ `Card` kiểu `radix-nova` vẽ khung bằng `ring-1`, không phải `border`: muốn bỏ khung thì dùng `ring-0`, `border-0` không có
    tác dụng. Thẻ còn khung thì giữ khoảng đệm sẵn có, không đặt `px-0` cho `CardHeader`, `CardContent` (chữ sẽ dính sát khung).

---

HVN GROUP · www.hvn.vn
