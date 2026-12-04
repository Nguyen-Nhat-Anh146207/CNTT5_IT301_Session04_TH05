# Phân tích và thiết kế: lịch sử ví ZaloPay

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem số dư & khoản chi lớn nhất) | Không cần nhập thêm | - `Số dư: <tiền> (tính bằng <đệ quy/vòng lặp>, <n> giao dịch)`<br>- Nếu `n <= 500`: `Khoản chi lớn nhất: <mã> <tiền>` | - `n > 500` (vd `20006` hoặc `100000`): tự động chuyển sang `vòng lặp`, không gặp `RecursionError`, không gọi `largest_spend`<br>- Chưa có khoản chi nào: `Chưa có khoản chi nào.` (bằng nhau lấy khoản đứng trước) |
| 2 (Nạp hoặc chi) | `kind_text: str`, `amount_text: str` | `Đã ghi <mã>. Số dư: <tiền>` (chi đúng bằng số dư thì số dư về `0đ`) | - Sai loại: `Lỗi: Loại phải là NAP hoặc CHI`<br>- Sai tiền (`0`, `-5`, `1.5`, rỗng): `Lỗi: Số tiền phải là số nguyên dương`<br>- Chi quá số dư: `Lỗi: Số dư không đủ: còn <tiền>` |
| 3 (Nạp lịch sử dài) | Không cần nhập thêm | `Đã nạp lịch sử 20006 giao dịch.` | — |
| 4 (Đo đệ quy & vòng lặp) | Không cần nhập thêm | Bảng thời gian `n = 200, 400, 800` (ms) và `Đệ quy với 5000 giao dịch: gặp RecursionError` | `recursion_fails(5000)` bắt `RecursionError` nên chương trình không bị dừng |
| Menu | `choice: str` (`"1"`–`"5"`) | Chạy chức năng tương ứng; `"5"` in `Đã đăng xuất ví. Tạm biệt!` và thoát | Nhập ngoài `"1"`–`"5"`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

```text
KHỞI TẠO txs = make_txs()
LẶP VÔ HẠN:
    In menu chính (1..5)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    NẾU choice == "1":
        Gọi summary(txs): lấy (total, method) = balance(txs), in số dư; nếu len(txs) <= 500 gọi largest_spend(txs)
    NGƯỢC LẠI NẾU choice == "2":
        Nhập kind_text, amount_text -> gọi add_tx(txs, kind_text, amount_text) trong try/except ValueError
    NGƯỢC LẠI NẾU choice == "3":
        Nạp lịch sử dài: txs = make_txs() + make_big_txs(20000)
    NGƯỢC LẠI NẾU choice == "4":
        Gọi benchmark_menu() đo timeit với (200, 400, 800) và thử recursion_fails(5000)
    NGƯỢC LẠI NẾU choice == "5":
        In "Đã đăng xuất ví. Tạm biệt!" và thoát vòng lặp
    NGƯỢC LẠI:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Call stack của net_rec

Hình call stack với `3` giao dịch (`txs = [tx0, tx1, tx2]`, tính từ đáy lên đỉnh khi chạm cơ sở):

```text
| net_rec(txs, i=3) -> trả 0 (trường hợp cơ sở) |  <- đỉnh stack
| net_rec(txs, i=2) -> chờ kết quả i=3 rồi cộng |
| net_rec(txs, i=1) -> chờ kết quả i=2 rồi cộng |
| net_rec(txs, i=0) -> chờ kết quả i=1 rồi cộng |  <- đáy stack
```

- **Số khung trên stack cùng lúc với `n` giao dịch:** **`n + 1` khung** (từ `i = 0` đến `i = n`), nên **bộ nhớ phụ là $O(n)$**.
- **`sys.getrecursionlimit()` trên máy của bạn:** **`1000`**.
- **Vì sao `5.000` giao dịch gây `RecursionError`:** Để tính `net_rec` cho `5.000` giao dịch cần tới `5.001` khung gọi hàm chồng lên nhau cùng lúc, vượt xa giới hạn mặc định `1000` của Python nên hệ thống ném `RecursionError`.

## 4. Đệ quy và vòng lặp

Phiên bản Python, máy đo: **Python 3.12.10, Windows**

| n | Đệ quy (ms) | Vòng lặp (ms) |
|---|---|---|
| 200 | 0.087 | 0.028 |
| 400 | 0.215 | 0.057 |
| 800 | 0.402 | 0.136 |

| Tiêu chí | Đệ quy | Vòng lặp |
|---|---|---|
| Thời gian | $O(n)$, nhưng chậm hơn (~3 lần) do chi phí tạo/hủy khung hàm ở mỗi bước | $O(n)$, nhanh hơn do chỉ tăng biến cộng dồn trong một vòng lặp |
| Bộ nhớ phụ | $O(n)$ (lưu `n + 1` khung trên call stack) | $O(1)$ (chỉ dùng một biến `total`) |
| An toàn với lịch sử dài | Không an toàn: vượt ~`1000` giao dịch sẽ gặp `RecursionError` | An toàn: chạy mượt với `20.000` hay `100.000` giao dịch |

- **Vì sao không tăng giới hạn đệ quy (`sys.setrecursionlimit`):**
  1. Ngăn xếp C của hệ điều hành có kích thước hữu hạn; ép tăng giới hạn quá cao khi gặp lịch sử rất dài (vài trăm nghìn giao dịch) có thể làm **sập tiến trình (stack overflow / segfault)** thay vì báo lỗi Python.
  2. Dù tăng giới hạn, bản đệ quy vẫn tốn **$O(n)$ bộ nhớ call stack** và chạy **chậm hơn ~3 lần** so với bản vòng lặp ($O(1)$ bộ nhớ).
