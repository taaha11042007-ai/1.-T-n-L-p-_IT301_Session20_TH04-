# Phân tích và thiết kế: cước taxi Vinasun

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem bảng cước | Lựa chọn `1`, loại xe hiện tại | Bảng giá 4 bậc của loại xe | Không có |
| Chọn loại xe | Lựa chọn `2`, loại xe `4` hoặc `7` (str) | Đang tính cho xe 4 hoặc 7 chỗ | `Lỗi: Loại xe phải là 4 hoặc 7` |
| Tính một chuyến | Lựa chọn `3`, quãng đường (str) | Quãng đường, bậc và cước | `Lỗi: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân` |
| Tính nhiều chuyến | Lựa chọn `4`, chuỗi quãng đường phân cách bằng `;` | Kết quả từng chuyến và tổng tiền | `Lỗi: Chuyến thứ <k>: <lỗi>` |
| Không nhập chuyến | Chuỗi rỗng hoặc chỉ có dấu `;` | Không có | `Lỗi: Chưa nhập chuyến nào` |
| Thoát | Lựa chọn `5` | `Tạm biệt!` | Không có |
| Lựa chọn sai | Chuỗi không thuộc `1` đến `5` | Không có | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

### Kiểm tra quãng đường

Hợp lệ:
- `0.1`
- `1`
- `1.0`
- `10`
- `12.5`
- `999.9`

Không hợp lệ:
- `0`, `0.0`
- `1000`
- `12.55`
- `1,5`
- `-3`
- `x`
- Chuỗi rỗng
- `5.`
- `.5`

Quãng đường được chuyển thành số nguyên theo đơn vị 0,1 km.

## 2. Luồng chương trình và menu phụ

### Luồng chương trình chính

1. Khởi tạo loại xe mặc định là xe 4 chỗ.
2. Hiển thị menu chính.
3. Nhận lựa chọn của người dùng.
4. Xử lý chức năng tương ứng:
   - `1`: Hiển thị bảng cước của loại xe hiện tại.
   - `2`: Hiển thị menu chọn loại xe, kiểm tra dữ liệu và cập nhật loại xe.
   - `3`: Nhập quãng đường, kiểm tra dữ liệu, xác định bậc và tính cước.
   - `4`: Nhập danh sách chuyến, kiểm tra toàn bộ dữ liệu, tính cước từng chuyến và tổng tiền.
   - `5`: In lời chào tạm biệt và kết thúc chương trình.
5. Nếu lựa chọn không hợp lệ, thông báo lỗi.
6. Quay lại menu chính sau khi xử lý xong.

### Menu phụ chọn loại xe

- Người dùng nhập loại xe `4` hoặc `7`.
- Gọi hàm `check_car()` để kiểm tra.
- Nếu hợp lệ, cập nhật loại xe hiện tại.
- Nếu không hợp lệ, giữ nguyên loại xe cũ và thông báo lỗi.

### Xử lý nhiều chuyến

- Tách chuỗi bằng dấu `;`.
- Bỏ khoảng trắng và loại bỏ phần tử rỗng.
- Kiểm tra từng chuyến theo thứ tự.
- Nếu có chuyến sai, dừng xử lý và thông báo vị trí chuyến bị lỗi.
- Chỉ in kết quả khi tất cả chuyến đều hợp lệ.
- Tính tổng tiền của các chuyến hợp lệ.

## 3. bisect_left hay bisect_right: bảng bậc

Sử dụng:

`bisect_left(LIMITS, tenths)`

Trong đó:

`LIMITS = [10, 100, 300]`

Các ngưỡng được lưu theo đơn vị 0,1 km:

- `10`: 1.0 km.
- `100`: 10.0 km.
- `300`: 30.0 km.

### So sánh kết quả

| Quãng đường | tenths | bisect_left | bisect_right | Bậc đúng |
|---|---:|---:|---:|---:|
| 1.0 km | 10 | 0 | 1 | 1 |
| 1.1 km | 11 | 1 | 1 | 2 |
| 10.0 km | 100 | 1 | 2 | 2 |
| 10.1 km | 101 | 2 | 2 | 3 |
| 30.0 km | 300 | 2 | 3 | 3 |
| 30.1 km | 301 | 3 | 3 | 4 |

### Giải thích

- `bisect_left()` trả về vị trí chèn đứng trước phần tử có giá trị bằng giá trị tìm kiếm.
- `bisect_right()` trả về vị trí chèn đứng sau phần tử có giá trị bằng giá trị tìm kiếm.
- Theo đề bài, ngưỡng thuộc bậc thấp hơn. Ví dụ 10.0 km vẫn thuộc bậc 2.
- Vì vậy, `bisect_left()` là lựa chọn chính xác.

Hàm `tier_of()`:
- Nhận quãng đường theo đơn vị 0,1 km.
- Dùng `bisect_left()` để tìm bậc.
- Trả về chỉ số từ 0 đến 3.
- Không sử dụng `if`, `for`, `while`.

## 4. Cước lũy tiến: giải thuật, chạy tay 12.5 km

### Bảng giá xe 4 chỗ

| Bậc | Khoảng quãng đường | Đơn giá |
|---|---|---:|
| 1 | Đến 1.0 km | 12.000đ/km |
| 2 | Trên 1.0 đến 10.0 km | 15.800đ/km |
| 3 | Trên 10.0 đến 30.0 km | 13.600đ/km |
| 4 | Trên 30.0 km | 11.000đ/km |

### Giải thuật

1. Kiểm tra loại xe.
2. Lấy danh sách đơn giá tương ứng.
3. Xác định phần quãng đường nằm trong từng bậc.
4. Nhân phần quãng đường với đơn giá của bậc đó.
5. Cộng thành tiền của tất cả các bậc.
6. Trả về tổng cước.

### Chạy tay với quãng đường 12.5 km

Chuyển đổi:

`12.5 km = 125 đơn vị 0,1 km`

Tính từng phần:

| Bậc | Quãng đường tính tiền | Đơn giá | Thành tiền |
|---|---:|---:|---:|
| 1 | 1.0 km | 12.000đ/km | 12.000đ |
| 2 | 9.0 km | 15.800đ/km | 142.200đ |
| 3 | 2.5 km | 13.600đ/km | 34.000đ |
| 4 | 0 km | 11.000đ/km | 0đ |
| **Tổng** | **12.5 km** | | **188.200đ** |

Kết quả:

`12.5 km | bậc 3 | 188.200đ`

### Công thức tính

Thành tiền từng bậc:

`Số đơn vị 0,1 km × Đơn giá / 10`

Tổng cước:

`Tổng tiền = Tổng thành tiền của tất cả các bậc`

### Vì sao dùng số nguyên theo đơn vị 0,1 km?

- Tránh sai số khi tính toán bằng số thực.
- Quãng đường có tối đa một chữ số thập phân nên có thể biểu diễn chính xác bằng số nguyên.
- Ví dụ: 12.5 km được lưu thành 125.
- Khi tính tiền, chia cho 10 để đổi về đơn vị km.

## 5. Thêm bậc mới; Big-O

### Khi thêm một bậc cước mới

Cần cập nhật:

1. Thêm ngưỡng mới vào danh sách `LIMITS`, đảm bảo thứ tự tăng dần.
2. Thêm đơn giá tương ứng vào danh sách của từng loại xe trong `RATES`.
3. Cập nhật số bậc trong hàm `fare()`.
4. Cập nhật bảng cước và các trường hợp kiểm thử tương ứng.

Đảm bảo số lượng đơn giá luôn bằng số ngưỡng cộng 1.

### Độ phức tạp thuật toán

Gọi:
- `B` là số bậc cước.
- `N` là số chuyến cần tính.

| Hàm | Độ phức tạp thời gian | Giải thích |
|---|---|---|
| `check_car()` | O(1) trung bình | Kiểm tra loại xe trong từ điển |
| `parse_km()` | O(L) | L là độ dài chuỗi đầu vào |
| `tier_of()` | O(log B) | Tìm kiếm nhị phân bằng `bisect_left` |
| `fare()` | O(B) | Duyệt qua các bậc để tính cước |
| `many_trips()` | O(N × B) | Xử lý từng chuyến và tính cước theo các bậc |

Với 4 bậc cố định:
- `fare()` có độ phức tạp O(1).
- `many_trips()` có độ phức tạp O(N).

Độ phức tạp bộ nhớ của `many_trips()` là O(N) do lưu kết quả của các chuyến.

### Kết luận

Chương trình sử dụng tìm kiếm nhị phân `bisect_left()` để xác định bậc cước và tính tiền theo phương pháp lũy tiến. Quãng đường được lưu bằng số nguyên theo đơn vị 0,1 km để đảm bảo độ chính xác. Chương trình hỗ trợ tính một chuyến hoặc nhiều chuyến, kiểm tra dữ liệu đầu vào và xử lý lỗi theo đúng yêu cầu.