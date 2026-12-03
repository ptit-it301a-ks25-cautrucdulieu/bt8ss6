# Bài 8 — Ước lượng chi phí thao tác trên hàng đơn GrabFood

Sửa cách chuẩn hóa chỉ số và công thức đếm tham chiếu dịch trong `shift_cost`;
tính `queue_cost` bằng tổng cấp số cộng, có giới hạn số người được phục vụ.

## Chạy chương trình

Yêu cầu Python 3 và pytest để kiểm thử. Chạy trong thư mục bài:

```sh
python3 chi_phi.py
python3 -m pytest -q
```

Nếu chưa có pytest: `python3 -m pip install pytest`.

```text
pop(0) trên 6 phần tử: 5
pop(-1) trên 6 phần tử: 0
insert(2, x) trên 6 phần tử: 4
insert(-2, x) trên 6 phần tử: 2
insert(99, x) trên 6 phần tử: 0
Phục vụ 3 người đầu hàng 5 người: 9
Phục vụ hết hàng 200.000 người: 19999900000
```

`PHAN_TICH.md` trình bày lỗi, sơ đồ dịch tham chiếu và dữ liệu biên.
`test_chi_phi.py` là bộ 4 kiểm thử giữ nguyên từ
[thư mục khởi đầu của đề](https://github.com/cuongtm191221/it301-bai-tap-ve-nha/tree/main/session-05-mang-va-danh-sach-dong/bai-08).
