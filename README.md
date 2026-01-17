# Structures-Lesson
🛠 Các thành phần chính
1. Cấu trúc Person
C

struct Person {
  char name[40];
  int age;
};
Sử dụng một mảng char để lưu trữ tên (tối đa 40 ký tự) và một số nguyên int để lưu trữ tuổi.

2. Hàm ageOne
Hàm này là trọng tâm của bài học, thể hiện sự khác biệt giữa việc sao chép dữ liệu và trỏ trực tiếp vào dữ liệu.

Tham số 1 (struct Person friend1): Truyền theo giá trị. Một bản sao của struct được tạo ra trong hàm.

Tham số 2 (struct Person* friend2Pointer): Truyền theo địa chỉ (con trỏ). Hàm truy cập trực tiếp vào vùng nhớ của biến gốc.

🚀 Cách thức hoạt động
Chương trình thực hiện các bước sau trong hàm main:

Khởi tạo myFriend (Martin, 57 tuổi) và myOtherFriend (Michelle, 27 tuổi).

Gọi hàm ageOne:

Đối với myFriend: Vì truyền theo giá trị, hàm trả về bản sao đã sửa đổi và ta phải gán ngược lại: myFriend = ageOne(...).

Đối với myOtherFriend: Truyền địa chỉ (&myOtherFriend), nên tuổi được cập nhật trực tiếp tại vùng nhớ gốc thông qua toán tử mũi tên ->.

In kết quả ra màn hình.

💻 Cách chạy chương trình
Để biên dịch và chạy đoạn mã này trên máy tính của bạn, hãy sử dụng trình biên dịch gcc:

Lưu mã nguồn vào tệp main.c.

Mở terminal và chạy lệnh:

Bash

gcc main.c -o age_program
./age_program
📊 Kết quả dự kiến
Plaintext

Hello my name is Martin and I am 58 years old.
Hello my name is Michelle and I am 28 years old.
Lưu ý: Trong lập trình C thực tế, việc sử dụng con trỏ (struct Person*) thường được ưu tiên hơn khi làm việc với struct để tránh việc sao chép những khối dữ liệu lớn, giúp chương trình chạy nhanh và tiết kiệm bộ nhớ hơn.
