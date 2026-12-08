# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 |Không |Danh sách đơn hàng + Tổng đơn + thu đơn |Không |
| 2 |code:str,username:str,address:str,price: float |Thêm thành công |Dữ liệu sai(mã trống, mã trùng,...) |
| 3 |code:str |Thông tin đơn hàng có mã trên |Không tìm thấy đơn hàng |
| 4 |address:str |Hiện thị tổng đơn hàng theo quận |Quận không tồn tại |
| Menu |choice:str |Điều hướng đúng chức năng |Lựa chọn không hợp lệ |

## 2. Luồng chương trình
Hiện thị menu --> Người dùng lựa chọn chức năng (1-5)

Chức năng 1:

Hiển thị thông tin của tất cả đơn hàng

Chức năng 2:

Người dùng nhập thông tin (mã, tên, địa chỉ, giá)

Hệ thống kiểm tra thông tin đầu vào

Thành công vào cuối mảng(Đúng)- Thông báo thông tin đầu vào không hợp lệ (Sai)

Chức năng 3:

Người dùng nhập mã muốn tìm

Hiển thị đơn hàng có mã tương ứng(Đúng) - Không tìm thấy đơn hàng có mã {id} (Sai)

Chức năng 4:

Người dùng nhập tên quận

Hiển thị tên quận kèm tổng đơn hàng - Quận không tồn tại

Chức năng 5:

Thoát chương trình

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu |1 |1 |
| Mã ở cuối |5 |n |
| Mã không có |5 |n |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
|1 |O(n) |Phải duyệt mảng để hiện thị + tính tổng đơn |
|2 |O(n) |Phải duyệt mảng để kiểm tra trùng + thêm vào cuối mảng|
|3 |O(n) |Phải duyệt mảng để tìm kiếm theo mã|
|4 |O(n) |Phải duyệt mảng để hiện thị ra tổng hàng theo quận đó|
