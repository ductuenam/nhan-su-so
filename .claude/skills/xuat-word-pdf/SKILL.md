---
name: xuat-word-pdf
description: Xuất tài liệu đã soạn ra tệp Word (.docx) hoặc PDF trình bày chuẩn khổ A4 (lề, phông chữ hỗ trợ tiếng Việt, đề mục có thứ bậc, mục lục tự động cho tài liệu dài, bảng, đầu trang chân trang). Cần máy có Python; chưa có thì xuất .md hoặc .html để Anh/Chị mở bằng Word hay trình duyệt rồi lưu PDF. Dùng khi Anh/Chị nói "xuất ra Word", "làm thành PDF", "định dạng cho đẹp để in". Không ghi đè tài liệu đang dùng.
metadata:
  nguon: nhan-su-so
  phien_ban: 1.0.0
---

# Xuất Word và PDF

## 1. Khi nào gọi
Có một tài liệu đã soạn xong (thường ở `10_NHAN_SU_SO/ket-qua/`) và Anh/Chị muốn bản Word hoặc PDF để in, gửi.

## 2. Đọc từ đâu trong bộ não
Tệp nguồn Anh/Chị chỉ. Tên công ty, người ký, địa chỉ lấy ở ngăn `01` nếu cần. Thiếu thông tin pháp nhân, số liệu, người ký thì để chỗ trống đánh dấu và hỏi Anh/Chị, không tự bịa.

## 3. Các bước
1. **Kiểm tra có Python không.** Chạy lệnh kiểm tra phiên bản (`python --version`, Windows có thể là `py --version`, Mac `python3 --version`). Có Python thì thử thư viện `python-docx` (Word). Chưa có thư viện: hỏi Anh/Chị có đồng ý cài không (lệnh `pip install python-docx`); không đồng ý thì sang bước 5.
2. **Quy chuẩn trình bày:** khổ A4; lề trên 2 cm, dưới 2 cm, trái 3 cm (nếu đóng gáy), phải 2 cm (hoặc 2,5 cm đều nếu không đóng gáy); phông có đủ dấu tiếng Việt (Times New Roman hoặc Arial), cỡ 12 cho nội dung; đề mục cấp 1, 2, 3 theo thứ bậc, không nhảy cấp; tài liệu trên 5 trang có mục lục tự động; bảng có dòng tiêu đề; số trang ở chân trang.
3. **Xuất Word:** đọc tệp `.md` nguồn, dựng tệp `.docx` đúng quy chuẩn, ghi ra tệp MỚI `10_NHAN_SU_SO/ket-qua/yyyy-mm-dd_<ten>.docx`. Không ghi đè tệp có sẵn; trùng tên thì thêm số.
4. **Xuất PDF:** cách chắc nhất là Anh/Chị mở `.docx` bằng Word rồi chọn Lưu thành PDF. Nếu máy có sẵn công cụ chuyển đổi (ví dụ LibreOffice) thì dùng sau khi hỏi Anh/Chị.
5. **Không có Python hoặc Anh/Chị không muốn cài:** xuất `.html` có định dạng đẹp (một tệp, kiểu chữ rõ, lề in A4) hoặc giữ `.md`. Hướng dẫn: mở `.html` bằng trình duyệt, chọn In, rồi chọn "Lưu thành PDF".
6. **Kiểm lại:** mở tệp vừa xuất, kiểm tra tiếng Việt không lỗi dấu, bảng không vỡ, mục lục đủ, không còn ký tự lạ.

## 4. Đầu ra và luật cấm
- Đầu ra: tệp mới `.docx` hoặc `.pdf` hoặc `.html` trong `10_NHAN_SU_SO/ket-qua/`, và một câu báo cách đã xuất.
- Không cài phần mềm khi chưa hỏi. Không ghi đè tệp có sẵn. Không tự gửi tệp cho ai.
- Không sửa nội dung tài liệu khi xuất; muốn sửa thì quay lại `soan-tai-lieu`.
