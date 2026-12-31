# Phân tích bảng kê bưu phẩm Viettel Post

## 1. Input và output

| Chức năng | Input | Output hoặc lỗi |
|---|---|---|
| Xem bưu cục | Không có | In tên bưu cục và số bưu phẩm |
| Nhận bưu phẩm | Số bưu cục, mã và giờ | Thêm vào cuối danh sách và báo đã nhận, hoặc in lý do không hợp lệ |
| Bảng kê chung | Không có | In danh sách theo giờ và tổng số bưu phẩm, số phép so sánh |
| Khung giờ | Giờ bắt đầu và kết thúc | In các bưu phẩm trong khoảng, tính cả hai đầu |
| Thoát | Lựa chọn 5 | In Tạm biệt |

## 2. Luồng chương trình

Tạo các bưu cục mẫu

In menu và đọc lựa chọn

Khi nhận bưu phẩm thì kiểm tra bưu cục, mã, giờ và thứ tự giờ

Khi xem bảng kê thì trộn các bưu cục lần lượt và cộng phép so sánh

Khi xem khung giờ thì kiểm tra giờ rồi lọc bảng kê chung

Hiện menu lại sau mỗi thao tác, thoát ở lựa chọn 5

## 3. Trộn lần lượt và chạy tay

Bắt đầu bằng danh sách rỗng, lần lượt trộn thêm từng bưu cục

Trong mỗi lần trộn dùng hai vị trí để đọc hai danh sách đã xếp

So sánh giờ hiện tại, lấy giờ sớm hơn rồi chép phần còn lại khi một danh sách hết

Sau bưu cục Cầu Giấy có 3 bưu phẩm và 0 phép so sánh

Sau bưu cục Hà Đông có VP1001, VP1002, VP1004, VP1005, VP1007 và 4 phép so sánh

Sau bưu cục Long Biên có VP1003, VP1001, VP1002, VP1004, VP1006, VP1005, VP1007, VP1008 và tổng 11 phép so sánh

## 4. Quy tắc cùng giờ

Khi giờ bằng nhau, điều kiện nhỏ hơn hoặc bằng sẽ lấy phần tử bên trái

Trộn bưu cục theo thứ tự ban đầu nên bưu phẩm của bưu cục đứng trước được giữ trước

## 5. Chi phí

Với k bưu cục, mỗi bưu cục có m bưu phẩm, các lần trộn chép lần lượt khoảng 2m, 3m đến km phần tử

Tổng số phần tử được chép là O(k bình phương nhân m)

Có thể trộn các cặp bưu cục theo từng vòng để giảm số lần chép
