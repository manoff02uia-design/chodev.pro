# chodev.pro — Research Archive

> Tài liệu nghiên cứu và lưu trữ các thành phần Chợ Dev được chia sẻ cho repository này.

## Phạm vi

Repository này ghi lại các tài liệu và thành phần kỹ thuật được cung cấp để nghiên cứu. Gói thu thập ban đầu gồm HTML đã render, các JavaScript chunks phía trình duyệt, dữ liệu mô tả trang và một bản SDK TypeScript.

**Lưu ý:** JavaScript chunks là mã frontend đã build, không phải source TypeScript/React nguyên bản và cũng không chứa backend server. Không nên mô tả snapshot này là toàn bộ mã nguồn của chodev.pro.

## Cấu trúc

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

## Thành phần được ghi nhận

- **Frontend snapshot:** HTML và các bundle JavaScript phía client trong gói thu thập.
- **SDK:** `@chodev/analytics`, SDK TypeScript đa nền tảng cho Web, React, Next.js và React Native.
- **Tài liệu:** ghi chú về phạm vi, cấu trúc và nguồn gốc của các thành phần.

Các bản capture thô, danh sách endpoint nội bộ/quản trị, dữ liệu cấu hình, file môi trường và metadata Git không được đưa vào repository công khai.

## SDK

Mã nguồn SDK có repository công khai riêng:
[ chodevpro/chodev_analytis ](https://github.com/chodevpro/chodev_analytis)

SDK khai báo giấy phép MIT trong repository gốc. Hãy giữ nguyên LICENSE và attribution khi sử dụng hoặc phân phối SDK.

## Sử dụng an toàn

- Chỉ sử dụng và phân phối những thành phần nằm trong phạm vi được chủ sở hữu cho phép.
- Không thử truy cập endpoint quản trị hoặc dữ liệu người dùng.
- Không commit API keys, tokens, cookies, credentials, dữ liệu cá nhân hoặc cấu hình riêng tư.
- Không dùng snapshot để giả mạo dịch vụ hoặc gây tải lên hệ thống thật.

## Trạng thái

Đây là kho tài liệu/snapshot nghiên cứu, không phải bản build có thể triển khai thành website hoàn chỉnh. Chưa có backend source hoặc hướng dẫn deploy chính thức.
