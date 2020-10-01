- Hướng dẫn này đối với Go version 1.13 hoặc mới hơn, sử dụng Go modules.
- package dùng để chia nhỏ chương trình thành các file nhỏ với mục đích để tái sử dụng và dễ bảo trì.
- package là tập hợp các files source code Go nằm trong cùng một thư mục.
- Package cung cấp sự tách biệt về code và vì thế làm cho project Go dễ bảo trì hơn.
### main function và main package
- Mỗi chương trình thực thi của Go phải chứa main function.Hàm nay là nơi được chạy đầu tiên. Main function phải nằm trong main package.
- **package package** chỉ rõ file code cụ thể thuộc package **packagename**. Khai báo này nên được đặt vào dòng đầu tiên của mỗi file code.