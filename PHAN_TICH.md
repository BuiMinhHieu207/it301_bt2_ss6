# PHÂN TÍCH LỖI: ƯỚC LƯỢNG CHI PHÍ THAO TÁC

## 1. Các tham chiếu phải dịch

Với list `["A", "B", "C", "D", "E", "F"]`:

| Thao tác | Các tham chiếu phải dịch | Số lượng | Công thức đúng |
|---|---|---:|---|
| `pop(0)` | B, C, D, E, F dịch trái một vị trí | 5 | `n - i - 1 = 6 - 0 - 1` |
| `pop(5)` | Không có phần tử phía sau F | 0 | `n - i - 1 = 6 - 5 - 1` |
| `insert(0, x)` | A, B, C, D, E, F dịch phải một vị trí | 6 | `n - i = 6 - 0` |
| `insert(6, x)` | Không có phần tử nào phải dịch | 0 | `n - i = 6 - 6` |

Mã cũ dùng `n - i` cho `pop`, nên lớn hơn kết quả đúng 1. Với `insert`, mã cũ dùng `n - i - 1`, nên nhỏ hơn kết quả đúng 1.

## 2. pop(-1)

Mã cũ tính trực tiếp `n - i`, nên với `n = 6`, `i = -1` cho kết quả `6 - (-1) = 7`.

Theo quy tắc chỉ số âm của Python, phải đổi `i = i + n` trước khi tính. Vì vậy `-1` trở thành `5`. Công thức `pop` là `n - i - 1`, nên kết quả là `6 - 5 - 1 = 0`.

## 3. insert(99, x)

Mã cũ không kẹp chỉ số lớn hơn `n` đúng cách theo công thức dịch. Với `i = 99`, mã cũ trả `6 - 99 - 1 = -94`.

Theo hành vi `list.insert`, chỉ số lớn hơn `n` được kẹp về `n`. Do đó `i = 6`, số tham chiếu phải dịch là `n - i = 6 - 6 = 0`.

Với chỉ số âm, dùng `i = max(0, n + i)`. Ví dụ `insert(-2, x)` trên 6 phần tử: `i = 4`, cần dịch `6 - 4 = 2` tham chiếu. Chỉ số rất âm được kẹp về 0.

## 4. queue_cost: vì sao gấp đôi; công thức đóng

Mã cũ lấy chi phí của lần `pop(0)` đầu tiên là `n`, rồi nhân với `k`. Cách tính này giả định mỗi lần lấy đơn đều phải dịch `n` tham chiếu, trong khi hàng giảm đi một người sau mỗi lần lấy.

Lần lượt phục vụ ở đầu hàng có số tham chiếu phải dịch là:
`n - 1`, `n - 2`, ..., `n - m`, với `m = min(max(k, 0), n)`.

Tổng chi phí:
`(n - 1) + (n - 2) + ... + (n - m)`
`= m * (2*n - m - 1) / 2`.

Khi phục vụ hết hàng, `m = n`, nên tổng là `n * (n - 1) / 2`.

Với `n = 200.000`, tổng đúng là `19.999.900.000`, không phải `40.000.000.000`.

## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()

- Phục vụ bằng `pop(0)`: tổng số tham chiếu dịch là `n(n-1)/2` = `19.999.900.000`; độ phức tạp tổng cộng là `O(n²)`.
- Đảo hàng một lần rồi dùng `pop()`: đảo list tốn `O(n)`, mỗi `pop()` cuối danh sách tốn `O(1)`, tổng n lần lấy là `O(n)`. Cách này giảm đáng kể số thao tác dịch; thao tác `pop()` cuối không cần dịch tham chiếu.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---:|---|
| `shift_cost("pop", 0, 0)` – list rỗng | `ValueError("chỉ số không hợp lệ")` | Đạt |
| `shift_cost("pop", 6, -6)` – chỉ số `-n` | `5` | Đạt |
| `shift_cost("insert", 6, -99)` – chỉ số rất âm | `6` | Đạt |
| `queue_cost(5, 9)` – `k` lớn hơn `n` | `10` | Đạt |
