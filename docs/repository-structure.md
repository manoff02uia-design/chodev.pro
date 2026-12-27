# Quy ước cấu trúc repository

Repository giữ cấu trúc gọn, phân biệt tài liệu với mã nguồn bên thứ ba.

```text
.
├── README.md
├── NOTICE.md
├── docs/
│   ├── overview.md
│   ├── repository-structure.md
│   └── source-inventory.md
└── sdk/
    └── README.md
```

## Quy tắc khi bổ sung tệp

1. Chỉ thêm frontend snapshot hoặc source được chủ sở hữu cho phép phân phối.
2. Đặt HTML snapshot trong `snapshot/`.
3. Đặt các bundle trình duyệt trong `snapshot/chunks/`.
4. Đặt tài liệu kiểm kê đã làm sạch trong `docs/`.
5. Không đưa thư mục `.git/` lồng bên trong, file môi trường, token, cookie, credentials hoặc dữ liệu người dùng vào repository.
6. Không thêm danh sách đường dẫn quản trị hay thông tin có thể hỗ trợ truy cập trái phép.
7. Giữ nguyên LICENSE và attribution của mọi thư viện/SDK bên thứ ba.
