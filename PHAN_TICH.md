# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | In từng đầu sách kèm số thứ tự và dòng Tổng: <a> đầu sách, <b> cuốn, trị giá <c> | Kho rỗng in: Kho sách đang trống. |
| 2 | Mã sách (str); nếu mã đã có nhập thêm số lượng (str -> int); nếu mã mới nhập tên (str), giá bán (str -> int), số lượng (str -> int) | Mã đã có: "Đã cộng thêm sách. Tồn mới: <n>." ; Mã mới: "Đã thêm sách mới <MÃ>. Kho có <n> đầu sách." | Lỗi: Mã sách không được để trống / Lỗi: Mã sách <MÃ> đã có trong kho / Lỗi: Tên sách không được để trống / Lỗi: Giá bán phải là số nguyên dương / Lỗi: Số lượng phải là số nguyên dương (kho giữ nguyên) |
| 3 | Mã sách (str), số lượng bán (str -> int) | Đã bán. <tên sách> còn <n> cuốn. (bán hết thì còn 0 cuốn) | Lỗi: Mã sách <MÃ> không có trong kho / Lỗi: Số lượng phải là số nguyên dương / Lỗi: Không đủ sách: còn <n> cuốn (tồn giữ nguyên) |
| 4 | Không cần nhập | In "Top 3 sách tồn nhiều nhất:" và tối đa 3 đầu sách nhiều tồn nhất (tồn bằng nhau giữ thứ tự trong kho) | Kho rỗng in: Kho sách đang trống. (kho ít hơn 3 đầu sách thì in hết các sách đang có) |
| Menu | Lựa chọn 1-5 (str) | Chạy đúng chức năng tương ứng; chọn 5 in Đã đóng sổ kho. Hẹn gặp lại! rồi dừng | Nhập sai (chữ, số ngoài 1-5, để trống...) in: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi hỏi lại |

## 2. Luồng chương trình

1. Tạo kho sách ban đầu bằng make_books().
2. Chạy vòng lặp while True:
   - In menu chính (1 đến 5) và đọc lựa chọn người dùng.
   - Chọn 1: gọi show_books() để in danh sách và tính tổng đầu sách, tổng cuốn, tổng giá trị tồn.
   - Chọn 2: nhập mã sách, kiểm tra bằng find_book(). Nếu mã đã có thì hiện tên cùng số tồn, hỏi số lượng nhập thêm rồi gọi add_stock(). Nếu mã mới thì hỏi tên, giá bán, số lượng rồi gọi add_book(). Có lỗi ValueError thì in "Lỗi: <thông báo>", kho giữ nguyên.
   - Chọn 3: nhập mã sách và số lượng bán, gọi sell_book() để kiểm tra và trừ tồn; nếu lỗi thì in "Lỗi: <thông báo>".
   - Chọn 4: gọi top_stock(books, 3) để lấy top 3 đầu sách tồn nhiều nhất và in ra màn hình.
   - Chọn 5: in "Đã đóng sổ kho. Hẹn gặp lại!" rồi break thoát chương trình.
   - Nhập ngoài 1-5: báo lựa chọn không hợp lệ rồi quay lại menu.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Không được sắp xếp thẳng trên danh sách books (như dùng books.sort()) vì như vậy sẽ làm đảo lộn thứ tự gốc của kho sách. Sau khi xem top 3, nhân viên quay lại xem kho sẽ bị lệch thứ tự ban đầu, và những lần xem sau nếu có sách tồn bằng nhau cũng không còn giữ đúng thứ tự gốc trong kho.

Cách làm trong top_stock là dùng sorted(books, key=get_stock, reverse=True) để tạo ra một danh sách mới rồi cắt lấy k phần tử đầu. Danh sách kho gốc không hề thay đổi, đồng thời thuật toán sắp xếp của Python giữ nguyên thứ tự ban đầu khi hai sách có tồn bằng nhau. Vì tạo danh sách mới chứa đủ n đầu sách trước khi cắt, cách này tốn thêm bộ nhớ phụ là O(n).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho sách | O(n) | Duyệt qua toàn bộ n đầu sách để in và cộng dồn tổng cuốn, tổng giá trị |
| 2. Nhập sách | O(n) | Phải duyệt tối đa n đầu sách để tìm xem mã đã có trong kho chưa, còn cộng tồn hoặc thêm vào cuối tốn O(1) |
| 3. Bán sách | O(n) | Tìm đầu sách theo mã tốn O(n), kiểm tra và trừ tồn tốn O(1) |
| 4. Top 3 sách tồn nhiều nhất | O(n log n) | Sắp xếp bản sao gồm n đầu sách theo số lượng tồn giảm dần rồi lấy 3 phần tử đầu |
