# Nhân sự số: đội 8 trợ lý cho Bộ Não AI

Gói này thêm vào thư mục Bộ Não AI của Anh/Chị một đội 8 trợ lý và 18 kỹ năng làm việc hằng ngày: nghiên cứu khách hàng, viết nội dung, tư vấn và báo giá, soạn tài liệu, ghi thu chi, phản biện quyết định, kiểm duyệt kết quả, và một trợ lý điều phối để Anh/Chị chỉ cần nói việc bằng lời thường. Có cả ghi việc và nhắc lịch cho công việc đời thường.

## Cài đặt
Dán câu lệnh trong [CAU_LENH_CAI.md](CAU_LENH_CAI.md) vào Claude, trong thư mục Bộ Não của Anh/Chị. Chạy lại là cập nhật.

## Đội gồm
| Trợ lý | Việc chính |
| :-- | :-- |
| Trợ lý điều phối | Nhận việc, giao đúng người, chia chuỗi, ghi việc, nhắc lịch |
| Trợ lý nghiên cứu | Khách hàng, đối thủ, thị trường |
| Trợ lý nội dung | Bài Facebook, quảng cáo, kịch bản và chữ đăng video |
| Trợ lý tư vấn bán hàng | Trả lời khách, báo giá, gói bán |
| Thư ký tài liệu | Soạn, tóm tắt, xuất Word hoặc PDF |
| Trợ lý tài chính | Sổ thu chi, bảng tính, hòa vốn, dòng tiền |
| Cố vấn chiến lược | Phản biện quyết định lớn |
| Trợ lý kiểm duyệt | Soát kết quả trước khi đưa Anh/Chị |

## Nguyên tắc
- Trợ lý đọc bộ não của Anh/Chị, giá chỉ lấy từ ngăn `02_SAN_PHAM_VA_BANG_GIA`. Thiếu thì hỏi, không bịa.
- Trợ lý chỉ làm bản nháp. Gửi tin, đăng bài, chi tiền là quyền của Anh/Chị.
- Mỗi việc lưu thành một tệp trong `10_NHAN_SU_SO/ket-qua/`.

## Cấu trúc kho
```
.claude/agents/   8 trợ lý
.claude/skills/   18 kỹ năng (Claude)
.agents/skills/   18 kỹ năng (Antigravity)
10_NHAN_SU_SO/    hướng dẫn, đội, sổ kỹ năng, kết quả
mau/              khối chữ và sổ mẫu mà CAI_DAT.md dùng khi cài
CAI_DAT.md        các bước cài cho Claude
PHIEN_BAN.json    phiên bản gói
```
Gói dùng chung thư mục với Bộ Não (ngăn 00 đến 06 và 09) và Xưởng Video (ngăn 08 nếu có). Mỗi gói chỉ ghi phần của mình.
