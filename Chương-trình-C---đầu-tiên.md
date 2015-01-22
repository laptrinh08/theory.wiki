Chương trình đơn giản để hiện ra màn hình dòng chữ “Hello world!”. 

`//Chuong trinh dau tien C++`   
`//In ra dong chu "Hello world"`   
`#include <iostream>`   
`using namespace std;`   
`int main()`   
`{`   
   `  cout<<"Hello world";`   
   `  return 0;`   
`}`   

Hai dòng đầu tiên bắt đầu bằng chuỗi `//` là các dòng chú thích chương trình. Đó là kiểu chú thích dòng đơn. Các dòng chú thích không gây ra hoạt động gì của chương trình khi chạy, trình biên dịch bỏ qua các dòng này. Ngoài ra còn có dạng chú thích kiểu C dùng chuỗi `/*` và `*/` để đánh dấu điểm bắt đầu và kết thúc chú thích. Các lập trình viên dùng chú thích để giải thích và giới thiệu về nội dung chương trình. 
Dòng thứ ba, `#include  <iostream>` là một định hướng tiền xử lý (preprocessor directive) – chỉ dẫn về một công việc mà trình biên dịch cần thực hiện trước khi dịch chương trình. `#include` là khai báo về thư viện sẽ được sử
dụng trong chương trình, trong trường hợp này là thư viện vào ra dữ liệu `iostream` trong thư viện chuẩn C++. 
Tiếp theo là hàm `main`, phần không thể thiếu của mỗi chương trình C++. Nó bắt đầu từ dòng khai báo của hàm:    `int main()`    
Mỗi chương trình C++ thường bao gồm một hoặc nhiều hàm, trong đó có đúng một hàm có tên `main`, đây là nơi chương trình bắt đầu thực hiện và kết thúc. Bên trái từ `main` là từ khóa `int`, nó có nghĩa là hàm `main` sẽ trả về một giá trị là số nguyên. Từ khóa là những từ đặc biệt mà C++ dành riêng cho những mục đích cụ thể.  
Thân  hàm  `main` được bắt đầu và kết thúc bởi cặp ngoặc **{}**, bên trong đó là chuỗi các lệnh mà khi chương trình chạy chúng sẽ được thực hiện tuần tự từ lệnh đàu tiên cho  đến lệnh cuối cùng. Hàm `main` trong ví dụ  đang xét có chứa hai lệnh. Mỗi lệnh đều kết thúc bằng một dấu chẩm phảy **,** các định hướng tiền xử lý thì không cần.   
Lệnh thứ nhất gồm `cout`, toán  tử **<<**, xâu kí tự `"Hello  world!"`, và dấu chấm phảy. Nó chỉ thị cho máy tính thực hiện một nhiệm vụ: _in ra màn hình chuỗi kí tự nằm giữa hai dấu nháy kép_ – `"Hello world!"`. Khi lệnh được thực thi, chuỗi kí tự `Hello  world` sẽ được gửi cho **cout** –  luồng dữ liệu ra chuẩn của C++, thường được nối với màn hình. Chuỗi kí tự nằm giữa hai dấu nháy kép được gọi là một xâu kí tự (string). Để ý dòng   
 `using namespace std;`   
nằm ở gần đầu chương trình. Tất cả thành phần của thư viện chuẩn C++, trong đó có `cout` được dùng đến trong hàm `main`, được khai báo trong một không gian tên (namespace) có tên là `std`. Dòng trên thông báo với trình biên  dịch rằng chương trình ví dụ của ta sẽ sử dụng đến một số thành phần nằm trong không gian tên `std`. Nếu không có khai báo trên, tiền tố `std::` sẽ phải đi kèm theo tên của tất cả các thành phần của thư viện chuẩn được dùng  trong  chương trình, chẳng hạn `cout` sẽ phải được viết thành `std::cout`.    
Lệnh thứ hai nhảy ra khỏi hàm và trả về giá trị 0 làm kết quả của hàm. Đây là bước có tính chất quy trình do C++ quy  định hàm `main` cần trả lại một giá trị là số nguyên cho biết trạng thái kết thúc của chương trình. Giá trị 0 được trả về ở cuối hàm `main` có nghĩa rằng hàm đã kết thúc thành công. Để ý rằng tất các lệnh nằm bên trong cặp ngoặc **{}** của thân hàm đều được lùi đầu dòng một mức. Với C++, việc này không có ý nghĩa về cú pháp. Tuy nhiên, 
nó lại giúp cho cấu trúc chương trình dễ thấy hơn và chương trình dễ hiểu hơn đối với người lập trình. Đây là một trong các điểm quan trọng trong các quy ước về phong cách lập trình.   
Đến đây ta có thể sửa chương trình để in  ra lời chào `"Hello world"` theo các cách khác nhau. Chẳng hạn, ta có thể in ra cùng một nội dung như cũ nhưng bằng hai lệnh gọi `cout`:    
`cout << "Hello "; cout << "world!";`   
hoặc in ra lời chào trên nhiều dòng bằng cách chèn vào giữa xâu kí tự các kí tự xuống dòng (kí tự đặc biệt được kí hiệu là **\n**):   
`cout << "Hello\n world\n";`   

