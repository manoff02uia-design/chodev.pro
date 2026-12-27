# Kiểm kê gói nguồn được cung cấp

## Tổng quan

Gói `chodev_recon.tar.gz` có 234 mục, gồm 205 file và 29 thư mục.

Các nhóm nội dung được nhận diện:

- HTML snapshot.
- 107 JavaScript chunks phía trình duyệt.
- Tệp văn bản/manifest phục vụ mô tả và kiểm kê.
- SDK TypeScript `@chodev/analytics`.
- Một số tệp log và metadata phục vụ quá trình thu thập.

## Phân loại

| Nhóm | Cách xử lý |
|---|---|
| HTML và JavaScript frontend | Chỉ bổ sung khi xác nhận quyền phân phối và đã rà soát nội dung |
| SDK analytics | Tham chiếu repository gốc; giữ nguyên MIT License |
| Tệp log/recon | Không đưa nguyên bản lên repo công khai |
| Danh sách endpoint nhạy cảm | Không công khai |
| File môi trường, keys, metadata Git | Không công khai |
| Dữ liệu người dùng/credentials | Không lưu trữ hoặc phát tán |

## Giới hạn kiểm tra

Đây là kiểm kê cấu trúc tĩnh của archive. Chưa xác minh tính đầy đủ của source gốc, chưa build lại ứng dụng và chưa xác nhận snapshot có thể chạy độc lập.
