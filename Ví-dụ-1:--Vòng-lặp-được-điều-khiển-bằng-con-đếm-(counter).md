**_Một lớp gồm 10 sinh viên làm một bài thi. Sau khi thi, ta biết các điểm thi (số nguyên trong khoảng từ 0 đến 100). Tính trung bình điểm thi của lớp._**


Giải thuật: Dùng vòng lặp được điều khiển bằng con đếm (counter) 
– Lặp đến khi con đếm đạt đến giá trị nào đó
– Lặp hữu hạn 
– số lần lặp biết trước


**Bắt đầu bằng mã giả cho mức cao nhất**
_Tính trung bình điểm thi của lớp_

**Chia thành các nhiệm vụ nhỏ hơn (3 pha), liệt kê theo thứ tự**  
+ Khởi tạo: Khởi tạo các biến chương trình  
+ Xử lý: Nhập dữ liệu, điều chỉnh các biến trong chương trình  
+ Kết thúc: Tính và in kết quả cuối cùng  

**Làm mịn từng nhiệm vụ**  
+ làm min pha khởi tạo  
Khi thực hiên _điều khiển lặp_ cần dùng một số biến: biến "con đếm" để đếm số lần lặp, biến "tổng" để lưu tổng điểm của tất cả sinh viên. Không cần biến "điểm trung bình" vì nó có thể suy ra từ "tổng" / "con đếm"    
Đặt `tổng` bằng 0  
Đặt `con đếm` bằng 1  


+ làm min pha xử lý
Lặp nhiệm vụ "cộng điểm vào tông cho từng sinh viên" đến khi con đếm đạt đến giá trị nào đó, theo đầu bài có 10 sinh viên, như vậy cần thực hiện lặp 10 lần.  
Làm mịn nhiệm vụ "cộng điểm vào tổng cho từng sinh viên": Để cộng điểm cho từng sinh viên cần "nhập điểm cho sinh viên tiếp theo", "cộng điểm vào tống". Như vậy ta thu được kết quả bước này như sau:     
Trong khi con đếm nhỏ hơn hoặc bằng 10  
   "nhập điểm","cộng điểm vào tông", "tăng con đếm lên 1",

+ làm min pha kết thúc  
sau khi tính được giá trị "tổng", "con đếm" cần tính giá trị trung bình và in ra


**Lời  giải**


Đặt tổng bằng 0  
Đặt con đếm bằng 1  
Trong khi con đếm nhỏ hơn hoặc bằng 10  
  Nhập điểm tiếp theo  
  Cộng điểm đó vào tổng  
  Thêm 1 vào con đến  
Đặt trung bình lớp bằng tổng chia cho 10  
In trung bình lớp  

**Lập sơ đồ khối cho toàn lời giải**

**Lập chương trình C cho lời giải**
