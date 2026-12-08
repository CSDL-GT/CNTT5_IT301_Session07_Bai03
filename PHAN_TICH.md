# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem danh sách đơn** (`show_orders`) | Không cần nhập thêm | Từng dòng `<i>. <mã> \| <trạng thái> \| <tiền>` và dòng cuối `Tổng: <n> đơn` | Danh sách rỗng (Bẫy 3): in `Chưa có đơn nào.` |
| **2. Nhận đơn** (`add_order`) | `code`: `str` (`PC` + 4 chữ số)<br>`amount_text`: `str` (số nguyên dương) | `Đã nhận đơn <MÃ> (<tiền>).` | - Mã sai dạng (Bẫy 5): `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`<br>- Tiền không phải số nguyên dương (Bẫy 5): `Lỗi: Số tiền phải là số nguyên dương` |
| **3. Hủy đơn** (`cancel_order`) | `code`: `str` (mã đơn cần hủy) | `Đã hủy <k> đơn.` | Không có đơn mã đó đang `"MOI"` hoặc đơn đã `"HUY"` (Bẫy 5): `Lỗi: Không có đơn <MÃ> đang chờ` |
| **4.1. Bỏ đơn hủy** (`drop_cancelled`) | Chọn `1` (`str`) ở menu phụ | `Đã bỏ <k> đơn hủy. Còn <n> đơn.` | - Giữ nguyên thứ tự các đơn `"MOI"` còn lại (Bẫy 1)<br>- Danh sách rỗng / 1 đơn: `Đã bỏ 0 đơn hủy. Còn <n> đơn.` (Bẫy 3)<br>- 200.000 đơn bỏ 100.000 đơn hủy xong `< 2s` (Bẫy 4) |
| **4.2. Gộp đơn trùng liền nhau** (`merge_duplicates`) | Chọn `2` (`str`) ở menu phụ | `Đã gộp <k> đơn trùng. Còn <n> đơn.` | - Đơn trùng nhưng không liền nhau như `A, B, A`: `Đã gộp 0 đơn trùng. Còn 3 đơn.` (Bẫy 2)<br>- Danh sách rỗng / 1 đơn: `Đã gộp 0 đơn trùng. Còn <n> đơn.` (Bẫy 3) |
| **4.3. Đảo thứ tự** (`reverse_in_place`) | Chọn `3` (`str`) ở menu phụ | `Đã đảo thứ tự danh sách.` | Danh sách rỗng / 1 đơn giữ nguyên, vẫn in `Đã đảo thứ tự danh sách.` (Bẫy 3) |
| **Menu phụ & Menu chính sai / Thoát** | Lựa chọn menu (`str`) | Nhập `5` ở menu chính: thoát chương trình | - Nhập sai ở menu phụ (Bẫy 5): `Lựa chọn không hợp lệ.`<br>- Nhập sai ở menu chính (Bẫy 5): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
BẮT ĐẦU
  orders <- make_orders()
  LẶP VÔ HẠN:
    show_menu()
    choice <- input("Chọn chức năng (1-5): ").strip()

    NẾU choice == "1":
      show_orders(orders)
        - Nếu len(orders) == 0: in "Chưa có đơn nào."
        - Ngược lại: duyệt i từ 1..len(orders), in "<i>. <mã> | <trạng thái> | <tiền>",
          cuối cùng in "Tổng: <len(orders)> đơn"

    NGƯỢC LẠI NẾU choice == "2":
      code <- input("Mã đơn: ")
      amount_text <- input("Số tiền: ")
      THỬ:
        order <- add_order(orders, code, amount_text)
        in "Đã nhận đơn <order[0]> (<money(order[2])>)."
      BẮT ValueError err:
        in "Lỗi: <err>"

    NGƯỢC LẠI NẾU choice == "3":
      code <- input("Mã đơn: ")
      THỬ:
        k <- cancel_order(orders, code)
        in "Đã hủy <k> đơn."
      BẮT ValueError err:
        in "Lỗi: <err>"

    NGƯỢC LẠI NẾU choice == "4":
      in "1. Bỏ đơn hủy  2. Gộp đơn trùng liền nhau  3. Đảo thứ tự"
      sub <- input("Chọn thao tác: ").strip()
      - Nếu sub == "1":
          k <- drop_cancelled(orders)
          in "Đã bỏ <k> đơn hủy. Còn <len(orders)> đơn."
      - Ngược lại nếu sub == "2":
          k <- merge_duplicates(orders)
          in "Đã gộp <k> đơn trùng. Còn <len(orders)> đơn."
      - Ngược lại nếu sub == "3":
          reverse_in_place(orders)
          in "Đã đảo thứ tự danh sách."
      - Ngược lại:
          in "Lựa chọn không hợp lệ."

    NGƯỢC LẠI NẾU choice == "5":
      THOÁT vòng lặp

    NGƯỢC LẠI:
      in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
KẾT THÚC
```

## 3. Chạy tay compact

Danh sách mẫu 9 đơn ban đầu:
`['PC1001'(MOI), 'PC1002'(HUY), 'PC1003'(MOI), 'PC1003'(MOI), 'PC1004'(HUY), 'PC1005'(MOI), 'PC1005'(MOI), 'PC1005'(MOI), 'PC1006'(MOI)]`

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| `0` (`PC1001`, `MOI`) | `0` $\rightarrow$ `1` | `['PC1001', 'PC1002', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `0` |
| `1` (`PC1002`, `HUY`) | `1` (giữ nguyên) | `['PC1001', 'PC1002', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `0` |
| `2` (`PC1003`, `MOI`) | `1` $\rightarrow$ `2` | `['PC1001', 'PC1003', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `1` |
| `3` (`PC1003`, `MOI`) | `2` $\rightarrow$ `3` | `['PC1001', 'PC1003', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `2` |
| `4` (`PC1004`, `HUY`) | `3` (giữ nguyên) | `['PC1001', 'PC1003', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `2` |
| `5` (`PC1005`, `MOI`) | `3` $\rightarrow$ `4` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `3` |
| `6` (`PC1005`, `MOI`) | `4` $\rightarrow$ `5` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `4` |
| `7` (`PC1005`, `MOI`) | `5` $\rightarrow$ `6` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `5` |
| `8` (`PC1006`, `MOI`) | `6` $\rightarrow$ `7` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1006', 'PC1005', 'PC1006']` | `6` |
| Đưa 2 đơn `HUY` vào cuối | `7` $\rightarrow$ `9` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1006', 'PC1002', 'PC1004']` | `8` |

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Mỗi lần gọi `remove()` trên danh sách $n$ đơn phải tìm kiếm và dịch chuyển toàn bộ các phần tử đứng sau sang trái 1 ô. Khi bỏ $m$ đơn hủy (ví dụ $n = 200.000, m = 100.000$), tổng số phần tử bị dịch lên tới khoảng $\frac{m(2n - m)}{2} \approx 1{,}5 \times 10^{10}$ lượt dịch. | $O(n^2)$ |
| Dồn tại chỗ | Chỉ duyệt danh sách một lượt duy nhất với hai chỉ số đọc/ghi; mỗi đơn `"MOI"` chỉ được gán tối đa 1 lần ($k \le n$ lần gán), không dịch chuyển hàng loạt phần tử phía sau. | $O(n)$ |

**Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được:**
* Sau khi vòng lặp dồn xong toàn bộ $k$ đơn `"MOI"` lên đoạn đầu `[0 : k]`, tất cả $n - k$ phần tử thừa đều nằm liên tiếp ở cuối danh sách `[k : n]`.
* Lệnh `del orders[k:]` chỉ cắt bỏ phần đuôi đúng **một lần duy nhất** sau khi kết thúc vòng lặp với chi phí $O(n - k) \le O(n)$ (không cần dịch chuyển bất kỳ phần tử nào phía sau vì đã ở cuối mảng). Do đó tổng độ phức tạp thời gian của `drop_cancelled` vẫn giữ nguyên là $O(n) + O(n - k) = O(n)$.