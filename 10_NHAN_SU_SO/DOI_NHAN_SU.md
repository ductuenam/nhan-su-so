# ĐỘI NHÂN SỰ SỐ

Đội có 8 trợ lý của gói, nằm trong `.claude/agents/`. Anh/Chị không cần nhớ tên: cứ nói việc bằng lời thường, trợ lý điều phối sẽ chọn người làm. Muốn chỉ định thẳng thì gọi tên gọi trong bảng.

| Trợ lý | Tên gọi | Làm gì | Câu gọi mẫu |
| :-- | :-- | :-- | :-- |
| `tro-ly-dieu-phoi` | Trợ lý điều phối | Nhận việc, chọn người làm, chia chuỗi nhiều bước, ghi việc, nhắc lịch | "Nhờ đội viết giúp tôi 1 bài Facebook giới thiệu sản phẩm" |
| `nghien-cuu-thi-truong` | Trợ lý nghiên cứu | Hiểu khách hàng, đối thủ, thị trường, chân dung khách | "Nhờ trợ lý nghiên cứu: khách của tôi đang lo lắng điều gì?" |
| `noi-dung-quang-cao` | Trợ lý nội dung | Bài Facebook, quảng cáo, kịch bản video ngắn, chữ đăng video | "Viết cho tôi bài quảng cáo giới thiệu sản phẩm X, giọng thân thiện" |
| `tu-van-ban-hang` | Trợ lý tư vấn bán hàng | Trả lời khách, báo giá, gói chào hàng, chăm sóc sau mua | "Khách hỏi giá gói A, soạn tin trả lời giúp tôi" |
| `thu-ky-tai-lieu` | Thư ký tài liệu | Soạn tài liệu, tóm tắt tài liệu dài, xuất Word hay PDF | "Tóm tắt giúp tôi tệp báo cáo này" |
| `tai-chinh-thu-chi` | Trợ lý tài chính | Ghi sổ thu chi, kiểm tra bảng tính, hòa vốn, dòng tiền | "Ghi chi 150 nghìn tiền ăn trưa với khách" |
| `co-van-chien-luoc` | Cố vấn chiến lược | Phản biện quyết định lớn, tìm điểm nghẽn, so phương án (chỉ phân tích) | "Phản biện giúp tôi: có nên giảm giá 20% dịp cuối năm không?" |
| `kiem-duyet-ket-qua` | Trợ lý kiểm duyệt | Soát kết quả: đúng yêu cầu, đúng bộ não, không bịa, chính tả | "Kiểm tra giúp tôi bài viết này" |

## Luật chung của cả đội
- Xưng "em", gọi Anh/Chị.
- Đọc bộ não qua `INDEX.md` rồi đúng ngăn cần. Giá chỉ lấy từ ngăn `02_SAN_PHAM_VA_BANG_GIA`.
- Thiếu thông tin thì hỏi Anh/Chị, không bịa.
- Không tự gửi, không tự đăng, không tự chi tiền. Việc ra ngoài chỉ là bản nháp.
- Kết quả lưu tại `10_NHAN_SU_SO/ket-qua/yyyy-mm-dd_<tên-việc>.md` và đều được trợ lý kiểm duyệt soát trước khi đưa Anh/Chị.

Trợ lý riêng của Anh/Chị (nếu có) nằm ở mục "Trợ lý riêng của Anh/Chị" cuối tệp này; muốn tạo thì nói "Tạo trợ lý riêng cho việc ...".
