Lí do user vẫn truy cập được /admin/orders là:

* anyRequest().authenticated() chỉ kiểm tra ng dùng đăng nhâp hay chưa, chứ ko kiểm tra role có phải ADMIN ko
* Nen role User vẫn có thể truy cập được vì chưa đc phân quyền
* Can thêm .requestMatcher("/admin/**").hasRole("ADMIN") ngay sau khi đăng nhập