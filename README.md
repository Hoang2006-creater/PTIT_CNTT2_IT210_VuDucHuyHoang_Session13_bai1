Vì sao thiếu hibernate.dialect gây lỗi?  
Hibernate cần biết cách dịch các câu lệnh SQL chuẩn sang cú pháp cụ thể của từng hệ quản trị CSDL (MySQL, PostgreSQL, Oracle…). Nếu không có hibernate.dialect, Hibernate không biết phải dùng cú pháp nào, nên quá trình khởi động sẽ thất bại.
Thuộc tính nào giúp Hibernate tự động tạo bảng?  
Chính là hibernate.hbm2ddl.auto.
Nếu đặt update, Hibernate sẽ tự tạo hoặc cập nhật bảng dựa trên Entity.
Nếu đặt create hoặc create-drop, Hibernate sẽ tạo mới bảng mỗi lần chạy.