# Phân tích lỗi: tra mọi đơn của một khách

## 1. Chạy tay insert_position(keys, "KH03"), mã hiện tại

Dữ liệu:

```python
keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]
```

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 6 | 3 | KH03 | 7 | Bằng target, return mid = 3 |

- Kết quả mã hiện tại: 3.
- Kết quả đúng: 1.

Vị trí chèn phải là chỉ số nhỏ nhất có phần tử lớn hơn hoặc bằng target.

## 2. Lỗi làm thiếu đơn

Dòng gây lỗi:

```python
if keys[mid] == target:
    return mid
```

Hàm dừng ngay khi gặp một mã khách bằng target, không tiếp tục tìm về bên trái để xác định vị trí đầu tiên.

Lỗi này trái với bước B3 của thuật toán vị trí chèn. Khi keys[mid] >= target, phải ghi ket_qua = mid rồi tiếp tục tìm bên trái bằng cách cập nhật hi = mid - 1.

Khách KH03 có ba đơn liên tiếp. Hàm trả về vị trí 3 nên chỉ lấy được đơn GH10088, bỏ sót GH10047 và GH10052.

Khách KH01 vẫn đúng vì chỉ có một đơn. Vị trí tìm thấy cũng chính là vị trí đầu tiên của khách.

## 3. Chạy tay orders_of(orders, "KH07"), mã hiện tại

Dữ liệu:

```python
keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]
```

Hàm insert_position() của mã hiện tại trả về i = 6 khi tìm KH07.

| Lần | i | keys[i] | Quyết định |
|---|---:|---|---|
| 1 | 6 | KH07 | Bằng KH07, thêm GH10194, tăng i lên 7 |
| 2 | 7 | Không tồn tại | Truy cập keys[7], gây IndexError |

## 4. Lỗi IndexError và điều kiện while đúng

Điều kiện cũ:

```python
while keys[i] == customer:
```

Điều kiện đúng:

```python
while i < len(keys) and keys[i] == customer:
```

Sau khi duyệt đến phần tử cuối cùng, i tăng lên bằng len(keys). Nếu tiếp tục đọc keys[i], chương trình truy cập vượt phạm vi list.

Lỗi thường xảy ra với khách có đơn ở cuối list vì sau khi lấy đơn cuối cùng, vòng lặp tiếp tục kiểm tra phần tử kế tiếp không tồn tại.

Thứ tự hai vế rất quan trọng:

- i < len(keys) kiểm tra chỉ số còn hợp lệ.
- keys[i] == customer kiểm tra mã khách.

Python sử dụng đánh giá ngắn mạch với and. Nếu vế đầu sai, vế sau không được thực hiện nên không phát sinh IndexError.

## 5. Chạy tay bản đã sửa

Bản sửa của insert_position():

```python
if keys[mid] >= target:
    ket_qua = mid
    hi = mid - 1
else:
    lo = mid + 1
```

Chạy với target = "KH03":

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 6 | 3 | KH03 | 3 | Ghi ket_qua = 3, hi = 2 |
| 2 | 0 | 2 | 1 | KH03 | 1 | Ghi ket_qua = 1, hi = 0 |
| 3 | 0 | 0 | 0 | KH01 | 1 | KH01 < KH03, lo = 1 |

Kết thúc khi lo = 1, hi = 0.

Kết quả trả về là 1, đúng với vị trí đầu tiên của nhóm KH03.

## 6. Số bước của orders_of

Gọi:
- n là tổng số đơn hàng.
- k là số đơn của khách cần tìm.

| Công việc | Độ phức tạp |
|---|---|
| Tạo list keys | O(n) |
| Tìm vị trí đầu tiên bằng tìm kiếm nhị phân | O(log n) |
| Đi sang phải lấy k đơn | O(k) |

Tổng thời gian:

O(n + log n + k) = O(n + k) = O(n).

Nếu list keys đã được tạo sẵn và không tính bước tạo list, thời gian tìm kiếm và lấy đơn là O(log n + k).

So với duyệt toàn bộ list O(n), cách này tìm nhanh vị trí bắt đầu và chỉ duyệt các đơn thuộc khách cần tra. Tuy nhiên, việc tạo keys mới mỗi lần gọi vẫn tốn O(n).

## 7. Đếm số đơn bằng hai lần tìm nhị phân

Có thể sử dụng hai lần tìm kiếm nhị phân:

- lower_bound: tìm vị trí đầu tiên có keys[i] >= customer.
- upper_bound: tìm vị trí đầu tiên có keys[i] > customer.

Công thức:

Số đơn = upper_bound - lower_bound.

Ví dụ với KH03:
- lower_bound = 1.
- upper_bound = 4.
- Số đơn = 4 - 1 = 3.

Hai lần tìm kiếm đều có độ phức tạp O(log n), không cần duyệt từng đơn để đếm.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng [], tìm KH03 | [] | [] |
| [("KH03", "GH01")], tìm KH01 | [] | [] |
| [("KH03", "GH01")], tìm KH07 | [] | [] |
| KH03 có ba đơn ở giữa list | ['GH10047', 'GH10052', 'GH10088'] | ['GH10047', 'GH10052', 'GH10088'] |
| KH07 có hai đơn ở cuối list | ['GH10160', 'GH10194'] | ['GH10160', 'GH10194'] |

Kết quả chạy chương trình với dữ liệu đề bài:

```text
KH03 -> ['GH10047', 'GH10052', 'GH10088']
KH01 -> ['GH10021']
KH04 -> []
KH07 -> ['GH10160', 'GH10194']
```

## Kết luận

Bài có hai lỗi chính: tìm kiếm nhị phân chưa tìm vị trí đầu tiên của nhóm mã khách trùng nhau và vòng lặp chưa kiểm tra giới hạn chỉ số.

Sau khi sửa hai lỗi, chương trình trả về đầy đủ đơn hàng và không còn lỗi IndexError.