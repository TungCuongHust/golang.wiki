- Đối với lập trình viên nodejs thì Govender trong go là rất giống với npm trong nodejs, ưu điểm dễ sử dụng.
- Cài đặt:
```
go get -u github.com/kardianos/govendor
```
- Chú ý project vẫn phải nằm trong $GOPATH/src.
- Sử dụng, Khởi tạo Govendor (trong thư mục chứa source code của project):
```
govendor init
```
- Lệnh này sẽ tạo thêm thư mục vendor trong project, và trong thư mục này có 1 file để cấu hình dependencies là vendor.json.

- Cài đặt dependencies (ví dụ github.com/jinzhu/gorm):
```
govendor fetch github.com/jinzhu/gorm
```
refer: https://techmaster.vn/posts/34954/quan-ly-dependencies-trong-go-bang-govendor
