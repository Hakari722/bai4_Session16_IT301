# Phân tích và thiết kế: soát vé Lotte Cinema

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Quét vé | Mã vé (`str`, bỏ khoảng trắng, không phân biệt hoa/thường) | Thêm vào `scanned` và in `Mời vào, ghế <ghế>.` | Vé lạ hoặc đã hoàn: `Lỗi: Vé không thuộc suất chiếu này: <MÃ>`; vé quét lại: `Lỗi: Vé <MÃ> đã quét, ghế <ghế>` (`scanned` không đổi) |
| 2. Hoàn vé | Mã vé (`str`, bỏ khoảng trắng, không phân biệt hoa/thường) | Xóa khỏi `tickets`, in `Đã hoàn vé, ghế <ghế> được mở bán lại.` | Vé lạ hoặc đã hoàn: `Lỗi: Vé không thuộc suất chiếu này: <MÃ>`; vé đã quét rồi: `Lỗi: Vé đã quét, không hoàn được` |
| 3. Thống kê suất chiếu | Lựa chọn menu phụ (`"1"` hoặc `"2"`) | `"1"`: `Đã vào <k>/<n> khách`; `"2"`: `Chưa vào: <mã (ghế), ...>` theo thứ tự bán | Tất cả đã vào: `Chưa vào: không có`; menu phụ sai: `Lựa chọn không hợp lệ.` |
| Menu | Lựa chọn chức năng (`str`, kỳ vọng `"1"`–`"4"`) | Gọi chức năng `1`–`3`; chọn `"4"` in `Đã vào <k>/<n> khách. Đóng cửa phòng chiếu!` và thoát | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` (hỏi lại) |

## 2. Luồng chương trình

1. Khởi tạo `tickets = make_show()` (8 vé `LT1001`–`LT1008`) và `scanned = set()`.
2. Vào vòng lặp `while True`: gọi `show_menu()` và đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
3. Nếu `choice == "1"`: đọc `code_text`, gọi `scan(tickets, scanned, code_text)` kiểm tra mã có trong `tickets` và chưa có trong `scanned` trước khi thêm vào `scanned` và trả về ghế; bắt `ValueError` để in `Lỗi: <thông báo>`.
4. Nếu `choice == "2"`: đọc `code_text`, gọi `refund(tickets, scanned, code_text)` kiểm tra mã có trong `tickets` và chưa có trong `scanned` trước khi `tickets.pop(code)`; bắt `ValueError` để in `Lỗi: <thông báo>`.
5. Nếu `choice == "3"`: in menu phụ `1. Số khách đã vào  2. Vé chưa vào`, đọc lựa chọn:
   - `"1"`: in `arrived_line(tickets, scanned)`.
   - `"2"`: gọi `not_arrived(tickets, scanned)`, nếu rỗng in `Chưa vào: không có`, ngược lại nối bằng `", "`.
   - Khác: in `Lựa chọn không hợp lệ.`.
6. Nếu `choice == "4"`: in `<arrived_line>. Đóng cửa phòng chiếu!` và `break` thoát vòng lặp.
7. Lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` và lặp lại.

## 3. Sau từng thao tác

| Thao tác | `scanned` | Số vé của suất | Kết quả |
|---|---|---|---|
| Khởi tạo `make_show()` | `set()` | `8` | `8` vé `LT1001`–`LT1008` |
| Quét `LT1001` | `{"LT1001"}` | `8` | `Mời vào, ghế F07.` |
| Quét `lt1001` (lần 2) | `{"LT1001"}` | `8` | `Lỗi: Vé LT1001 đã quét, ghế F07` |
| Quét `LT2001` (vé lạ) | `{"LT1001"}` | `8` | `Lỗi: Vé không thuộc suất chiếu này: LT2001` |
| Quét `lt1003` | `{"LT1001", "LT1003"}` | `8` | `Mời vào, ghế G01.` |
| Hoàn vé `LT1005` | `{"LT1001", "LT1003"}` | `7` | `Đã hoàn vé, ghế H10 được mở bán lại.` |
| Hoàn vé `LT1003` (đã quét) | `{"LT1001", "LT1003"}` | `7` | `Lỗi: Vé đã quét, không hoàn được` |

## 4. `dict`, `set` và Big-O

- **Vì sao vé đã quét là `set` mà vé của suất chiếu là `dict`:**
  - `tickets` cần ánh xạ `mã vé -> ghế` để in đúng số ghế khi quét hoặc hoàn vé, đồng thời `dict` trong Python giữ nguyên thứ tự chèn (thứ tự bán vé) cho chức năng thống kê vé chưa vào, và hỗ trợ tra cứu/xóa khóa trong $O(1)$ trung bình.
  - `scanned` chỉ cần ghi nhận "vé đã quét hay chưa" (tập hợp không trùng lặp) mà không cần giá trị đi kèm, nên dùng `set` để vừa gọn bộ nhớ vừa kiểm tra `code in scanned` và `scanned.add(code)` trong $O(1)$ trung bình (tránh $O(n)$ của `in` trên `list`).

- **Big-O thời gian** (với $n$ là số vé của suất chiếu):
  - `scan(tickets, scanned, code_text)`: **$O(1)$ trung bình** (kiểm tra `code in tickets`, `code in scanned`, `scanned.add(code)` đều là tra cứu bảng băm).
  - `refund(tickets, scanned, code_text)`: **$O(1)$ trung bình** (kiểm tra `in tickets`, `in scanned`, và `tickets.pop(code)` đều trên bảng băm).
  - `not_arrived(tickets, scanned)`: **$O(n)$** (duyệt qua $n$ cặp `(code, seat)` trong `tickets` theo thứ tự bán, mỗi lần kiểm tra `code not in scanned` tốn $O(1)$ trung bình).
