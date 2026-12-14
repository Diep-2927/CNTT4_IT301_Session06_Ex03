# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ                                                                                                                        | Thông báo trong các bẫy                   |
| --------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| 1         | không               | hiển thị ra danh sách đơn hàng                                                                                                                  | danh sách đang trống chưa có đơn hàng nào |
| 2         | int                 | mã đơn và số tiền của đơn                                                                                                                       | tiền phải là số                           |
| 3         | str                 | thông báo đã hủy đơn                                                                                                                            | mã đơn không tồn tại                      |
| 4         | int                 | chức năng 1: `Đã bỏ <k> đơn hủy. Còn <n> đơn`<br />chức năng 2: `Đã gộp <k> đơn trùng. Còn <n> đơn`<br />chức năng 3: `Đã đảo thứ tự danh sách` | chức năng chỉ có 1 đến 3 hãy chọn lại     |

## 2. Luồng chương trình

Hiển thị menu chương trình

- Chức năng 1:
  - Có đơn: hiển thị danh sách đơn
  - Chưa có: thông báo danh sách chưa có đơn nào
- Chức năng 2:
  - Nhập mã đơn và số tiền của mã đơn
  - Hệ thống kiểm tra nhập đúng hay chưa
    - Nếu đã nhập đúng thì lưu vào hệ thống
    - Sai thì hệ thống thông báo bạn sai chỗ nào
- Chức năng 3:
  - Nhập mã đơn muốn hủy
  - Hệ thống kiểm tra mã đơn
    - Nếu có thì hệ thống chuyển trạng thái sang hủy
    - Sai thì thông báo đơn chưa tồn tại
- Chức năng 4:
  - Hiển thị menu phụ:
    - Chức năng 1:
      - Những đơn nào ở trạng thái hủy hệ thống sẽ xóa bỏ và thông báo còn lại bao nhiêu đơn
    - Chức năng 2:
      - Hệ thống sẽ kiểm tra những đơn nào trùng nhau sẽ gộp lại và giữ lại đơn đầu tiên của nhóm
    - Chức năng 3:
      - Hệ thống đảo thứ tự bằng hai chỉ số
- Chức năng 5:
  - Thoát chương trình

## 3. Chạy tay compact

| Chỉ số đọc   | Chỉ số ghi | Danh sách mã sau bước                                                                      | Số lần gán |
| ------------ | ---------- | ------------------------------------------------------------------------------------------ | ---------- |
| PC1001 (MOI) | 1          | ['PC1001', 'PC1002', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006'] | 0          |
| PC1002 (MOI) | 1          | ['PC1001', 'PC1002', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006'] | 0          |
| PC1003 (MOI) | 2          | ['PC1001', 'PC1003', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006'] | 1          |
| PC1003 (MOI) | 3          | ['PC1001', 'PC1003', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006'] | 2          |
| PC1004 (MOI) | 3          | ['PC1001', 'PC1003', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006'] | 2          |
| PC1005 (MOI) | 4          | ['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006'] | 3          |
| PC1005 (MOI) | 5          | ['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1005', 'PC1005', 'PC1006'] | 4          |
| PC1005 (MOI) | 6          | ['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1005', 'PC1005', 'PC1006'] | 5          |
| PC1006 (MOI) | 7          | ['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1006', 'PC1005', 'PC1006'] | 6          |

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách                  | Số phần tử bị dịch                                                                                                      | Big-O  |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------ |
| remove trong vòng lặp | Với n phần tử và k đơn hủy phân bố đều, mỗi lần gọi remove() phải dịch chuyển trung bình n/2 phần tử phía sau sang trái | O(n^2) |
| Dồn tại chỗ           | Tổng số phần tử bị dịch/gán tối đa là n - k <= n                                                                        | O(n)   |
