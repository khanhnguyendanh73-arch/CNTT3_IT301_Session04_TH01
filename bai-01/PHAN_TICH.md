# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ            | Thông báo trong các bẫy |
|---        |---                  |---                                  |---|
|          1|             không   |Điểm: <p> - Hạng: <hạng>             |Lịch sử rỗng, một hóa đơn:Chưa có hóa đơn nào.
|          2|         int         |Đã thêm hóa đơn <tiền>. Điểm mới: <p>|Số tiền ngoài 1.000–5.000.000 hoặc không phải số nguyên:Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000
|          3|int                  |Có <k> hóa đơn từ <ngưỡng> trở lên.  |ngưỡng không phải số nguyên dương: Lỗi: Ngưỡng phải là số nguyên dương
|          4|             không   |Hóa đơn lớn nhất: <tiền>             |
|          5|     không           |Cảm ơn quý khách. Hẹn gặp lại!       |không
|       menu|          string     |Chạy chức năng trong menu            |Nhập sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.

## 2. Luồng chương trình
- vào vòng lặp hiện menu
- chọn chức năng mong muốn
    + 1: chạy show_history
    + 2: chạy add_bill
    + 3: chạy count_menu
    + 4: chạy max_bill
    + 5: thoát khỏi vòng lặp
    + trường hợp khác: in lỗi, hiện lựa chọn nhập lại
## 3. Ba hàm đệ quy

| Hàm          | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---           |---|---|---|
| total_points |if not bill:  return 0 | return bill[0]/1000+total_points  | |
| count_big    |if bills[0]>=threshold:  check=1   else:  check=0 |return check + count_big(bills[1:],threshold) | |
| largest      |if len(bills) == 1:  return bills[0] |return bills[0] if bills[0] > max_bill else max_bill  | |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):
- 45000//10000=4
- 120000//10000=12
- 59000//10000=5
- total_points([])=0
- 0+5+12+4=21
## 4. Hội viên có 5.000 hóa đơn
- Chương trình sẽ bị dừng đột ngột và bị RecursionError
- Mặc định, Python giới hạn độ sâu đệ quy tối đa là 1.000 nhằm bảo vệ bộ nhớ chương trình khỏi tràn ngăn xếp