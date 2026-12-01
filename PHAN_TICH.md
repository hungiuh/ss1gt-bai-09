# PHÂN TÍCH VÀ THIẾT KẾ GIẢI PHÁP

## 1. Phân tích Input/Output

### Hàm parse_hour(text)

- Input: Một chuỗi thời gian dạng HH:MM.
- Output: Trả về giờ dưới dạng số nguyên nếu hợp lệ, ngược lại trả về None.
- Trường hợp có khoảng trắng: Xóa khoảng trắng trước khi kiểm tra.
- Trường hợp sai định dạng, giờ lớn hơn 23 hoặc phút lớn hơn 59: Trả về None.

Ví dụ:
- "20:15" → 20.
- " 09:05 " → 9.
- "24:10" → None.
- "07:60" → None.
- "9:05" → None.

### Hàm count_by_hour(times)

- Input: Danh sách các chuỗi thời gian.
- Output: Bộ gồm list 24 số đếm và số dòng không hợp lệ.
- Mỗi giờ hợp lệ được cộng thêm 1 vào ô tương ứng.
- Dòng không hợp lệ được cộng vào biến invalid_count.

### Hàm peak_hour_message(times)

- Input: Danh sách các chuỗi thời gian.
- Output: Chuỗi thông báo giờ cao điểm, số đơn và số dòng lỗi.
- Nếu không có đơn hợp lệ, trả về thông báo chưa có đơn hàng hợp lệ.

## 2. Thiết kế giải pháp

Sử dụng một list gồm 24 ô đếm, mỗi ô đại diện cho một giờ từ 0 đến 23.

Khi đọc một thời điểm hợp lệ, tăng giá trị tại ô tương ứng lên 1. Nếu không hợp lệ thì tăng số dòng lỗi.

Không cần lưu từng đơn hàng vì chỉ cần biết số lượng đơn trong mỗi giờ để tìm giờ cao điểm.

Sau khi xử lý dữ liệu chạy thử, các ô khác 0 là:

- Giờ 9: 1 đơn.
- Giờ 13: 1 đơn.
- Giờ 20: 3 đơn.
- Giờ 21: 1 đơn.

Có 3 dòng lỗi gồm giờ 24:10, dữ liệu sai định dạng và dòng lỗi còn lại trong dữ liệu thử.

Giờ cao điểm là 20 vì có 3 đơn.

## 3. Các bước kiểm tra trong parse_hour

Thực hiện theo thứ tự:

1. Xóa khoảng trắng hai đầu bằng strip().
2. Kiểm tra chuỗi có đúng 5 ký tự.
3. Kiểm tra ký tự thứ 3 có phải dấu hai chấm hay không.
4. Kiểm tra hai phần giờ và phút đều là chữ số.
5. Chuyển giờ và phút sang số nguyên.
6. Kiểm tra giờ nằm trong khoảng 0 đến 23.
7. Kiểm tra phút nằm trong khoảng 0 đến 59.
8. Nếu hợp lệ, trả về giờ; nếu không, trả về None.

Phải kiểm tra độ dài, dấu hai chấm và chữ số trước khi gọi int() để tránh lỗi chuyển đổi khi dữ liệu sai định dạng.

## 4. Mã giả peak_hour_message

1. Gọi count_by_hour(times) để lấy danh sách đếm và số dòng lỗi.
2. Nếu tổng số đơn hợp lệ bằng 0, trả về thông báo chưa có đơn hàng hợp lệ.
3. Khởi tạo peak_hour bằng 0.
4. Duyệt các giờ từ 1 đến 23.
5. Nếu số đơn của giờ hiện tại lớn hơn số đơn của giờ cao điểm thì cập nhật peak_hour.
6. Nếu bằng nhau thì giữ nguyên giờ trước đó.

Việc chỉ cập nhật khi số lượng lớn hơn giúp chọn giờ sớm hơn khi có nhiều giờ bằng nhau.

7. Trả về thông báo giờ cao điểm, số đơn và số dòng lỗi.

## 5. Mở rộng tìm giờ vắng nhất

Cần tìm giá trị nhỏ nhất trong các giờ có ít nhất một đơn.

Có thể duyệt 24 ô đếm và chọn giờ có số đơn thấp nhất nhưng phải bỏ qua những giờ có giá trị bằng 0.

Độ phức tạp không thay đổi vì chỉ duyệt tối đa 24 ô.

## 6. Độ phức tạp Big-O

Với n là số dòng dữ liệu:

- parse_hour: O(1) vì chuỗi có độ dài cố định 5 ký tự.
- count_by_hour: O(n) vì duyệt danh sách đúng một lần.
- peak_hour_message: O(n) vì gọi count_by_hour và duyệt thêm 24 ô đếm.
- Bộ nhớ phụ: O(1) vì chỉ sử dụng 24 ô đếm và một số biến phụ.

So với cách lưu tất cả giờ vào list rồi sắp xếp:

- Cách sắp xếp cần O(n log n) thời gian và O(n) bộ nhớ.
- Cách 24 ô đếm chỉ cần O(n) thời gian và O(1) bộ nhớ phụ.

Kết luận: Phương pháp 24 ô đếm phù hợp với dữ liệu hàng trăm nghìn đơn vì xử lý nhanh, tiết kiệm bộ nhớ và chỉ duyệt danh sách một lần.