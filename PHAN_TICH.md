# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. brute với bộ 2

- Bộ 2: `prices = [480]`, `budget = 960`.
- Danh sách chỉ có một phần tử nên không thể chọn hai vị trí khác nhau.
- Vòng lặp trong không chạy vì `j` phải lớn hơn `i`.
- Hàm `brute()` trả về `None`, đây là kết quả đúng.

## 2. Bộ 5: hai cặp đúng

- Bộ 5: `prices = [400, 100, 500, 200]`, `budget = 600`.
- Có hai cặp đúng: `(0, 1)` và `(2, 3)`.
- Cả hai cặp đều có tổng bằng 600.
- `brute()` trả về `(0, 1)` vì tìm thấy cặp này trước.
- Không bắt buộc các thuật toán trả về cùng một cặp, chỉ cần cặp đó hợp lệ.

## 3. Ba điều kiện của một cặp hợp lệ

| Điều kiện | Kết quả sai bị loại (ví dụ) |
|---|---|
| `0 <= i` và `j < len(prices)` | Vị trí vượt ngoài phạm vi danh sách. |
| `i < j` | Ghép một phần tử với chính nó hoặc đảo ngược vị trí. |
| `prices[i] + prices[j] == budget` | Hai giá không có tổng bằng ngân sách. |

## 4. Trường hợp không có cặp

- Nếu kết quả là `None`, `is_valid()` gọi `brute()` để kiểm tra.
- Nếu `brute()` cũng trả về `None` thì kết quả hợp lệ.
- Nếu `brute()` tìm thấy một cặp nhưng hàm được kiểm tra trả về `None` thì kết quả sai vì đã bỏ sót đáp án.

## 5. adjacent_only sau khi sửa

- Hàm ban đầu chỉ xét hai phần tử đứng cạnh nhau nên bỏ sót các cặp ở vị trí xa nhau.
- Sửa bằng cách sử dụng hai vòng lặp, cho `j` chạy từ `i + 1` đến hết danh sách.
- Sau khi sửa, hàm kiểm tra tất cả các cặp và có độ phức tạp O(n²).

## 6. Hai bộ dữ liệu bổ sung

Thêm hai bộ dữ liệu:

- `([100, 200, 300], 900)`: Không có cặp nào đúng, kiểm tra khả năng trả về `None`.
- `([250, 250, 250], 500)`: Có nhiều cặp đúng, kiểm tra giá trị trùng nhau và không ghép một vị trí với chính nó.

## 7. Chi phí của bộ đối chiếu

| Thành phần | Độ phức tạp thời gian |
|---|---|
| `find_hash()` | O(n) trung bình |
| `adjacent_only()` sau sửa | O(n²) |
| `brute()` | O(n²) |
| `is_valid()` | O(n²) trong trường hợp kết quả là None |
| `cross_check()` | O(k × n²) trong trường hợp xấu nhất |

Trong đó `n` là số phần tử và `k` là số bộ dữ liệu kiểm thử. Bộ đối chiếu tốn thêm thời gian vì phải dùng `brute()` để xác minh kết quả.

## 8. Kết quả cross_check sau khi sửa

| Hàm | Các bộ sai |
|---|---|
| `find_hash` | Không có |
| `adjacent_only` | Không có |