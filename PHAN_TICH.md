# Phân tích lỗi: phát hiện đơn đặt trùng

## 1. Phân tích các cặp (i, j) cho kết quả trùng

Với 5 đơn hàng, chỉ số được đánh từ 0 đến 4.

| Chỉ số | Mã đơn | Người mua | Sản phẩm |
| ------ | ------ | --------- | -------- |
| 0      | DH3001 | an.nguyen | SP01     |
| 1      | DH3002 | binh.tran | SP02     |
| 2      | DH3003 | an.nguyen | SP01     |
| 3      | DH3004 | chi.le    | SP03     |
| 4      | DH3005 | binh.tran | SP02     |

Các cặp cho kết quả trùng theo đoạn code được cung cấp:

| (i, j) | Hai đơn hàng    | Nhận xét                 |
| ------ | --------------- | ------------------------ |
| (0, 0) | DH3001 – DH3001 | Sai: đơn so với chính nó |
| (0, 2) | DH3001 – DH3003 | Trùng hợp lệ             |
| (1, 1) | DH3002 – DH3002 | Sai: đơn so với chính nó |
| (2, 0) | DH3003 – DH3001 | Đếm trùng cặp (0, 2)     |
| (2, 2) | DH3003 – DH3003 | Sai: đơn so với chính nó |
| (3, 3) | DH3004 – DH3004 | Sai: đơn so với chính nó |

**Kết luận:**

- Có 4 lần so sánh đơn hàng với chính nó.
- Có 2 lần đếm cùng một cặp theo hai chiều.
- Cặp DH3002 – DH3005 bị bỏ sót.
- Chỉ có 2 cặp trùng hợp lệ.

Lưu ý: Bảng trên áp dụng cho đúng đoạn code có cả hai vòng lặp `range(n - 1)`. Nếu vòng trong thực tế là `range(n)` như kết quả Console được mô tả thì sẽ có thêm cặp `(1, 4)` được ghi nhận, tổng cộng 7 kết quả trùng.

## 2. Giá trị j bị bỏ sót và ví dụ

Với đoạn code:
```python
for j in range(n - 1):
```
Khi `n = 5`, biến `j` chỉ nhận các giá trị:

```python
0, 1, 2, 3
```
Giá trị bị bỏ sót là **j = 4**.

Ví dụ:

- DH3002 có người mua `binh.tran`, sản phẩm `SP02`.
- DH3005 có người mua `binh.tran`, sản phẩm `SP02`.

Hai đơn hàng này trùng nhau nhưng không được kiểm tra do `j = 4` không xuất hiện trong vòng lặp.

Ngoài ra, vòng lặp ngoài cũng không chạy với `i = 4`.

## 3. Phạm vi đúng của vòng trong

Cần sửa vòng lặp thành:

```python
for i in range(n - 1):
    for j in range(i + 1, n):
```
Giải thích:

- `j = i + 1`: Không so sánh một đơn hàng với chính nó.
- Không so sánh lại cặp đã kiểm tra theo chiều ngược lại.
- `range(i + 1, n)`: Đảm bảo kiểm tra đến phần tử cuối cùng.
- Mỗi cặp đơn hàng chỉ được so sánh đúng một lần.

## 4. Số lượt vòng trong khi n = 5 sau khi sửa

Với code:

```python
for i in range(n - 1):
    for j in range(i + 1, n):
```
Bảng thống kê:

| i   | Các giá trị j | Số lượt |
| --- | ------------- | ------: |
| 0   | 1, 2, 3, 4    |       4 |
| 1   | 2, 3, 4       |       3 |
| 2   | 3, 4          |       2 |
| 3   | 4             |       1 |
| 4   | Không chạy    |       0 |

Tổng số lượt:
4 + 3 + 2 + 1 = 10

Theo công thức:
T(n) = n(n-1)/2

Với n = 5:

T(5) = 5(5-1)/2
= 20/2 = 10

**Kết luận:** Thuật toán sau khi sửa thực hiện đúng 10 lần so sánh.

## 5. Vì sao độ phức tạp là O(n²)?

Thuật toán sử dụng hai vòng lặp lồng nhau:

- Vòng ngoài chạy theo kích thước dữ liệu n.
- Vòng trong cũng chạy theo kích thước dữ liệu n.

Tổng số lần so sánh:
T(n) = (n-1)+(n-2)+...+1
Rút gọn:
T(n) = n(n-1)/2

Khai triển:
T(n) = (n^2-n)/2

Theo quy tắc Big-O, bỏ qua hệ số và số hạng bậc thấp:
O(n^2)

Mặc dù số lần so sánh giảm gần một nửa so với việc kiểm tra mọi cặp có thứ tự, Big-O vẫn không thay đổi vì hệ số không ảnh hưởng đến bậc tăng trưởng.

Do đó, độ phức tạp thời gian chính xác là **O(n²), không phải O(n)**.

## 6. Tỉ lệ tăng khi n tăng 10 lần

Sau khi sửa, số lần so sánh là:

| Số đơn hàng | Số lần so sánh |
| ----------: | -------------: |
|         100 |          4.950 |
|       1.000 |        499.500 |

Tỉ lệ tăng:

499500/4950 ~~ 100.91

Như vậy, khi số đơn hàng tăng 10 lần, số lần so sánh tăng khoảng 100 lần.

**Kết luận:** Kết quả phù hợp với phản ánh của nhóm hạ tầng rằng thời gian chạy tăng khoảng 100 lần khi dữ liệu tăng 10 lần. Đây là đặc trưng của thuật toán O(n²).

## 7. Ước lượng số lần so sánh với 100.000 đơn hàng

Áp dụng công thức:
T(n) = n(n-1)/2

Thay n = 100.000:

T(100000) =(100000 \* 99999)/2=4.999.950.000
Vậy với 100.000 đơn hàng, thuật toán cần thực hiện **4.999.950.000 lần so sánh**.
Đây là số lượng phép so sánh rất lớn, có thể làm ảnh hưởng đáng kể đến thời gian xử lý báo cáo trong những ngày có lượng đơn hàng cao.

---

# TỔNG KẾT

| Nội dung                       | Kết quả           |
| ------------------------------ | ----------------- |
| Giá trị j bị bỏ sót            | j = 4             |
| Phạm vi vòng trong đúng        | `range(i + 1, n)` |
| Số lần so sánh với 5 đơn       | 10                |
| Số lần so sánh với 100 đơn     | 4.950             |
| Số lần so sánh với 1.000 đơn   | 499.500           |
| Số lần so sánh với 100.000 đơn | 4.999.950.000     |
| Độ phức tạp thời gian          | O(n²)             |

**Kết luận chung:**

Nguyên nhân khiến chương trình báo cáo sai là do phạm vi vòng lặp chưa chính xác, dẫn đến việc so sánh một đơn hàng với chính nó, đếm trùng các cặp và bỏ sót đơn hàng cuối cùng.
Sau khi sửa vòng lặp trong thành `range(i + 1, n)`, chương trình đảm bảo mỗi cặp đơn hàng được kiểm tra đúng một lần, không bỏ sót dữ liệu và cho kết quả chính xác.
