# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem kho | Kho `books` là list các đầu sách; không cần nhập thêm. | In từng đầu sách với số thứ tự, sau đó in `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>`. `stock_summary` trả về ba số nguyên: số đầu sách, tổng số cuốn, tổng giá trị. | Kho rỗng: hàm trả về `(0, 0, 0)`; menu in `Kho sách đang trống.` |
| 2. Nhập sách | Mã (`str`); nếu mã đã có, nhập số lượng. Nếu mã mới, nhập tên, giá bán và số lượng. Các trường nhập từ bàn phím là chuỗi. | Chuẩn hóa mã bằng cách bỏ khoảng trắng hai đầu và viết hoa. Nếu mã đã có, `add_stock` cộng vào tồn và trả về tồn mới. Nếu mã mới, `add_book` thêm vào cuối kho và trả về đầu sách mới. | Mã trống, tên trống, giá hoặc số lượng sai: báo `Lỗi: <thông báo>`, kho giữ nguyên. Khi gọi trực tiếp `add_book` với mã trùng, hàm báo `Mã sách <MÃ> đã có trong kho`. Trên menu, mã đã có đi theo nhánh cộng dồn, không tạo dòng mới. |
| 3. Bán sách | Mã và số lượng bán (`str`). | `sell_book` trừ tồn và trả về đầu sách đã cập nhật. Menu in `Đã bán. <tên> còn <n> cuốn.` Bán vừa đủ số tồn thì còn 0 cuốn. | Mã không có: `Lỗi: Mã sách <MÃ> không có trong kho`. Số lượng sai: `Lỗi: Số lượng phải là số nguyên dương`. Bán quá tồn: `Lỗi: Không đủ sách: còn <n> cuốn`. Các lỗi không làm thay đổi tồn. |
| 4. Top 3 | List `books`; menu truyền `k = 3` vào `top_stock`, không cần nhập thêm. | In tối đa 3 đầu sách, tồn giảm dần; nếu bằng nhau thì giữ thứ tự trong kho. Kho gốc không đổi. | Có ít hơn 3 đầu sách thì in tất cả theo thứ hạng; kho rỗng in `Kho sách đang trống.` |
| Menu và 5. Thoát | Lựa chọn (`str`) từ `"1"` đến `"5"`. | Gọi chức năng tương ứng; chọn `5` thì in `Đã đóng sổ kho. Hẹn gặp lại!` và dừng. | Nhập ngoài 1–5, nhập chữ, số thập phân hoặc để trống: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại. |

Số lượng và giá bán phải là số nguyên **dương**. Các giá trị `0`, `-2`, `2.5`, `abc` hoặc chuỗi trống đều bị từ chối, với thông báo `Số lượng phải là số nguyên dương` hoặc `Giá bán phải là số nguyên dương`. Mã và tên sau khi bỏ khoảng trắng mà rỗng thì lần lượt báo `Mã sách không được để trống` và `Tên sách không được để trống`.

## 2. Luồng chương trình

1. Dùng `make_books()` một lần để tạo bản sao kho mẫu. Mọi lượt menu đều dùng cùng list này.
2. In menu, đọc lựa chọn và gọi chức năng tương ứng. `main.py` chỉ đọc, in và điều phối; `kho_sach.py` xử lý dữ liệu, không gọi `input()` hoặc `print()`.
3. Khi nhập sách, tìm mã để chọn nhánh cộng dồn hoặc thêm đầu sách mới. Khi bán, tìm mã rồi kiểm tra số lượng và số tồn trước khi trừ. Nếu dữ liệu sai, in thông báo và quay lại menu mà không sửa kho.
4. Khi xem kho, in các đầu sách theo thứ tự gốc và tính tổng số cuốn, tổng giá trị `số tồn × giá bán` của từng đầu sách. Khi xem Top 3, chỉ sắp xếp một list mới.
5. Lặp lại menu sau mỗi thao tác. Chọn `5` thì in lời chào và thoát. Dữ liệu chỉ được giữ trong bộ nhớ trong phiên chạy.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Không gọi `books.sort()` vì cách đó đổi thứ tự kho tại chỗ: sau khi xem Top 3, chức năng xem kho sẽ không còn liệt kê các đầu sách theo thứ tự ban đầu. Thay vào đó, `sorted(books, key=lambda book: book[2], reverse=True)` trả về một list mới, sắp theo số cuốn tồn giảm dần. Cách sắp xếp này ổn định, tức là `FB002` và `FB004` cùng tồn 25 vẫn đứng theo thứ tự `FB002` trước `FB004`. Cuối cùng lấy `[:3]` để nhận Top 3.

List đã sắp xếp giữ `n` tham chiếu đến các đầu sách, không sao chép các list con. Vì vậy bộ nhớ phụ là `O(n)`; list Top 3 chỉ chứa tối đa 3 phần tử.

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho | `O(n)` | Duyệt `n` đầu sách để in và duyệt để tính tổng; hai lượt vẫn là `O(n)`. |
| 2. Nhập sách | `O(n)` trong trường hợp xấu nhất | Tìm mã bằng cách duyệt tuần tự. Nếu thêm mã mới, kiểm tra trùng thêm một lượt vẫn là `O(n)`; cộng tồn hoặc thêm cuối list không làm tăng bậc thời gian. |
| 3. Bán sách | `O(n)` trong trường hợp xấu nhất | Tìm mã bằng cách duyệt tuần tự rồi kiểm tra và trừ tồn. |
| 4. Top 3 | `O(n log n)` trong trường hợp xấu nhất | Sắp xếp list mới gồm `n` đầu sách rồi lấy tối đa 3 phần tử. |

`n` là số đầu sách, không phải tổng số cuốn. Phân tích giả sử độ dài các trường dữ liệu của một đầu sách có giới hạn cố định.
