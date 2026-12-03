# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

Xét list `["A", "B", "C", "D", "E", "F"]`, chỉ số từ 0 đến 5.
Chỉ đếm các tham chiếu có sẵn phải dời vị trí; không tính việc ghi phần tử mới,
thu hồi bộ nhớ hoặc thay đổi dung lượng vùng cấp phát của list.

```text
pop(0):
  B: 1 → 0; C: 2 → 1; D: 3 → 2; E: 4 → 3; F: 5 → 4
  [A, B, C, D, E, F] → [B, C, D, E, F]

pop(5):
  Không có tham chiếu phía sau vị trí 5 phải dời.
  [A, B, C, D, E, F] → [A, B, C, D, E]

insert(0, x):
  F: 5 → 6; E: 4 → 5; D: 3 → 4; C: 2 → 3; B: 1 → 2; A: 0 → 1
  [A, B, C, D, E, F] → [x, A, B, C, D, E, F]

insert(6, x):
  Không dời tham chiếu cũ, chỉ ghi x vào cuối.
  [A, B, C, D, E, F] → [A, B, C, D, E, F, x]
```

| Thao tác | Tham chiếu phải dịch | Số lượng đúng | Mã cũ |
|---|---|---:|---:|
| `pop(0)` | B, C, D, E, F dồn trái | 5 | 6 |
| `pop(5)` | Không có | 0 | 1 |
| `insert(0, x)` | A, B, C, D, E, F dời phải | 6 | 5 |
| `insert(6, x)` | Không có | 0 | -1 |

Với chỉ số đã chuẩn hóa, `pop(i)` dịch `n - i - 1` tham chiếu;
`insert(i, x)` dịch `n - i` tham chiếu. Hai công thức cũ sai lệch một đơn vị.
`append` và `pop_end` không dịch tham chiếu nên trả 0.

## 2. pop(-1)

Mã cũ giữ nguyên chỉ số âm và tính `6 - (-1) = 7`.
Chỉ số âm hợp lệ cần cộng độ dài: `-1 + 6 = 5`.
Kết quả đúng là `6 - 5 - 1 = 0` vì đang lấy phần tử cuối.

Trước khi đổi chỉ số, kiểm tra `-n <= i < n`; nếu sai, giữ nguyên thông báo
`ValueError("chỉ số không hợp lệ")`. Với list rỗng không có chỉ số pop hợp lệ.

## 3. insert(99, x)

Mã cũ đã kẹp 99 về `n = 6`, nhưng dùng công thức `n - i - 1`, nên trả
`6 - 6 - 1 = -1`. Công thức đúng là `n - i`, cho kết quả 0.

Quy tắc chuẩn hóa giống `list.insert`:

1. Nếu `i < 0`, cộng `n` vào `i`.
2. Kẹp chỉ số sau chuyển đổi vào đoạn `[0, n]`.
3. Trả `n - i`.

Ví dụ `insert(-2, x)`: `i = -2 + 6 = 4`, dịch `6 - 4 = 2` tham chiếu.
Với `insert(-99, x)`, sau cộng n vẫn âm nên kẹp về 0, dịch cả 6 tham chiếu.

## 4. queue_cost: vì sao gần gấp đôi; công thức đóng

Mã cũ nhân k với cùng chi phí trên hàng dài n, bỏ qua việc hàng ngắn đi
sau mỗi lần lấy. Hàm `shift_cost` cũ còn đếm thừa một tham chiếu mỗi lần pop.

Đặt `m = min(n, max(k, 0))` là số người thực sự phục vụ, giả thiết n là
số nguyên không âm. k lớn hơn n chỉ phục vụ n người; k không dương phục vụ 0.

```text
S = (n - 1) + (n - 2) + ... + (n - m)
  = m × (2n - m - 1) / 2

Khi k = n:
S = (n - 1) + (n - 2) + ... + 0 = n(n - 1) / 2
```

Mã cũ khi `k = n` trả `n²`; tỉ lệ so với kết quả đúng là
`2n / (n - 1)` với n > 1, tiến gần 2 khi n lớn.
Với 200.000 người: cũ là 40.000.000.000; đúng là 19.999.900.000.
Với n = 5, k = 3: đúng là `4 + 3 + 2 = 9`.

Tích `m × (2n - m - 1)` luôn chẵn nên dùng `// 2` để giữ kết quả số nguyên
chính xác, không chuyển sang số thực. Cả hai hàm ước lượng sau sửa có thời gian
O(1), bộ nhớ phụ O(1) theo mô hình phép toán số nguyên của bài.

## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()

| Cách phục vụ toàn bộ | Chi phí dịch hoặc dời tham chiếu | Thời gian | Bộ nhớ phụ |
|---|---|---|---|
| Lặp `pop(0)` | 19.999.900.000 lượt dịch | O(n²) | O(1) |
| `reverse()` tại chỗ một lần, rồi lặp `pop()` | Đảo 100.000 cặp, tức dời 200.000 tham chiếu sang vị trí đối xứng; các lần pop cuối dịch 0 | O(n) | O(1) |

Sau khi đảo, người ở đầu hàng ban đầu nằm ở cuối, nên lấy cuối vẫn phục vụ
đúng thứ tự ban đầu. Hai con số trên đếm việc dời tham chiếu trong list;
đảo list không phải là thao tác dồn phần tử như pop đầu. Nếu đếm cả phép gán
vào biến tạm khi hoán đổi thủ công thì có 300.000 phép gán, đây là cách đếm khác.

## 6. Bộ dữ liệu thử

Các giá trị mong đợi dưới đây được tính từ công thức trước khi chạy.

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| List rỗng: `shift_cost("insert", 0, -99)`; `queue_cost(0, 3)`; `shift_cost("pop", 0, 0)` | `0`; `0`; `ValueError("chỉ số không hợp lệ")` | Đúng: `0`; `0`; đúng loại lỗi và thông báo |
| Chỉ số `-n`: `shift_cost("pop", 6, -6)`; `shift_cost("insert", 6, -6)` | `5`; `6` | Đúng: `5`; `6` |
| Insert rất âm: `shift_cost("insert", 6, -99)` | `6` | Đúng: `6` |
| k lớn hơn n: `queue_cost(5, 99)` | `10` | Đúng: `10` |

Kết quả chạy trên Python 3.9.6: `python3 chi_phi.py` in đúng cả 7 dòng yêu cầu;
`python3 -m pytest -q` báo `4 passed in 0.02s`. Giữ nguyên bộ test chính thức.
Đã đối chiếu thêm 7.956 trường hợp với thao tác trên list thật và mô phỏng
hàng chờ, gồm n từ 0 đến 50, các chỉ số âm/dương hợp lệ và ngoài khoảng,
k âm, bằng 0, trong khoảng và lớn hơn n; tất cả đều đúng.
