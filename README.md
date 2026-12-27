[![Featured on Chợ Dev](https://chodev.pro/api/badges/chodev?theme=light)](https://chodev.pro/p/chodev?utm_source=chodev_badge&utm_medium=readme&utm_campaign=featured_on_chodev&ref=badge-chodev)

# chodev.pro — Research Archive

> Tài liệu nghiên cứu và lưu trữ các thành phần Chợ Dev được chia sẻ cho repository này.

## Phạm vi

Repository này ghi lại các tài liệu và thành phần kỹ thuật được cung cấp để nghiên cứu. Gói thu thập ban đầu gồm HTML đã render, các JavaScript chunks phía trình duyệt và dữ liệu mô tả trang.

**Lưu ý:** JavaScript chunks là mã frontend đã build, không phải source TypeScript/React nguyên bản và cũng không chứa backend server. Không nên mô tả snapshot này là toàn bộ mã nguồn của chodev.pro.

## Cấu trúc

```text
.
├── README.md
├── NOTICE.md
└── docs/
    ├── overview.md
    ├── repository-structure.md
    └── source-inventory.md
```

## Tích hợp huy hiệu Featured on Chợ Dev

### HTML — iframe

```html
<iframe
  src="https://chodev.pro/embed/badge/chodev?theme=light"
  width="250"
  height="54"
  frameborder="0"
  scrolling="no"
  loading="lazy"
  referrerpolicy="origin"
  allowtransparency="true"
  style="border:none; overflow:hidden; border-radius:14px; background:transparent;"
  title="Featured on Chợ Dev"
>
  <a href="https://chodev.pro/p/chodev?utm_source=chodev_badge&utm_medium=website&utm_campaign=featured_on_chodev&ref=badge-chodev" target="_blank" rel="noopener">Featured on Chợ Dev</a>
</iframe>
```

### HTML — interactive embed

```html
<div class="chodev-badge" data-chodev-badge="chodev" data-theme="light">
  <a href="https://chodev.pro/p/chodev?utm_source=chodev_badge&utm_medium=website&utm_campaign=featured_on_chodev&ref=badge-chodev" target="_blank" rel="noopener">Featured on Chợ Dev</a>
</div>
<script async src="https://chodev.pro/embed/badge.js"></script>
```

### React — iframe

```jsx
<iframe
  src="https://chodev.pro/embed/badge/chodev?theme=light"
  width={250}
  height={54}
  loading="lazy"
  referrerPolicy="origin"
  allowTransparency={true}
  style={{ border: 'none', overflow: 'hidden', borderRadius: '14px', background: 'transparent' }}
  title="Featured on Chợ Dev"
>
  <a href="https://chodev.pro/p/chodev?utm_source=chodev_badge&utm_medium=react&utm_campaign=featured_on_chodev&ref=badge-chodev" target="_blank" rel="noopener">Featured on Chợ Dev</a>
</iframe>
```

### Markdown — GitHub README

```md
[![Featured on Chợ Dev](https://chodev.pro/api/badges/chodev?theme=light)](https://chodev.pro/p/chodev?utm_source=chodev_badge&utm_medium=readme&utm_campaign=featured_on_chodev&ref=badge-chodev)
```

## Thành phần được ghi nhận

- **Frontend snapshot:** HTML và các bundle JavaScript phía client trong gói thu thập.
- **Tài liệu:** ghi chú về phạm vi, cấu trúc và nguồn gốc của các thành phần.

Các bản capture thô, danh sách endpoint nội bộ/quản trị, dữ liệu cấu hình, file môi trường và metadata Git không được đưa vào repository công khai.

## Sử dụng an toàn

- Chỉ sử dụng và phân phối những thành phần nằm trong phạm vi được chủ sở hữu cho phép.
- Không thử truy cập endpoint quản trị hoặc dữ liệu người dùng.
- Không commit API keys, tokens, cookies, credentials, dữ liệu cá nhân hoặc cấu hình riêng tư.
- Không dùng snapshot để giả mạo dịch vụ hoặc gây tải lên hệ thống thật.

## Trạng thái

Đây là kho tài liệu/snapshot nghiên cứu, không phải bản build có thể triển khai thành website hoàn chỉnh. Chưa có backend source hoặc hướng dẫn deploy chính thức.
