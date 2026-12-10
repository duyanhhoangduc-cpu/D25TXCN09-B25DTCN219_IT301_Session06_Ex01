# Phân tích lỗi: bảng giá cước theo km
## 1. last() với bảng 4 mức

`size()` là 4 nên `last()` cũ gọi `get(4)`. Chỉ số hợp lê là 0 đến 3, nên 4 không hợp lệ. Sửa thành `get(size() - 1)`, tức là `get(3)`.

## 2. Điều kiện trong _check; vì sao lỗi là list index out of range

| Chỉ số | Đặc tả | _check của mã hiện tại |
|---|---|---|
| -1 | Không hợp lệ | Báo lỗi đặc tả |
| 3 | Hợp lệ | Cho qua |
| 4 | Không hợp lệ | Cho qua sai |

Điều kiện cũ chỉ chặn `i < 0` hoặc `i > size()`, nên chỉ số bằng `size()` vẫn qua. Sau đó list tự báo `list index out of range`, vì truy cập list bằng 4; mã chưa kịp báo lỗi đúng của ADT. Cần đổi thành `i >= size()`.

## 3. _data và size() sau set(1,11000)

Mã cũ tạo `_data = [12000, 11000, 10000, 9000, 8000]`, `size()` là 5. Nguyên nhân là `insert(1,..)` chèn thêm chứ không thay giá. Nó dịch 3 tham chiếu sang phải (n - i), độ phức tạp O(n).

## 4. Big-O sau khi sửa

| Thao tác | Big-O |
|---|---|
| get | O(1) |
| set | O(1) |
| size | O(1) |
| last | O(1) |

## 5. Vì sao không đọc thẳng _data

Màn hình nên gọi `last()` thay vì đọc `table._data[-1]`. `_data` là chi tiết cài đăt, nếu lớp đổi cấu trúc thì các màn hình có thể hỏng. Gọi qua ADT giúp chỉ cần sửa lớp mà nơi khác vẫn dùng như cũ.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `FareTable([15000])`, gọi `last()` | `15000`, size là 1 | Đúng |
| Bảng 4 mức, gọi `get(size())` hoặc `set(size(), 1)` | `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Đúng |
| Bảng 4 mức, gọi `get(-1)` hoặc `set(-1, 1)` | `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Đúng |
| Bảng `[12000, 10000, 9000, 8000]`, sửa chỉ số 3 thành `7500` | `[12000, 10000, 9000, 7500]`, size vẫn 4 | Đúng |