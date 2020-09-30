- Function trong golang như function của các ngôn ngữ khác.Có vai trò thực hiện một số tác vụ nào đó.
- Cách khai báo function trong golang:
```
**func** functionname(parametername type) returntype{
//function body
}
```
- hoặc:
```
func functionname() {  
}
```
- Ví dụ:
```
func calculateBill(price int, no int) int {  
    var totalPrice = price * no
    return totalPrice
}
```
- Function trên nhận đầu vào là giá tiền của một sản phẩm và số lượng sản phẩm và function tính toán tổng giá tiền của các sản phẩm.
- Ta gọi function tính tiền như sau:
```
calculateBill(10, 5)  
```
- Chương trình hoàn thiện như sau:
```
package main
import ("fmt")
func calculateBill(price, no int) int {
     var totalPrice = price*no
     return totalPrice
}
func main(){
     price, no := 90, 6
     totalPrice := calculateBill(price, no)
     fmt.Println("Total price is", totalPrice)
}
```
### Trả về nhiều giá trị
- Ví dụ: Viết chương trình trả về chu vi và diện tích của hình chữ nhật.
```
package main
import("fmt")
func rectProps(length, width float64)(float64, float64){
   var area = length*width
   var primeter = (length + width)*2
   return area, perimeter
}
func main(){
   area, perimeter := rectProps(10.8, 5.6)
   fmt.Printf("Area %f Perimeter %f", area, perimeter)
}
```
- giá trị trả về như sau:
```
Area 60.480000 Perimeter 32.800000  
```
### Trả về các giá trị được đặt tên
- Nó có thể trả về các giá trị được đặt tên từ một function. Nếu một giá trị trả về được đặt tên,nó có thể được khai báo ở dòng đầu của cùng với khai báo function.
Ví dụ:

```
func rectProps(length, width float64)(area, perimeter float64) {  
    area = length * width
    perimeter = (length + width) * 2
    return //no explicit return value
}
```
- area và perimeter là các giá trị trả về được đặt tên trong function ở trên. Lưu ý rằng câu lệnh return trong hàm trên sẽ không trả về bất kì một giá trị nào một cách rõ ràng.
### Định danh trống.
- _ là định danh trống trong Go. Được dùng khi không muốn sử dụng giá trị nào đó được trả về thì ta dùng "_".

Ví dụ:
```
package main
import ("fmt")
func rectProps(length, width float64) (float64, float64) {  
    var area = length * width
    var perimeter = (length + width) * 2
    return area, perimeter
}
func main() {  
    area, _ := rectProps(10.8, 5.6) // perimeter is discarded
    fmt.Printf("Area %f ", area)
}
```
- Ở trên, nếu ta chỉ muốn lấy giá trị diện tích mà không cần lấy giá trị chu vi thì ta dùng ký tự "_" (nghĩa là bỏ giá trị chu vi đi). Nếu đặt tên biến để lấy giá trị chu vi trả về mà không được sử dụng thì chương trình sẽ báo lỗi.

refer: https://golangbot.com/functions/