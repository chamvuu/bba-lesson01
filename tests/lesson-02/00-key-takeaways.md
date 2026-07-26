# Git
1. Có 3 vùng git:
- Working derectory: các file mới hoặc các file có thay đổi. Sau khi dùng lệnh git init thì mặc định tất cả các file sẽ ở vùng này.
- Staging: là vùng lưu tạm chuẩn bị trước khi commit 
- Repository: là nơi lưu trữ các phiên bản commit

2. Các câu lệnh git
- git init: đưa các file từ máy local vào vùng working directory
- git add <file>: di chuyển các file sang vùng staging
- git commit -m "<message>: di chuyển các file sang vùng repository
- git push origin main: đẩy file lên github
- git status: kiểm tra trạng thái của các file đang ở vùng nào 

# Javascript
1. Biến, hằng
- Khai báo biến:
<từ khoá> <tên biến> = <giá trị>

Ví dụ:
 var name = "BBA";
 let age = 17;
 const city = "Hà Nội";
 console.log(name); //in ra BBA
 console.log(age); // in ra 17
 console.log(city); //in ra Hà Nội

+ var cho phép khai báo lại, được dùng vượt quá phạm vi của block
+ let không cho khai báo lại và chỉ được dùng trong phạm vi của block
+ const dùng để khai báo các giá trị chỉ dùng 1 lần, không cho phép gán lại

=> nên dùng const an toàn hơn, chỉ dùng let khi muốn gán lại giá trị và không nên dùng var

2. Data type
- Number: Số nguyên và số thực
- String: Chuỗi ký tự 
- Boolean: Giá trị logic true or false
- Undefine
- Null 
- Symbol 
- BigInt
- Object

3. Toán tử so sánh
- ==
- ===
- > 
- < 
- >=
- <=

4. Toán tử logic
- &&
- ||
- 
5. Toán tử toán học 
- +, - , *, /

6. Câu điều kiện
- If 
- If...else
- Switch...case 

7. Vòng lặp
- For 
for (<khởi tạo>; <kiểm tra>; <cập nhật>) {
// code
}


