# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

- **Vì sao `largest([])` gây `IndexError`:** Mã hiện tại chỉ có trường hợp cơ sở `if len(transactions) == 1:`. Khi truyền `[]`, `len([]) == 0 != 1`, nên hàm đi tiếp xuống dòng `if transactions[0] > largest(transactions[1:]):` và cố truy cập `transactions[0]` trên list rỗng, gây lỗi `IndexError: list index out of range`.
- **Cách sửa trường hợp cơ sở:** Kiểm tra list rỗng trước, rồi giữ cơ sở 1 phần tử:

```python
if not transactions:
    return None
if len(transactions) == 1:
    return transactions[0]
```

## 2. Cây lời gọi

Với `[1, 2, 3]` (tăng dần), ở mỗi tầng `transactions[0] <= largest(transactions[1:])` nên nhánh `if` sai và hàm gọi đệ quy **2 lần** trên `transactions[1:]`:

```text
largest([1, 2, 3])
├── largest([2, 3])
│   ├── largest([3])
│   └── largest([3])
└── largest([2, 3])
    ├── largest([3])
    └── largest([3])
```

Với `[3, 2, 1]` (giảm dần), ở mỗi tầng `transactions[0] > largest(transactions[1:])` nên hàm `return transactions[0]` ngay ở nhánh `if`, không gọi lần thứ hai:

```text
largest([3, 2, 1])
└── largest([2, 1])
    └── largest([1])
```

| List | Số lời gọi |
|---|---|
| [1, 2, 3] | 7 |
| [3, 2, 1] | 3 |

## 3. Số lời gọi đo được với list tăng dần

Đo bằng biến đếm toàn cục trên mã gốc với list tăng dần (`[1, 2, ..., n]`):

| Độ dài | Số lời gọi |
|---|---|
| 10 | 1.023 (`2^10 - 1`) |
| 15 | 32.767 (`2^15 - 1`) |
| 20 | 1.048.575 (`2^20 - 1`) |

Vì sao list giảm dần nhanh: Ở list giảm dần, phần tử đầu `transactions[0]` luôn lớn hơn giá trị lớn nhất của phần còn lại `transactions[1:]`, nên điều kiện `if transactions[0] > largest(transactions[1:]):` luôn đúng và hàm trả về `transactions[0]` ngay, bỏ qua lệnh gọi `largest(transactions[1:])` thứ hai. Nhờ vậy mỗi tầng chỉ gọi đệ quy 1 lần (`n` lời gọi) thay vì nhân đôi theo lũy thừa `2^n - 1` như list tăng dần.

## 4. Phần ghép mới; số lời gọi; Big-O

Lưu kết quả của lời gọi đệ quy duy nhất vào một biến rồi dùng lại:

```python
rest_largest = largest(transactions[1:])
if transactions[0] > rest_largest:
    return transactions[0]
return rest_largest
```

- **Số lời gọi sau khi sửa:** Với list dài `n` (`n >= 1`), hàm chỉ cần đúng **`n` lời gọi** (còn list rỗng `n = 0` chỉ cần **1 lời gọi**).
- **Big-O thời gian:**
  - Số lời gọi đệ quy (và số phép so sánh) giảm từ `O(2^n)` xuống **`O(n)`**.
  - Nếu tính thêm chi phí tạo lát cắt `transactions[1:]` ở mỗi tầng đệ quy, tổng thời gian thực tế là **`O(n^2)`** (thay vì `O(2^n)`).

## 5. Chi phí sao chép lát cắt

- Ở lời gọi đầu (list dài `n`), `transactions[1:]` tạo list mới dài `n - 1`; lời gọi tiếp theo tạo list dài `n - 2`; ...; lời gọi cuối tạo list dài `1`.
- Tổng số phần tử được sao chép với list dài `n` (`n >= 1`) là:

```text
(n - 1) + (n - 2) + ... + 1 = n * (n - 1) / 2
```

- **Ảnh hưởng khi `n` chỉ vài trăm:** Với vài trăm giao dịch mỗi tháng (ví dụ `n = 300`), tổng số tham chiếu được sao chép là `300 * 299 / 2 = 44.850`, xử lý trong Python chỉ mất vài phần nghìn giây và độ sâu đệ quy (`300`) vẫn nằm xa dưới giới hạn mặc định (~`1.000`). Do đó không gây chậm hay lỗi tràn ngăn xếp ở quy mô vài trăm giao dịch.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `largest([])` (list rỗng) | `None` | `None` |
| `largest([75000])` (một phần tử) | `75000` | `75000` |
| `largest([10000 * k for k in range(1, 31)])` (30 phần tử tăng dần) | `300000` | `300000` |
| `largest([200000, 500000, 150000, 500000, 100000])` (hai giao dịch bằng nhau và lớn nhất) | `500000` | `500000` |
