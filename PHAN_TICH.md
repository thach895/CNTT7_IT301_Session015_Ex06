
# PHÂN TÍCH - MÃ KHUYẾN MÃI XANH SM

## 1. Phân tích lỗi của chương trình hiện tại

### 1.1. Chạy chương trình ba lần

Chạy lệnh:

```bash
python ma_khuyen_mai.py
```

Thực hiện ba lần chạy độc lập.

Kết quả có thể khác nhau về thứ tự các mã được in ra.

**Nguyên nhân:**

Trong Python, hàm `hash()` được sử dụng để tạo giá trị băm cho chuỗi.

Giá trị băm của chuỗi thường được ngẫu nhiên hóa giữa các tiến trình Python khác nhau bằng cơ chế hash randomization.

Set sử dụng giá trị băm để lưu trữ và quản lý phần tử. Vì vậy, thứ tự duyệt set không được đảm bảo.

Đoạn code gây lỗi:

```python
return list(set(code.strip() for code in codes))
```

Có hai vấn đề:

- Chuyển list sang set làm mất thứ tự xuất hiện ban đầu.
- Không chuẩn hóa chữ hoa nên các mã khác nhau về hoa thường vẫn được xem là hai phần tử khác nhau.

**Kết luận:**

Không nên dùng `list(set(...))` khi yêu cầu nghiệp vụ cần giữ thứ tự xuất hiện lần đầu.

Lưu ý: Thứ tự set không được đảm bảo ổn định giữa các lần chạy. Không có nghĩa là cứ chạy ba lần thì chắc chắn cả ba kết quả đều khác nhau.

---

## 2. Chạy tay clean_codes hiện tại

Dữ liệu đầu vào:

```python
batch = [
    "XANH50",
    " xanhtet ",
    "GIAM20",
    "",
    "XANH50",
    "Giam20 ",
    "SANBAY",
    "   "
]
```

Code hiện tại:

```python
return list(set(code.strip() for code in codes))
```

Quá trình xử lý:

| Mã đầu vào | Sau strip() | Kết quả |
|---|---|---|
| XANH50 | XANH50 | Giữ |
| xanhtet | xanhtet | Giữ |
| GIAM20 | GIAM20 | Giữ |
| Rỗng | Rỗng | Giữ |
| XANH50 | XANH50 | Bị loại trùng |
| Giam20 | Giam20 | Giữ |
| SANBAY | SANBAY | Giữ |
| Khoảng trắng | Rỗng | Bị loại trùng |

Tập hợp kết quả có 6 phần tử:

```python
{
    "XANH50",
    "xanhtet",
    "GIAM20",
    "",
    "Giam20",
    "SANBAY"
}
```

Các lỗi còn tồn tại:

1. Mã rỗng vẫn được giữ lại.
2. Mã viết thường chưa được chuyển thành chữ in hoa.
3. GIAM20 và Giam20 bị xem là hai mã khác nhau.
4. Thứ tự xuất hiện ban đầu không được bảo đảm.

---

## 3. Thiết kế lại clean_codes

Sử dụng hai cấu trúc dữ liệu:

- `seen`: Set lưu các mã đã gặp để kiểm tra trùng nhanh.
- `result`: List lưu kết quả theo đúng thứ tự xuất hiện lần đầu.

Code đề xuất:

```python
def clean_codes(codes):
    seen = set()
    result = []

    for code in codes:
        code = code.strip().upper()

        if code and code not in seen:
            seen.add(code)
            result.append(code)

    return result
```

### Chạy tay với dữ liệu ví dụ

Ban đầu:

```python
seen = set()
result = []
```

| Lần | Mã sau chuẩn hóa | seen | result |
|---|---|---|---|
| 1 | XANH50 | {XANH50} | [XANH50] |
| 2 | XANHTET | {XANH50, XANHTET} | [XANH50, XANHTET] |
| 3 | GIAM20 | {XANH50, XANHTET, GIAM20} | [XANH50, XANHTET, GIAM20] |
| 4 | Rỗng | Không đổi | Không đổi |
| 5 | XANH50 | Không đổi | Không đổi |
| 6 | GIAM20 | Không đổi | Không đổi |
| 7 | SANBAY | Thêm SANBAY | Thêm SANBAY |
| 8 | Rỗng | Không đổi | Không đổi |

Kết quả cuối cùng:

```python
seen = {
    "XANH50",
    "XANHTET",
    "GIAM20",
    "SANBAY"
}

result = [
    "XANH50",
    "XANHTET",
    "GIAM20",
    "SANBAY"
]
```

**Kết luận:**

Set giúp kiểm tra mã đã tồn tại hay chưa nhanh chóng, còn List đảm bảo thứ tự hiển thị trên ứng dụng không bị thay đổi.

---

## 4. Phân tích độ phức tạp của new_codes

### 4.1. Code hiện tại

```python
def new_codes(existing, incoming):
    old = clean_codes(existing)
    return [
        code
        for code in clean_codes(incoming)
        if code not in old
    ]
```

Trong đó:

- m: Số mã trong existing.
- n: Số mã trong incoming.

Vấn đề nằm ở câu lệnh:

```python
code not in old
```

Vì `old` là List nên Python phải duyệt lần lượt các phần tử để tìm mã.

Nếu List có m phần tử:

- Trường hợp tốt nhất: O(1).
- Trường hợp xấu nhất: O(m).
- Trường hợp trung bình: O(m).

Với n mã mới, chương trình phải kiểm tra n lần.

Độ phức tạp của phần kiểm tra:

```text
O(n × m)
```

Ngoài ra, hai lần clean_codes cũng phải duyệt dữ liệu đầu vào.

Vì vậy, độ phức tạp tổng thể trung bình là:

```text
O(m + n × m + n)
= O(n × m)
```

Khi m và n đều lớn, chương trình rất chậm.

### 4.2. Cách cải tiến

Chuyển danh sách mã cũ thành Set một lần:

```python
def new_codes(existing, incoming):
    old = set(clean_codes(existing))
    new = []

    for code in clean_codes(incoming):
        if code not in old:
            old.add(code)
            new.append(code)

    return new
```

Giải thích:

1. Làm sạch existing.
2. Chuyển mã cũ thành Set.
3. Làm sạch incoming.
4. Kiểm tra từng mã bằng Set.
5. Nếu chưa tồn tại thì thêm vào kết quả và Set.

Việc thêm mã mới vào Set cũng giúp loại bỏ những mã trùng lặp trong incoming.

Độ phức tạp:

| Công việc | Độ phức tạp trung bình |
|---|---|
| Làm sạch existing | O(m) |
| Chuyển existing thành Set | O(m) |
| Làm sạch incoming | O(n) |
| Kiểm tra và thêm mã mới | O(n) |
| Tổng cộng | O(m + n) |

**Kết luận:**

Cách mới có độ phức tạp trung bình O(m + n), nhanh hơn đáng kể so với O(n × m) của cách cũ.

---

## 5. Đo thời gian trước và sau khi sửa

Mục tiêu: so sánh tốc độ xử lý khi kích thước dữ liệu tăng lên.

Sử dụng ba mức dữ liệu:

- 5.000 mã cũ và 5.000 mã mới.
- 10.000 mã cũ và 10.000 mã mới.
- 20.000 mã cũ và 20.000 mã mới.

Một nửa mã mới bị trùng với mã cũ.

### Code benchmark

```python
import time


def benchmark():
    sizes = [5000, 10000, 20000]

    for size in sizes:
        existing = [
            f"M{i:06d}"
            for i in range(size)
        ]

        incoming = [
            f"M{i:06d}"
            for i in range(size // 2, size + size // 2)
        ]

        start = time.perf_counter()
        result = new_codes_old(existing, incoming)
        old_time = time.perf_counter() - start

        start = time.perf_counter()
        result = new_codes(existing, incoming)
        new_time = time.perf_counter() - start

        print(f"So luong: {size}")
        print(f"Truoc khi sua: {old_time:.6f} giay")
        print(f"Sau khi sua: {new_time:.6f} giay")

        print()
```

Trong đó `new_codes_old` là phiên bản cũ, được đổi tên để giữ lại phục vụ so sánh.

### Bảng ghi kết quả thực nghiệm

| Số mã mỗi bên | Trước khi sửa | Sau khi sửa | Tỷ lệ tăng tốc |
|---:|---:|---:|---:|
| 5.000 | Đo thực tế | Đo thực tế | Đo thực tế |
| 10.000 | Đo thực tế | Đo thực tế | Đo thực tế |
| 20.000 | Đo thực tế | Đo thực tế | Đo thực tế |

Không điền số liệu giả định vào bảng vì thời gian còn phụ thuộc CPU, RAM và môi trường chạy.

### Phân tích khi kích thước tăng gấp đôi

Với thuật toán cũ:

```text
O(n × m)
```

Khi cả n và m cùng tăng gấp đôi:

```text
(2n) × (2m) = 4nm
```

Thời gian lý thuyết tăng khoảng 4 lần.

Với thuật toán mới:

```text
O(n + m)
```

Khi cả n và m cùng tăng gấp đôi:

```text
2n + 2m = 2(n + m)
```

Thời gian lý thuyết tăng khoảng 2 lần.

Kết quả thực nghiệm có thể chênh lệch do chi phí khởi tạo Set, cấp phát bộ nhớ và bộ nhớ đệm.

---

## 6. Vì sao không sắp xếp kết quả của Set theo bảng chữ cái?

Có thể sử dụng sorted() để sắp xếp các mã trong Set.

Tuy nhiên, điều này không đáp ứng yêu cầu nghiệp vụ.

Ví dụ:

```python
codes = [
    "XANH50",
    "GIAM20",
    "SANBAY"
]
```

Thứ tự ban đầu:

```python
["XANH50", "GIAM20", "SANBAY"]
```

Sau khi sắp xếp:

```python
["GIAM20", "SANBAY", "XANH50"]
```

Thứ tự xuất hiện lần đầu đã bị thay đổi.

Trong hệ thống Xanh SM, thứ tự mã được dùng để hiển thị trên ứng dụng nên không thể tự ý sắp xếp lại.

**Kết luận:**

Phải dùng Set để kiểm tra trùng và List để lưu thứ tự, không dùng sorted() để thay thế.

---

## 7. Năm bộ dữ liệu kiểm thử

### Test 1: Đợt rỗng

Input:

```python
clean_codes([])
```

Kết quả mong đợi:

```python
[]
```

### Test 2: Chỉ có mã rỗng và khoảng trắng

Input:

```python
clean_codes(["", " ", "   ", "\t"])
```

Kết quả mong đợi:

```python
[]
```

### Test 3: Cùng một mã viết ba kiểu

Input:

```python
clean_codes([
    "giam20",
    " GIAM20 ",
    "Giam20"
])
```

Kết quả mong đợi:

```python
["GIAM20"]
```

Chỉ giữ lại một mã sau khi chuẩn hóa.

### Test 4: Mã mới trùng với mã cũ khác hoa thường

Input:

```python
new_codes(
    ["GIAM20", "SANBAY"],
    ["sanbay", "DEMMUA", "giam20", "MUAXUAN"]
)
```

Kết quả mong đợi:

```python
["DEMMUA", "MUAXUAN"]
```

Hai mã SANBAY và GIAM20 đã tồn tại nên không được nạp lại.

### Test 5: Đợt không có mã mới

Input:

```python
new_codes(
    ["XANH50", "GIAM20"],
    ["xanh50", "giam20", " XANH50 "]
)
```

Kết quả mong đợi:

```python
[]
```

Không có mã nào mới nên trả về List rỗng.

---

## 8. Phân tích bộ nhớ phụ

### clean_codes

Sử dụng:

- Set seen để lưu các mã đã gặp.
- List result để lưu các mã kết quả.

Nếu có n mã đầu vào và k mã duy nhất sau làm sạch:

- Set: O(k).
- List: O(k).

Tổng bộ nhớ phụ:

```text
O(k), tối đa O(n)
```

### new_codes

Sử dụng:

- Set old để lưu mã cũ và các mã mới đã gặp.
- List new để lưu kết quả.

Với m mã cũ và n mã mới:

- Set: O(m + n).
- List kết quả: O(n).

Tổng bộ nhớ phụ:

```text
O(m + n)
```

Đổi lại, chương trình giảm đáng kể thời gian kiểm tra mã trùng.

---

## 9. Kết luận

Chương trình cũ sử dụng Set trực tiếp để tạo List nên làm mất thứ tự xuất hiện ban đầu.

Ngoài ra, chương trình chưa chuẩn hóa chữ hoa và chưa loại bỏ mã rỗng.

Hàm new_codes sử dụng phép kiểm tra phần tử trong List nên có độ phức tạp O(n × m), gây chậm khi dữ liệu lớn.

Sau khi cải tiến:

1. Dùng strip() để loại bỏ khoảng trắng hai đầu.
2. Dùng upper() để chuẩn hóa mã.
3. Bỏ mã rỗng.
4. Kết hợp Set và List để loại trùng mà vẫn giữ thứ tự.
5. Dùng Set để kiểm tra mã cũ với độ phức tạp trung bình O(1).

Kết quả là clean_codes có độ phức tạp O(n), còn new_codes có độ phức tạp trung bình O(m + n).

Đây là giải pháp phù hợp để xử lý hàng chục nghìn mã khuyến mãi trong hệ thống Xanh SM.
