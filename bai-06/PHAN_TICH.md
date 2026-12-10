# Phân tích và thiết kế: lệnh chờ Agribank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lệnh chờ | Lựa chọn "1" (str) | Từng dòng <mã> \| <tài khoản> \| <tiền> và Tổng: <n> lệnh, <tổng tiền> | Danh sách rỗng: in Tổng: 0 lệnh, 0đ |
| 2. Nhập lệnh | Lựa chọn "2", tài khoản (str), số tiền (str) | Đã nhập <mã>: <tiền>. Còn <size> lệnh chờ. (mã LCxxxx tăng theo issued, không trùng lại) | - Tài khoản sai: Lỗi: Số tài khoản phải gồm 13 chữ số<br>- Tiền sai: Lỗi: Số tiền phải là số nguyên từ 10.000 đến 500.000.000 |
| 3. Xử lý lệnh | Lựa chọn "3", số lệnh k (str) | Từng dòng Đã xử lý <mã>: <tiền> và Còn <size> lệnh chờ. (k > size thì xử lý hết, đưa head, tail về None, size = 0) | - Danh sách rỗng: Lỗi: Không có lệnh chờ xử lý<br>- k không nguyên dương: Lỗi: Số lệnh phải là số nguyên dương |
| 4. Đo so sánh | Lựa chọn "4" (str) | Bảng n \| pop(0) (ms) \| remove_first (ms) và Bộ nhớ mỗi phần tử: list <x> byte, node <y> byte | Dựng dữ liệu ngoài khối đo giờ; đo bộ nhớ trực tiếp bằng sys.getsizeof |
| 5. Thoát / Menu sai | Lựa chọn "5" hoặc khác (str) | Agribank cảm ơn quý khách! và kết thúc vòng lặp | Nhập khác 1..5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình
1. Khởi tạo line = make_line() với 4 lệnh mẫu (LC0001 đến LC0004, issued = 4, size = 4).
2. Lặp vô hạn while True:
   - Gọi show_menu() và đọc chuỗi choice.
   - choice == "1": Duyệt từ line.head qua node.next đến None để in từng lệnh; gọi pending_total(line) in tổng tiền.
   - choice == "2": Nhập tài khoản, số tiền và gọi submit(line, account_text, amount_text) để kiểm tra, tăng issued, tạo tuple và nối vào tail qua add_last(). Bắt ValueError để in lỗi.
   - choice == "3": Nhập k và gọi process(line, k_text) để kiểm tra k > 0, line.size > 0, lặp min(k, line.size) lần gọi remove_first() ở head. Bắt ValueError để in lỗi.
   - choice == "4": Gọi bench_drain(SIZES) và memory_per_item() để in kết quả đo thời gian và bộ nhớ.
   - choice == "5": In lời chào và break thoát chương trình.
   - Khác: In thông báo lựa chọn không hợp lệ và quay lại đầu vòng lặp.

## 3. Thời gian

| Thao tác | list | Danh sách liên kết | Lý do |
|---|---|---|---|
| Lấy một phần tử ở đầu | O(n) | O(1) | pop(0) phải dịch chuyển n - 1 phần tử phía sau lên trước; remove_first() chỉ dời con trỏ head = head.next. |
| Lấy hết n phần tử | O(n^2) | O(n) | Lặp n lần: list tốn (n-1) + ... + 1 = n(n-1)/2 bước dịch chuyển; danh sách liên kết tốn n * O(1) bước. |

Phiên bản Python, máy đo: Python 3.14, laptop

| n | pop(0) (ms) | remove_first (ms) |
|---|---|---|
| 10.000 | 6.4 | 1.7 |
| 20.000 | 31.1 | 3.7 |
| 40.000 | 124.7 | 7.0 |

- Khi n gấp đôi: cột pop(0) tăng khoảng 4 lần (đúng với độ phức tạp O(n^2)); cột remove_first tăng khoảng 2 lần (đúng với độ phức tạp O(n)).

## 4. Bộ nhớ
- Số đo thực tế trên máy: list tốn 8 byte/ô; node tốn 152 byte/node (hoặc 168 byte tùy phiên bản Python 64-bit).
- Lý do node tốn hơn: ô list chỉ lưu một con trỏ tham chiếu (8 byte), trong khi mỗi đối tượng Node phải lưu thêm header đối tượng Python, từ điển thuộc tính __dict__ (chứa value, next) và con trỏ liên kết next.
- Chênh lệch với 40.000 lệnh: (152 - 8) * 40.000 / 1024 = 5.625 KiB (khoảng 5,5 MiB).

## 5. Kết luận
Chuyển sang danh sách liên kết đơn là lựa chọn tối ưu cho Agribank. Dù tốn thêm khoảng 5,5 MiB RAM cho 40.000 lệnh (không đáng kể), hệ thống loại bỏ được độ trễ O(n^2) của list.pop(0), đảm bảo tốc độ xử lý tuyến tính O(n) ổn định trong giờ cao điểm.
