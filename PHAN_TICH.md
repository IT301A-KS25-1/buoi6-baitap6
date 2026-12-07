# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Ban đầu `_data = ["Đón khách", "Bến Thành", "Sân bay", None]`, chèn `"Chợ Lớn"` tại chỉ số `1`.

| Vòng (j) | Lệnh gán | `_data` sau vòng |
|---|---|---|
| 1 | `_data[2] = _data[1]` | `["Đón khách", "Bến Thành", "Bến Thành", None]` |
| 2 | `_data[1] = _data[0]` | `["Đón khách", "Đón khách", "Bến Thành", None]` |

**Vòng làm mất "Sân bay":** Vòng đầu tiên, khi gán `_data[2] = _data[1]`, giá trị `"Sân bay"` tại vị trí 2 bị ghi đè bởi `"Bến Thành"`.

## 2. Vòng dịch đúng chiều; chạy tay lại

Cần dịch các phần tử từ phải sang trái để không ghi đè dữ liệu chưa được di chuyển.

| Vòng (j) | Lệnh gán | `_data` sau vòng |
|---|---|---|
| 1 | `_data[3] = _data[2]` | `["Đón khách", "Bến Thành", "Sân bay", "Sân bay"]` |
| 2 | `_data[2] = _data[1]` | `["Đón khách", "Bến Thành", "Bến Thành", "Sân bay"]` |

Sau khi dịch, gán `_data[1] = "Chợ Lớn"`.

Kết quả: `["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"]`.

Số tham chiếu phải dịch: **2**.

## 3. Vì sao lần chèn thứ hai báo IndexError

Ban đầu mảng có `_capacity = 4`, `_size = 3`.

Sau lần chèn đầu tiên, `_size` tăng lên 4, bằng `_capacity`. Mảng đã đầy.

Lần chèn thứ hai, chương trình cố gắng ghi vào vị trí `_data[4]`, nhưng chỉ số hợp lệ của mảng là từ 0 đến 3 nên gây lỗi `IndexError`.

**Cách sửa:** Kiểm tra mảng đã đầy hay chưa. Nếu đầy thì tăng sức chứa bằng cách nhân đôi `_capacity`, sau đó mới dịch phần tử và chèn dữ liệu.

## 4. Chỉ số âm

Trong Python, chỉ số âm dùng để truy cập phần tử tính từ cuối danh sách. Tuy nhiên, khi chèn phần tử, cần chuẩn hóa chỉ số âm theo vị trí chèn.

- `insert(-1, "Quận 3")`: chèn trước điểm dừng cuối cùng.
- `insert(-99, "Đổ xăng")`: chỉ số quá nhỏ được đưa về vị trí đầu tiên (0).
- Chỉ số lớn hơn `_size` được đưa về cuối danh sách.

**Cách sửa:** Nếu `index < 0`, tính lại bằng `max(0, _size + index)`.

## 5. Số tham chiếu phải dịch; Big-O

Giả sử lộ trình có 6 điểm dừng.

| Chèn vào | Số tham chiếu dịch |
|---|---:|
| 0 | 6 |
| 2 | 4 |
| len | 0 |

**Độ phức tạp thời gian:**

- Tốt nhất: O(1), khi chèn cuối và không cần mở rộng mảng.
- Xấu nhất: O(n), khi chèn đầu hoặc phải mở rộng mảng và dịch các phần tử.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Mảng rỗng, chèn `(0, "Đón khách")` | `["Đón khách"]` | Đạt |
| Mảng đầy, có `["A"]`, chèn `(0, "B")` | `["B", "A"]` | Đạt |
| Có `["A", "B", "C"]`, chèn `(-1, "X")` | `["A", "B", "X", "C"]` | Đạt |
| Có `["A", "B"]`, chèn `(99, "C")` | `["A", "B", "C"]` | Đạt |

