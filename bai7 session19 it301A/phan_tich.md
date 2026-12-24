
# PHÂN TÍCH BÀI 7 – LỖI Ô CHUYẾN RẺ NHẤT FUTA

## 1. Phân tích lỗi Merge Sort

Danh sách ban đầu:

- A = FT101 (05:30, 250)
- B = FT108 (06:30, 290)
- C = FT102 (07:00, 310)
- D = FT103 (09:15, 250)
- E = FT110 (10:00, 275)
- F = FT105 (13:00, 290)

Cây chia:

```text
[A, B, C, D, E, F]
          |
     /         \
 [A, B, C]   [D, E, F]
     |           |
  /     \      /     \
[A]   [B,C]  [D]    [E,F]
       |              |
     [B,C]          [E,F]
```

Các lần trộn theo mã hiện tại:

- Trộn B và C: [B(290), C(310)]
- Trộn A với [B, C]: [A(250), B(290), C(310)]
- Trộn E và F: [E(275), F(290)]
- Trộn D với [E, F]: [D(250), E(275), F(290)]
- Trộn hai nửa cuối cùng:
  [D(250), A(250), E(275), F(290), B(290), C(310)]

Kết quả hiện tại:

FT103, FT101, FT110, FT105, FT108, FT102.

## 2. Thời điểm FT103 đứng trước FT101

FT103 bị đưa lên trước FT101 ở lần trộn cuối cùng.

Khi đó:
- Bên trái có FT101 với giá 250.
- Bên phải có FT103 với giá 250.

Code cũ sử dụng:

```python
if key(left[i]) < key(right[j]):
```

Vì 250 < 250 là False nên chương trình lấy phần tử bên phải là FT103 trước.

Cần đổi thành:

```python
if key(left[i]) <= key(right[j]):
```

Khi hai giá bằng nhau, chương trình lấy phần tử bên trái trước.

## 3. Tính ổn định của Merge Sort

Tính ổn định là tính chất giữ nguyên thứ tự ban đầu của các phần tử có khóa bằng nhau sau khi sắp xếp.

Trong bài này, danh sách ban đầu đã được xếp theo giờ khởi hành. Vì vậy, khi hai chuyến có cùng giá, chuyến xuất hiện trước trong danh sách phải được giữ trước.

Tính ổn định cần được đảm bảo tại bước trộn, ngay trong phép so sánh hai phần tử đầu của hai nửa.

Sử dụng <= giúp phần tử bên trái được lấy trước khi hai khóa bằng nhau.

## 4. Vì sao lỗi không xuất hiện khi mọi chuyến khác giá?

Nếu mọi chuyến có giá khác nhau thì không có hai khóa bằng nhau.

Do đó, phép so sánh < vẫn chọn đúng phần tử có giá nhỏ hơn. Lỗi chỉ xuất hiện khi có ít nhất hai chuyến cùng giá.

## 5. Lỗi khi k <= 0

Với k = -1:

```python
ranked[:-1]
```

Kết quả là danh sách gồm tất cả phần tử trừ phần tử cuối.

Với k = 0:

```python
ranked[:0]
```

Kết quả là danh sách rỗng.

Để cả k = 0 và k âm đều trả về danh sách rỗng, cần kiểm tra k trước khi cắt list:

```python
if k <= 0:
    return []
```

## 6. So sánh với sorted()

Nếu dùng:

```python
sorted(trips, key=lambda t: t[1])
```

Kết quả vẫn giữ thứ tự ban đầu của các chuyến có cùng giá vì sorted() của Python là thuật toán sắp xếp ổn định.

Tuy nhiên, đề bài yêu cầu tự cài đặt Merge Sort nên không sử dụng sorted() trong chương trình chính.

## 7. Độ phức tạp

Gọi n là số chuyến xe.

- merge_sort_by có độ phức tạp thời gian O(n log n).
- cheapest gọi merge_sort_by nên có độ phức tạp thời gian O(n log n).
- Bộ nhớ phụ là O(n) để lưu các danh sách con và kết quả trộn, ngoài ra có ngăn xếp đệ quy O(log n).
- Danh sách mã kết quả có tối đa min(k, n) phần tử.

Khi k rất nhỏ và n lớn, có thể dùng min-heap kích thước k để chỉ giữ lại k chuyến có giá thấp nhất. Cách này có thể giảm thời gian xuống O(n log k) và bộ nhớ xuống O(k).

## 8. Các bộ dữ liệu kiểm thử bổ sung

### Trường hợp 1: k = 0

Dữ liệu:

```python
trips = [
    ("05:30", 250, "FT101"),
    ("06:30", 290, "FT108")
]
k = 0
```

Kết quả mong đợi:

```python
[]
```

### Trường hợp 2: k lớn hơn số chuyến

Dữ liệu:

```python
trips = [
    ("05:30", 250, "FT101"),
    ("06:30", 290, "FT108")
]
k = 5
```

Kết quả mong đợi:

```python
["FT101", "FT108"]
```

### Trường hợp 3: Danh sách rỗng

Dữ liệu:

```python
trips = []
k = 3
```

Kết quả mong đợi:

```python
[]
```

### Trường hợp 4: Ba chuyến cùng giá

Dữ liệu:

```python
trips = [
    ("09:15", 250, "FT103"),
    ("05:30", 250, "FT101"),
    ("07:00", 250, "FT102")
]
k = 3
```

Kết quả mong đợi:

```python
["FT103", "FT101", "FT102"]
```

Lưu ý: Bộ dữ liệu kiểm thử này phải tuân theo điều kiện danh sách ban đầu đã được xếp theo giờ. Vì vậy, thứ tự đúng của dữ liệu cần là:

```python
trips = [
    ("05:30", 250, "FT101"),
    ("07:00", 250, "FT102"),
    ("09:15", 250, "FT103")
]
```

Kết quả mong đợi:

```python
["FT101", "FT102", "FT103"]
```

## 9. Kết quả chạy kiểm thử

Sau khi sửa chương trình, chạy:

```powershell
python chuyen_re_nhat.py
pytest -q
```

Kết quả thực tế:

```text
Ba chuyến rẻ nhất: ['FT101', 'FT103', 'FT110']
Hai chuyến rẻ nhất: ['FT101', 'FT103']
Khách nhập -1: []
Khách nhập 10: 6 chuyến

.....                                                                    [100%]
5 passed
```

Kết luận: Đã sửa lỗi tính ổn định trong Merge Sort và xử lý đúng trường hợp k không dương. Chương trình không thay đổi danh sách đầu vào và đáp ứng các yêu cầu của đề bài.
