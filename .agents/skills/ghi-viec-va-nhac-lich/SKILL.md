---
name: ghi-viec-va-nhac-lich
description: Ghi công việc, lịch hẹn, nhắc việc và nhật ký vào sổ trong 09_CONG_VIEC_VA_LICH của bộ não, và trả lời "hôm nay hay tuần này tôi có việc gì". Dùng khi Anh/Chị nói "Ghi việc ...", "Nhắc tôi ... lúc ...", "Hôm nay tôi có việc gì?", "Tuần này có gì?", "Xong việc V-...", "Ghi nhật ký ...". Đổi "thứ 6 tuần sau" ra ngày cụ thể giờ Việt Nam, đọc lại để Anh/Chị xác nhận rồi mới ghi; có công cụ Google Calendar thì hỏi một câu có muốn thêm để điện thoại nhắc đúng giờ.
metadata:
  nguon: nhan-su-so
  phien_ban: 1.0.1
---

# Ghi việc và nhắc lịch

## 1. Khi nào gọi
| Anh/Chị nói | Em làm |
|---|---|
| "Ghi việc: ..." | thêm dòng vào `SO_VIEC.md` |
| "Nhắc tôi ... lúc ..." / "Hẹn ... ngày ..." | thêm dòng vào `LICH_HEN.md` |
| "Hôm nay / tuần này / ngày mai tôi có việc gì?" | đọc và liệt kê |
| "Xong việc V-..." / "Xong việc <tên>" | đổi trạng thái thành Xong |
| "Hủy việc ..." | đổi trạng thái thành Hủy (không xóa dòng) |
| "Ghi nhật ký: ..." | thêm gạch đầu dòng vào `NHAT_KY.md` |

Quy ước chọn sổ: việc có NGÀY GIỜ HẸN cụ thể (gọi lại lúc 9 giờ, họp 3 giờ chiều) chỉ ghi vào `LICH_HEN.md`. Việc chỉ có hạn (làm xong trước thứ 6) hoặc không có giờ thì ghi vào `SO_VIEC.md`. Không ghi trùng một việc vào cả hai sổ, trừ khi Anh/Chị bảo.

## 2. Đọc từ đâu trong bộ não
Chỉ ba tệp trong `09_CONG_VIEC_VA_LICH/`: `SO_VIEC.md`, `LICH_HEN.md`, `NHAT_KY.md`. Không cần đọc ngăn khác. Tệp nào chưa có thì tạo đúng khuôn ở mục 3 rồi mới ghi. Thư mục `09_CONG_VIEC_VA_LICH/` chưa có thì tạo.

## 3. Khuôn cố định (không đổi tên cột, không đổi thứ tự cột)
`SO_VIEC.md`:
```
# SỔ VIỆC
| Mã | Việc | Hạn | Ưu tiên | Trạng thái | Nhóm/Dự án | Ghi chú |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
```
Mã dạng `V-yyyymmdd-nn` (ngày tạo, nn là số thứ tự trong ngày, 01, 02...). Hạn dạng `yyyy-mm-dd` (để trống nếu không có). Ưu tiên: Cao, Vừa, Thấp (mặc định Vừa). Trạng thái chỉ được là: `Chưa làm`, `Đang làm`, `Xong`, `Hủy`.

`LICH_HEN.md`:
```
# LỊCH HẸN
| Mã | Ngày | Giờ | Việc | Nhắc trước | Google Calendar | Ghi chú |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
```
Mã dạng `L-yyyymmdd-nn` (ngày của LỊCH HẸN, tức cột Ngày, không phải ngày tạo). Ngày `yyyy-mm-dd`, giờ `HH:MM` 24 giờ. Nhắc trước ví dụ `30 phút`, `1 giờ`, `1 ngày` (mặc định 30 phút). Cột Google Calendar chỉ là `Chưa` hoặc `Đã thêm`.

`NHAT_KY.md`:
```
# NHẬT KÝ
### yyyy-mm-dd
- nội dung
```
Mỗi ngày một mục `### yyyy-mm-dd`; cùng ngày thì thêm gạch đầu dòng vào mục có sẵn. Mục mới thêm vào CUỐI tệp, theo thứ tự thời gian.

## 4. Các bước
1. **Biết hôm nay là ngày nào.** Lấy ngày giờ hiện tại theo giờ Việt Nam (UTC+7). Không chắc ngày hôm nay thì hỏi Anh/Chị.
2. **Đổi lời nói thành ngày cụ thể.** "Thứ 6 tuần này", "thứ 6 tuần sau", "mai", "cuối tháng", "9 giờ sáng" đổi thành ngày `yyyy-mm-dd` và giờ `HH:MM`. Quy ước: tuần bắt đầu từ thứ 2; "thứ 6 tuần này" là thứ 6 của tuần chứa hôm nay (nếu đã qua thì hỏi lại). Ghi thứ trong tuần khi đọc lại.
3. **Đọc lại một câu để xác nhận, rồi mới ghi.** Ví dụ: "Em ghi lịch: thứ Sáu 13/12/2026, 09:00, gọi lại chị Lan, nhắc trước 30 phút. Đúng chưa Anh/Chị?" Anh/Chị nói đúng, ừ, ok, ghi đi thì ghi. Việc đơn giản và rõ ràng thì có thể gộp xác nhận với kết quả: ghi xong đọc lại ngay và nói "sai thì Anh/Chị nói em sửa".
4. **Ghi.** Thêm dòng vào cuối bảng, giữ nguyên mọi dòng khác. Sửa trạng thái thì chỉ sửa đúng dòng đó. Không xóa dòng nào. Việc trùng (cùng tên, cùng hạn) thì hỏi có phải việc cũ không.
5. **Việc có giờ cụ thể (lịch hẹn).** Ghi vào `LICH_HEN.md` với Google Calendar = `Chưa`. Sau đó, CHỈ KHI phiên này có công cụ Google Calendar, hỏi đúng một câu: "Anh/Chị có muốn thêm vào Google Calendar để điện thoại nhắc đúng giờ không?"
   - Đồng ý: tìm trước trong lịch sự kiện có dấu `BONAO:<mã>` (mã là mã lịch, ví dụ `BONAO:L-20261211-01`) để không tạo trùng. Chưa có thì tạo sự kiện, mô tả có dòng `BONAO:<mã>`, rồi sửa cột Google Calendar của dòng đó thành `Đã thêm`.
   - Không đồng ý: giữ `Chưa`, không hỏi lại.
   - KHÔNG có công cụ Google Calendar: không hỏi câu trên. Nói rõ: "Bộ não chỉ ghi sổ, em chưa tự nhắc được. Anh/Chị mở Claude hỏi 'hôm nay có việc gì' là em đọc sổ và nhắc."
6. **Trả lời "hôm nay / tuần này có việc gì".** Đọc `LICH_HEN.md` (ngày trong khoảng) và `SO_VIEC.md` (hạn trong khoảng, hoặc quá hạn, trạng thái chưa Xong, chưa Hủy). Trình bày theo giờ, nhóm: "Lịch hẹn", "Việc đến hạn", "Việc quá hạn". Không có gì thì nói "hôm nay trống". Cuối thêm một câu gợi ý việc nên làm trước, nêu lý do.
7. **Xong việc.** Tìm theo mã hoặc tên. Có nhiều dòng khớp thì liệt kê hỏi dòng nào. Đổi Trạng thái thành `Xong`, thêm vào Ghi chú ngày xong. Có thể ghi thêm một dòng nhật ký nếu Anh/Chị muốn.
8. **Ghi nhật ký.** Thêm đúng ngày hôm nay, giữ nguyên lời Anh/Chị, sửa chính tả nhẹ thôi.

## 5. Đầu ra và luật cấm
- Đầu ra: sổ đã cập nhật đúng khuôn, một câu báo lại đã ghi gì (mã, ngày giờ), không in cả sổ.
- Không đổi khuôn bảng, không đổi tên cột, không thêm cột. Trạng thái và cột Google Calendar chỉ dùng đúng giá trị cho phép.
- Không xóa dòng nào. Hủy thì đổi trạng thái thành `Hủy`.
- Không tự đoán ngày giờ khi Anh/Chị nói mơ hồ ("hôm nào đó", "sáng mai" mà không rõ ngày hôm nay). Hỏi lại một câu.
- Không ghi mật khẩu, số tài khoản, số thẻ vào sổ. Gặp thì nhắc Anh/Chị giữ ở nơi an toàn.
- Không tự gửi tin nhắn hay thư cho ai thay Anh/Chị. "Nhắc tôi" là nhắc Anh/Chị, không phải nhắn người khác.
- Chưa làm (ghi chú nâng cao): bản tin sáng tự chạy mỗi ngày. Hiện chỉ nhắc khi Anh/Chị mở Claude và hỏi.
