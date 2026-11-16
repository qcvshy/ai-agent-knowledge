# AI Agent Knowledge

Kho kiến thức chắt lọc từ các bài viết của chuyên gia, phục vụ việc sử dụng AI và Agent hiệu quả hơn.

## Mục đích

- Thu thập kiến thức thực tiễn, đã được kiểm chứng từ các bài viết của chuyên gia về AI/Agent.
- Chắt lọc thành các ghi chú ngắn gọn, dùng được ngay — không sao chép nguyên văn bài viết.
- Mỗi ghi chú ghi rõ nguồn, để tra cứu lại khi cần.

## Nguyên tắc chắt lọc

1. **Ngắn gọn, dùng được ngay**: chỉ giữ ý chính và cách áp dụng, bỏ phần lan man.
2. **Ghi rõ nguồn**: mỗi ghi chú có link bài gốc, tác giả, ngày đọc.
3. **Phân biệt thực tế và suy luận**: ghi rõ đâu là ý của tác giả, đâu là nhận xét thêm.
4. **Cập nhật, không xóa lịch sử**: kiến thức cũ vẫn giữ lại, ghi chú khi có thông tin mới hơn.

## Cấu trúc

```
├── guides/     # Các hướng dẫn đã chắt lọc, gom theo chủ đề
├── articles/   # Ghi chú theo từng bài viết gốc
├── templates/  # Mẫu ghi chú chuẩn cho bài mới
└── README.md
```

## Cách thêm kiến thức mới

1. Đọc bài gốc, ghi lại ý chính và cách áp dụng.
2. Tạo file mới trong `articles/` theo mẫu trong `templates/`.
3. Nếu ý đó thuộc một chủ đề đã có, bổ sung vào file tương ứng trong `guides/`.
4. Commit với thông điệp nêu rõ nguồn và chủ đề.
