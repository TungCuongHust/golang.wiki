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
