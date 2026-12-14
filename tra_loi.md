# Bài S01-P1: Ba địa chỉ của trang đăng ký phòng tự học

## 1. Bảng dự đoán kết quả mở ba địa chỉ

| Địa chỉ | Ai mở được | Trình duyệt hiện gì | Vì sao |
|---|---|---|---|
| A | Chỉ máy có tệp ở đúng đường dẫn đó | Trên máy của Vy hiện trang "Đăng ký phòng tự học"; trên máy của người khác hiện thông báo lỗi không tìm thấy tệp (`ERR_FILE_NOT_FOUND`). | Địa chỉ bắt đầu bằng `file:///`, trình duyệt đọc trực tiếp tệp từ ổ đĩa `D:` cục bộ trên máy đang mở chứ không kết nối qua mạng tới máy chủ nào. |
| B | Mọi người có kết nối mạng (khi tên miền và máy chủ hoạt động thật) | Hiện trang "Đăng ký phòng tự học" (máy chủ trả về mã trạng thái HTTP `200 OK` và nội dung tệp `index.html`). | Địa chỉ dùng giao thức `https://` để kết nối qua mạng tới máy chủ `kytucxa.example` và trỏ đúng đường dẫn `/phong-tu-hoc/index.html` đã được đưa lên máy chủ. |
| C | Không ai mở được trang đăng ký (kể cả Vy) | Hiện trang báo lỗi không tìm thấy tài nguyên (`404 Not Found`). | Tên tệp bị gõ sai chính tả thành `indx.html` (thiếu chữ `e` so với `index.html`) nên máy chủ không tìm thấy tệp tương ứng trong thư mục `/phong-tu-hoc/`. |

*Lưu ý: Tên miền `kytucxa.example` chỉ là ví dụ minh họa nên kết quả với địa chỉ B và C được dự đoán dựa trên lập luận cấu trúc địa chỉ, không mở thử trực tiếp.*

---

## 2. Tách địa chỉ B thành ba phần

Địa chỉ B: `https://kytucxa.example/phong-tu-hoc/index.html`

1. **Giao thức (Scheme): `https`**
   - Trình duyệt dùng phần này để xác định cách thức kết nối và truyền tải dữ liệu với máy chủ qua giao thức web bảo mật có mã hóa (HTTPS).
2. **Tên miền / Máy chủ (Host / Domain): `kytucxa.example`**
   - Trình duyệt dùng phần này để tra cứu địa chỉ IP (qua DNS) nhằm tìm đúng máy chủ đang lưu trữ trang web trên mạng.
3. **Đường dẫn tài nguyên (Path): `/phong-tu-hoc/index.html`**
   - Trình duyệt gửi phần đường dẫn này lên máy chủ để yêu cầu máy chủ tìm và trả về đúng tệp `index.html` nằm trong thư mục `phong-tu-hoc`.

---

## 3. Tự kiểm dự đoán về địa chỉ A

- **Địa chỉ kiểm thử:** `file:///D:/phong-tu-hoc/index.html` (trỏ tới tệp không có thật trên máy hiện tại).
- **Cách kiểm tra:** Mở trực tiếp địa chỉ trên bằng trình duyệt nhân Chromium (Microsoft Edge / Google Chrome).
- **Mã lỗi ghi nhận được:** Trình duyệt không thể tải trang và trả về mã lỗi **`ERR_FILE_NOT_FOUND`** (`net::ERR_FILE_NOT_FOUND` - Không tìm thấy tệp tại đường dẫn chỉ định).

---

## 4. Chọn địa chỉ dán lên bảng tin

- **Địa chỉ được chọn:** **B** (`https://kytucxa.example/phong-tu-hoc/index.html`).
- **Giải thích:** Địa chỉ B sử dụng giao thức `https` trỏ tới tệp `index.html` đã được đặt trên máy chủ với đúng tên miền và chính tả đường dẫn, giúp mọi sinh viên trong tầng đều mở được trang đăng ký phòng tự học từ thiết bị của mình.
