# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Không cần nhập thêm | In toàn bộ danh mục `<STT>. <mã> \| <tên> \| <giá>` và `Có <n> sản phẩm` | Danh mục rỗng -> `Có 0 sản phẩm` |
| 2. Lọc theo giá | Menu phụ (`str`: `"1"`..`"4"`), giá (`str` số nguyên `0..200.000.000`, cho phép dấu chấm ngăn cách) | In các sản phẩm khớp (trả list mới, không sửa danh mục gốc) và `Có <n> sản phẩm`; chọn `4` quay lại menu chính | Chọn khác `1..4`: `Lỗi: Lựa chọn lọc phải từ 1 đến 4`; Giá sai (`-1`, `200000001`, `3,5`, chữ, rỗng): `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`; Khoảng ngược (`low > high`): `Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>`; Khoảng rỗng: `Có 0 sản phẩm` |
| 3. Gợi ý theo ngân sách | Ngân sách (`str`, hợp lệ `0..200.000.000`) | Hai dòng `Vừa túi tiền nhất: <mã> \| <tên> \| <giá>` và `Rẻ nhất vượt ngân sách: <mã> \| <tên> \| <giá>` | Ngân sách `<` giá nhỏ nhất -> dòng 1 là `không có`; Ngân sách `>=` giá lớn nhất -> dòng 2 là `không có`; Danh mục rỗng -> cả hai là `không có`; Ngân sách sai -> `Lỗi: Giá phải là số nguyên từ 0 đến 200000000` |
| 4. Thêm sản phẩm | Giá (`str`), Mã (`str`, `NK` + 4 chữ số), Tên (`str`, 1–40 ký tự) | Chèn đúng chỗ theo `(giá, mã)`, cập nhật `codes` và in `Đã thêm <MÃ> ở vị trí <i>` (đếm từ 1) | Giá sai -> `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`; Mã sai -> `Lỗi: Mã sản phẩm phải có dạng NK và 4 chữ số`; Mã trùng -> `Lỗi: Mã sản phẩm đã có: <MÃ>`; Tên rỗng hoặc > 40 ký tự -> `Lỗi: Tên sản phẩm phải có từ 1 đến 40 ký tự` (không thêm) |
| 5. Thoát / Menu chính | Lựa chọn menu chính (`str`: `"1"`..`"5"`) | Chọn `5`: `Danh mục có <n> sản phẩm. Tạm biệt!` và thoát | Chọn khác `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

1. Khởi tạo `catalog = make_catalog()` và tập mã `codes = {item[1] for item in catalog}`.
2. Lặp vô hạn cho đến khi chọn `5`:
   - In menu chính (`1`–`5`), đọc `choice`.
   - **Chọn `1`**: gọi `show_rows(catalog)`.
   - **Chọn `2`**: gọi `filter_menu(catalog)` trong `try ... except ValueError`:
     - In menu phụ: `1. Trong khoảng giá`, `2. Dưới mức giá`, `3. Từ mức giá trở lên`, `4. Quay lại`.
     - Chọn `1` -> đọc `Giá từ`, `Giá đến` qua `check_price` -> `show_rows(in_range(catalog, low, high))`.
     - Chọn `2` -> đọc `Mức giá` -> `show_rows(below(catalog, price))`.
     - Chọn `3` -> đọc `Mức giá` -> `show_rows(at_least(catalog, price))`.
     - Chọn `4` -> quay lại menu chính.
     - Khác -> báo `ValueError("Lựa chọn lọc phải từ 1 đến 4")`.
   - **Chọn `3`**: đọc ngân sách qua `check_price`, gọi `best, nxt = suggest(catalog, budget)` và in 2 dòng gợi ý (`không có` nếu `None`).
   - **Chọn `4`**: đọc giá, mã, tên; gọi `add_product(catalog, codes, ...)` trong `try ... except ValueError` -> in `Đã thêm <MÃ> ở vị trí <pos + 1>`.
   - **Chọn `5`**: in `Danh mục có <n> sản phẩm. Tạm biệt!` và `break`.
   - **Khác**: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

### Vì sao bộ 1 phần tử `(giá,)` đứng trước mọi sản phẩm cùng giá?
Mỗi phần tử trong `catalog` là bộ 3 phần tử `(price, code, name)`. Khi Python so sánh `(p,)` với `(p, code, name)`:
- Phần tử đầu tiên bằng nhau (`p == p`).
- Python so tiếp độ dài vì `(p,)` đã hết phần tử trong khi `(p, code, name)` vẫn còn -> theo quy tắc so sánh tuple, tuple ngắn hơn là tiền tố luôn **nhỏ hơn hẳn**: `(p,) < (p, code, name)`.
- Mặt khác, với mọi sản phẩm có `price < p`, phần tử đầu đã nhỏ hơn nên `(price, code, name) < (p,)`.
-> Do đó `bisect_left(catalog, (p,))` luôn trả về **chỉ số của sản phẩm đầu tiên có `giá >= p`**.

### Mốc tìm cho từng truy vấn
- `below(catalog, price)`: `idx = bisect_left(catalog, (price,))` -> trả `catalog[:idx]`.
- `at_least(catalog, price)`: `idx = bisect_left(catalog, (price,))` -> trả `catalog[idx:]`.
- `in_range(catalog, low, high)`: `left = bisect_left(catalog, (low,))`, `right = bisect_left(catalog, (high + 1,))` -> trả `catalog[left:right]`.
- `suggest(catalog, budget)`: `idx = bisect_left(catalog, (budget + 1,))` -> `best = catalog[idx - 1]` (nếu `idx > 0`), `nxt = catalog[idx]` (nếu `idx < len(catalog)`).

### Bảng vị trí các mốc trên 8 sản phẩm mẫu
Danh mục mẫu (`len = 8`):
`0: 2.490.000 (NK1007)`, `1: 3.990.000 (NK1002)`, `2: 3.990.000 (NK1005)`, `3: 6.490.000 (NK1001)`, `4: 8.990.000 (NK1004)`, `5: 8.990.000 (NK1008)`, `6: 12.990.000 (NK1003)`, `7: 24.990.000 (NK1006)`.

| Mốc giá `p` | `bisect_left(catalog, (p,))` | `bisect_left(catalog, (p + 1,))` | Ý nghĩa trên danh mục mẫu |
|---|---|---|---|
| `3.990.000` | `1` (trước `NK1002`) | `3` (sau `NK1005`, trước `NK1001`) | Nhóm giá `3.990.000` nằm tại lát cắt `[1:3]` |
| `4.000.000` | `3` (trước `NK1001`) | `3` | Không có sản phẩm giá `4.000.000` |
| `8.990.000` | `4` (trước `NK1004`) | `6` (sau `NK1008`, trước `NK1003`) | Nhóm giá `8.990.000` nằm tại `[4:6]`; khoảng `[3.990.000, 8.990.000]` là `catalog[1:6]` (5 sản phẩm) |
| `9.000.000` | `6` (trước `NK1003`) | `6` | Với ngân sách `9.000.000`: `best = catalog[5]` (`NK1008`), `nxt = catalog[6]` (`NK1003`) |

## 4. Mốc "giá đến + 1"

- Vì giá sản phẩm là **số nguyên**, điều kiện `giá <= high` tương đương chặt với `giá < high + 1`.
- Do đó, `bisect_left(catalog, (high + 1,))` tìm đúng chỉ số đầu tiên có `giá >= high + 1` (tức `giá > high`), bao trọn toàn bộ các sản phẩm có `giá == high` ở bên trái mốc cắt.
- **Vì sao `bisect_right(catalog, (high,))` bị sai?**
  Bởi vì với bất kỳ sản phẩm nào có giá đúng bằng `high`, ta luôn có `(high,) < (high, code, name)`. Khi chạy `bisect_right(catalog, (high,))`, mọi sản phẩm giá `high` đều được coi là **lớn hơn hẳn** `(high,)`, nên `bisect_right` dừng ở **trước** nhóm giá `high` (trả kết quả giống hệt `bisect_left(catalog, (high,))`), làm **mất toàn bộ sản phẩm có giá đúng bằng `high`**!
  Ví dụ với `high = 8.990.000`: `bisect_right(catalog, (8990000,))` trả về **`4`** (bỏ rơi `NK1004` và `NK1008`), trong khi đúng phải là **`6`**.

## 5. Big-O

Gọi `n` là số sản phẩm trong danh mục và `k` là số sản phẩm khớp trong kết quả lọc:
- **`suggest(catalog, budget)`**: thời gian **$O(\log n)$** (1 lần `bisect_left` + truy cập trực tiếp `O(1)`), bộ nhớ phụ **$O(1)$**.
- **`in_range`, `below`, `at_least`**: tìm biên bằng `bisect_left` tốn **$O(\log n)$**, tạo lát cắt list mới tốn **$O(k)$** -> tổng thời gian **$O(\log n + k)$**, bộ nhớ phụ **$O(k)$**.
- **`add_product(catalog, codes, ...)`**: kiểm tra trùng mã trong `set` tốn **$O(1)$**, tìm vị trí chèn bằng `bisect_left` tốn **$O(\log n)$**, nhưng thao tác `catalog.insert(pos, product)` phải dịch tối đa `n` phần tử sang phải tốn **$O(n)$** -> tổng thời gian **$O(n)$**, bộ nhớ phụ **$O(1)$**.
