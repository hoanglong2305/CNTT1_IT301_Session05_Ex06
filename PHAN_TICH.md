# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Ban đầu: `_data = ['Đón khách', 'Bến Thành', 'Sân bay', None]`, `_size = 3`, `index = 1`.

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| 1 | `_data[2] = _data[1]` | `['Đón khách', 'Bến Thành', 'Bến Thành', None]` |
| 2 | `_data[3] = _data[2]` | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Bến Thành']` |

Vòng làm mất "Sân bay": Vòng `j = 1`, vì dịch xuôi làm `'Bến Thành'` ghi đè `'Sân bay'` trước khi dịch.

## 2. Vòng dịch đúng chiều; chạy tay lại

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| 3 | `_data[3] = _data[2]` | `['Đón khách', 'Bến Thành', 'Sân bay', 'Sân bay']` |
| 2 | `_data[2] = _data[1]` | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Sân bay']` |

Gán `_data[1] = 'Chợ Lớn'` → `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']`. Số lần dịch: `2`.

## 3. Vì sao lần chèn thứ hai báo IndexError

- Lúc đó `_size = 4`, `_capacity = 4` (mảng đầy, chỉ số hợp lệ `0..3`).
- `insert` không gọi `_resize` khi đầy, nên lúc `j = 3`, lệnh `_data[j + 1] = _data[j]` ghi vào `_data[4]` gây `IndexError`.

## 4. Chỉ số âm

- **Mã hiện tại với `index = -1`**: Không chuẩn hóa số âm; vòng `range(-1, _size)` chạy từ `j = -1` gán `_data[0] = _data[-1]` rồi ghi đè sai mảng (và lỗi `IndexError` khi đầy).
- **Theo đặc tả (`index = -1`)**: Cộng `_size` → `n - 1` (khi `_size = 4` thành chỉ số `3`, trước điểm cuối).
- **Với `index = -99`**: Cộng `_size` vẫn `< 0`, kẹp về `0` (chèn đầu).

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình 6 điểm (`n = 6`, số lần dịch = `n - index`):

| Chèn vào | Số tham chiếu dịch |
|---|---|
| 0 | 6 |
| 2 | 4 |
| len | 0 |

- **Xấu nhất**: `O(n)` (chèn đầu dịch `n` phần tử, hoặc mảng đầy phải `_resize`).
- **Tốt nhất**: `O(1)` (chèn cuối khi mảng còn chỗ, `0` lần dịch).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng: `Route()`, `insert(0, "A")` | `['A']`, `moves = 0` | Đạt |
| Chèn khi đầy: `['A', 'B']`, `insert(0, "X")`, `insert(0, "Y")` | `['Y', 'X', 'A', 'B']`, `len = 4` | Đạt |
| Chỉ số âm: `['A', 'B', 'C']`, `insert(-1, "X")`, `insert(-99, "Y")` | `['Y', 'A', 'B', 'X', 'C']` | Đạt |
| Chỉ số vượt: `['A', 'B', 'C']`, `insert(99, "Z")` | `['A', 'B', 'C', 'Z']`, `moves = 0` | Đạt |
