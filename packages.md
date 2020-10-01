- Hướng dẫn này đối với Go version 1.13 hoặc mới hơn, sử dụng Go modules.
- package dùng để chia nhỏ chương trình thành các file nhỏ với mục đích để tái sử dụng và dễ bảo trì.
- package là tập hợp các files source code Go nằm trong cùng một thư mục.
- Package cung cấp sự tách biệt về code và vì thế làm cho project Go dễ bảo trì hơn.
### main function và main package
- Mỗi chương trình thực thi của Go phải chứa main function.Hàm nay là nơi được chạy đầu tiên. Main function phải nằm trong main package.
- **package package** chỉ rõ file code cụ thể thuộc package **packagename**. Khai báo này nên được đặt vào dòng đầu tiên của mỗi file code.
- Tạo chương trình đầu tiên. Ta tạo file main.go với nội dung như sau:
```
package main
import "fmt"
func main(){
   fmt.Println("Hello Cuong Developer")
}
```
- Dòng đầu tiên chỉ rằng file này thuộc về main package.
- Khai báo import "packagename" sử dụng để import một package đã có.
- package.FunctionName() là cú pháp gọi một function ở trong một package.
- Dòng 3 ta import fmt package để sử dụng Printlm function. fmt là một package cơ bản và có sẽ trong thư viện cơ bản của Go. Package có function là Println để in kết quả.
- Để chạy chương trình main.go ở trên ta gõ lệnh:
```
go run main.go
```
- Nếu muốn build chương trình ra file binary thì:
```
go build main.go
```

sẽ tạo ra file binary là main

rồi sau đó muốn run file binary main vừa tạo ta gõ:
```
./main
```
### Go module
