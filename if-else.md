### Cú pháp khai báo if:
```
if condition {  
}
```
### Khai báo if else:
```
if condition {  
} else {
}
```
### Khai báo If ... else if ... else
```
if condition1 {  
...
} else if condition2 {
...
} else {
...
}
```

Ví dụ:

```
package main

import (  
    "fmt"
)

func main() {  
    num := 99
    if num <= 50 {
        fmt.Println(num, "is less than or equal to 50")
    } else if num >= 51 && num <= 100 {
        fmt.Println(num, "is between 51 and 100")
    } else {
        fmt.Println(num, "is greater than 100")
    }
}
```
### If với assignment
```
if assignment-statement; condition {  
}
```

Ở trên, assignment-statement được thực thi trước khi condition được đánh giá.

Ví dụ:
```
package main

import (  
    "fmt"
)

func main() {  
    if num := 10; num % 2 == 0 { //checks if number is even
        fmt.Println(num,"is even") 
    }  else {
        fmt.Println(num,"is odd")
    }
}
```
### Gotcha
- khai báo **else** nên được bắt đầu thuộc cùng 1 dòng ngay sau dấu ngoặc nhọn đóng của if. Nếu không thì trình biên dịch sẽ báo lỗi.

Ví dụ:

```
package main

import (  
    "fmt"
)

func main() {  
    num := 10
    if num % 2 == 0 { //checks if number is even
        fmt.Println("the number is even") 
    }  
    else {
        fmt.Println("the number is odd")
    }
}
```
- Chương trình sẽ báo lỗi:
```
./prog.go:12:5: syntax error: unexpected else, expecting }
```
Vì lý do bởi vì cách mà Go chèn dấu ";" (đọc thêm ở https://golang.org/ref/spec#Semicolons)
- Như vậy chương trình thực tế ở trên sẽ trở thành:
```
...
if num%2 == 0 {  
      fmt.Println("the number is even") 
};  //semicolon inserted by Go Compiler
else {  
      fmt.Println("the number is odd")
}
```
- Chương trình trên cần sửa lại như sau:
```
package main

import (  
    "fmt"
)

func main() {  
    num := 10
    if num%2 == 0 { //checks if number is even
        fmt.Println("the number is even") 
    } else {
        fmt.Println("the number is odd")
    }
}
```
### Idiomatic Go
- Triết lý trong Go, tốt hơn hết tránh các nhánh và thụt đầu dòng của code nếu không cần thiết. Và tốt hơn hết là return càng sớm càng tốt.
- Các viết idiomatic trong chương trình ở trên trong triết lý go là tránh else và return từ if nếu condition là true.
```
package main

import (  
    "fmt"
)

func main() {  
    num := 10;
    if num%2 == 0 { //checks if number is even
        fmt.Println(num, "is even")
        return
    }
    fmt.Println(num, "is odd")

}
```

refer: https://golangbot.com/if-statement/