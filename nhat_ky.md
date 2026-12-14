# Bài S01-P4: Nhật ký kiểm tra và sửa trang `trang-ai.html`

## 1. Các vấn đề đã phát hiện và hậu quả với người xem

1. **Thiếu thẻ `meta viewport` trong `<head>` (tệp gốc dòng 3–6):**
   - **Hậu quả:** Khi sinh viên mở trang trên điện thoại (chiều rộng `390 px`), trình duyệt di động giả lập khung hiển thị rộng `980 px` rồi thu nhỏ toàn bộ trang lại. Chữ và bảng lịch tập huấn trở nên rất nhỏ, khó đọc trực tiếp trên màn hình điện thoại.
   - **Cách sửa:** Bổ sung `<meta name="viewport" content="width=device-width, initial-scale=1.0">` vào phần `<head>`.
2. **Thẻ `<img>` thiếu thuộc tính `alt` và có chiều rộng cố định `400 px` (tệp gốc dòng 9):**
   - **Hậu quả:**
     - Người dùng trình đọc màn hình không nhận được mô tả về nội dung bức ảnh.
     - Trên màn hình điện thoại `390 px` (vùng nội dung thực tế còn `374 px` do lề mặc định `8 px` hai bên), ảnh rộng `400 px` bị tràn ra ngoài lề phải gây thanh cuộn ngang.
   - **Cách sửa:** Thêm thuộc tính `alt="Minh họa ba tình nguyện viên của đội Nắng Sớm"` và thêm `style="max-width: 100%; height: auto;"` để ảnh tự co giãn đúng tỷ lệ trên màn hình nhỏ.
3. **Thừa một ô `<td>Hội trường A2</td>` ở hàng thứ hai của phần `<tbody>` (tệp gốc dòng 35):**
   - **Hậu quả:** Hàng đầu tiên (tệp gốc dòng 30) đã dùng `<td rowspan="2">Hội trường A2</td>` để gộp cột "Phòng" xuống hàng thứ hai. Việc giữ thêm `<td>Hội trường A2</td>` ở dòng 35 khiến hàng thứ hai bị tính thành 4 cột trong bảng 3 cột, đẩy chữ "Hội trường A2" lòi ra thành một cột thừa lệch khỏi tiêu đề "Phòng", làm người xem lẫn trình đọc màn hình đọc sai cấu trúc lịch tập huấn.
   - **Cách sửa:** Loại bỏ dòng `<td>Hội trường A2</td>` bị thừa ở hàng "Kỹ năng đứng lớp".

---

## 2. Nhật ký Giữ - Sửa - Loại bỏ

| Đoạn mã (dòng trong tệp gốc) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<html lang="vi">` (dòng 2) | Giữ | Nội dung tiếng Việt, khai báo đúng ngôn ngữ | Trình kiểm W3C không báo lỗi hoặc cảnh báo nào về dòng này |
| `<head>` thiếu `<meta name="viewport">` (dòng 3–6) | Sửa | Bổ sung `<meta name="viewport" content="width=device-width, initial-scale=1.0">` để trình duyệt điện thoại hiển thị đúng tỷ lệ 1:1 thay vì thu nhỏ từ khung 980 px | Chế độ thiết bị `390 px` bản gốc đo được `innerWidth = 980`, `clientWidth = 980`; sau khi thêm đo được `innerWidth = 390`, `clientWidth = 390` |
| `<img src="images/doi-tinh-nguyen.png" width="400" height="240">` (dòng 9) | Sửa | Bổ sung `alt` cho trình đọc màn hình và `style="max-width: 100%; height: auto;"` để ảnh không vượt chiều rộng màn hình 390 px | Trình kiểm W3C báo `Error: An “img” element must have an “alt” attribute...`; thẻ Elements đo `img` rộng `400 px` > vùng nội dung `374 px`. Sau sửa: W3C 0 lỗi, `img` co còn `374 x 224.39 px`, `scrollWidth = 390` |
| `<h2>Việc đội đang làm</h2>` và `<ul>...</ul>` (dòng 11–16) | Giữ | Dùng đúng cấp tiêu đề `<h2>` dưới `<h1>` và dùng danh sách không thứ tự `<ul>` hợp ngữ nghĩa cho các hoạt động ngang hàng | Trình kiểm W3C không báo lỗi; trên thẻ Elements phân cấp rõ ràng và xuống dòng gọn trong khung `390 px` |
| `<td>Hội trường A2</td>` trong hàng "Kỹ năng đứng lớp" (dòng 35) | Loại bỏ | Hàng trên (dòng 30) đã có `<td rowspan="2">Hội trường A2</td>` chiếm cột Phòng cho cả hai hàng; để ô này gây dư thành 4 cột trong bảng 3 cột | Trình kiểm W3C báo `Warning: A table row was 4 columns wide and exceeded the column count established by the first row (3)`; Elements hiển thị ô này lòi sang cột thứ 4. Sau khi xóa: W3C không còn cảnh báo |
| `<tfoot><tr><td colspan="3">...</td></tr></tfoot>` (dòng 43–47) | Giữ | Dùng đúng thẻ `<tfoot>` cho ghi chú cuối bảng và `colspan="3"` khớp đúng 3 cột của bảng | Trình kiểm W3C không báo lỗi; trên thiết bị `390 px` bảng có chiều rộng `374 px`, không tràn ngang |
| `<p><a href="https://example.com/nang-som/phieu-dang-ky" target="_blank" rel="noopener">Mở phiếu đăng ký</a></p>` (dòng 55) | Giữ | Văn bản liên kết rõ nghĩa và đã có `rel="noopener"` an toàn khi mở ở thẻ mới | Trình kiểm W3C không báo lỗi; liên kết hiển thị rõ ràng, dễ bấm ở `390 px` |

---

## 3. Kiểm chứng sau khi sửa

- **Trình kiểm W3C (Nu HTML Checker):** `0` lỗi (errors), `0` cảnh báo (warnings).
- **Chế độ thiết bị `390 x 844 px` & Thẻ Elements:** `clientWidth = 390 px`, `scrollWidth = 390 px` (không có thanh cuộn ngang), cỡ chữ đọc được bình thường, bảng lịch tập huấn hiển thị chuẩn 3 cột, ảnh tự thu về `374 x 224.39 px` giữ nguyên tỷ lệ `400 x 240`.
