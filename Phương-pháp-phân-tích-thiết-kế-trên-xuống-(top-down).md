Phương pháp phân tích thiết kế trên xuống (top-down) là cách phân tích dựa trên việc làm mịn từng bước bài toán đặt ra.

Theo phương pháp này, người thiết kế hệ thống chia các chức năng (hàm) chính của hệ thống thành các chức năng nhỏ hơn, đến lượt mình, các chức năng nhỏ này lại được chia tiếp thành các chức năng nhỏ hơn nữa cho đến khi được các khối (hàm) chương trình đủ nhỏ, có thể viết mã cho nó được.


Việc phân tích này được thể hiện trực quan theo mã giả hay sơ đồ khối


**Các bước phân tích thiết kế trên xuống:**


– Bắt đầu bằng mã giả cho mức cao nhất  
– Chia thành các nhiệm vụ nhỏ hơn, liệt kê theo thứ tự  
– Viết mã giả cho từng nhiệm vụ, tiếp tục làm mịn cho tới khi thay toàn bộ mã giả bằng C  

**Thực hành trong thiết kế một ứng dụng**

– Phân tích các nhiệm vụ chính của ứng dụng  
– Liệt kê các biến: Ý nghĩa, kiểu biến, phạm vi tác dụng (đến các phần nào của ứng dụng)  
– Trong mỗi bước phân tích, sẽ xuất hiện thêm những biến con và các nhiệm vụ con, những định nghĩa này chỉ có tác dụng trong phạm vi nhiệm vụ con, do vậy, cần hạn chế tầm ảnh hưởng và khả năng can thiệp từ các nhiệm vụ khác

**Phân tích trường hợp**  
Nhiều chương trình thường có 3 pha  
+ Khởi tạo (Initialization)    Khởi tạo các biến chương trình  
+ Xử lý (Processing)   Nhập dữ liệu, điều chỉnh các biến trong chương trình  
+ Kết thúc (Termination)  Tính và in kết quả cuối cùng


Làm mịn từng nhiệm vụ  
+ làm min pha khởi tạo  
+ làm min pha xử lý  
+ làm min pha kết thúc  
Cho đến khi xong hết mọi nhiệm vụ 

