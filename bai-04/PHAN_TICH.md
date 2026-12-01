# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

Lệnh prices.sort(reverse=True) làm thay đổi thứ tự
Cách sửa:
ranked = sorted(prices, reverse=True)
return ranked[:k]
Bộ nhớ phụ sau khi sửa: O(n) vì sorted() tạo danh sách mới

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

sort() sắp xếp trực tiếp danh sách gốc và trả về none nên ranked nhận giá trị none
Khi thực hiện ranked[:k] sẽ gây lỗi vì không thể cắt giá trị None

## 3. Bản sao trong average_price

Lệnh copy = prices[:] tạo một danh sách mới chứa toàn bộ phần tử nên với 100.000 sản phẩm sẽ tạo thêm 100.000 phần tử
Hàm không cần bản sao vì có thể duyệt trực tiếp danh sách prices
Trước khi sửa: O(n)
Sau khi sửa: O(1)

## 4. ZeroDivisionError và cách sửa

average_price gây lỗi ZeroDivisionError vì chia tổng cho số phần tử bằng 0
Cách sửa: Kiểm tra danh sách rỗng trước khi tính trung bình. Nếu danh sách rỗng thì trả về None
if len(prices) == 0:
return None

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

discounted = prices không tạo list mới vì 2 biến cùng tham chiếu đến một danh sách
Lệnh: discounted[i] = discounted[i] \* (100 - percent) // 100
làm thay đổi trực tiếp giá niêm yết trong danh sách prices

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

def cheapest_after_discount(prices, percent):
if len(prices) == 0:
return None
cheapest = min(prices)
return cheapest \* (100 - percent) // 100

## 7. Bảng độ phức tạp sau khi sửa

| Hàm                       | Thời gian   | Bộ nhớ phụ |
| ------------------------- | ----------- | ---------- |
| `top_prices`              | O( n log n) | O(n)       |
| `average_price`           | O(n)        | O(1)       |
| `cheapest_after_discount` | O(n)        | O(1)       |
