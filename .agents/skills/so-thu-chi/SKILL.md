---
name: so-thu-chi
description: Ghi thu chi cá nhân hoặc doanh nghiệp vào sổ SO_THU_CHI.md trong 09_CONG_VIEC_VA_LICH, đúng khuôn bảng cố định, và tổng hợp theo ngày, tháng, nhóm khi Anh/Chị hỏi. Dùng khi Anh/Chị nói "ghi chi ...", "ghi thu ...", "hôm nay tôi chi ...", "nhận được ...", "tháng này thu chi bao nhiêu", "chi cho ăn uống tháng này". Đọc lại để xác nhận trước khi ghi, không xóa dòng cũ.
metadata:
  nguon: nhan-su-so
  phien_ban: 1.0.0
---

# Sổ thu chi

## 1. Khi nào gọi
Anh/Chị nói một khoản thu hay chi (đã xảy ra) hoặc hỏi tổng hợp thu chi.

## 2. Đọc từ đâu trong bộ não
Chỉ `09_CONG_VIEC_VA_LICH/SO_THU_CHI.md`. Chưa có thì tạo thư mục và tệp với khuôn:
```
# SỔ THU CHI
| Ngày | Thu/Chi | Số tiền | Nhóm | Nội dung | Ghi chú |
| :-- | :-- | :-- | :-- | :-- | :-- |
```
Ngày `yyyy-mm-dd` (giờ Việt Nam); Thu/Chi chỉ là `Thu` hoặc `Chi`; Số tiền là số VNĐ có dấu chấm ngăn nghìn (ví dụ `1.500.000`); Nhóm theo danh sách dưới.

## 3. Các bước
1. **Nhận khoản:** lấy ngày (mặc định hôm nay nếu Anh/Chị không nói), thu hay chi, số tiền, nội dung. Hiểu cách nói tắt: "50k" là 50.000, "2 triệu rưỡi" là 2.500.000, "1tr2" là 1.200.000. Nếu số tiền mơ hồ thì hỏi lại.
2. **Chọn nhóm.** Chi: Ăn uống, Đi lại, Nhà cửa, Học tập, Sức khỏe, Giải trí, Quảng cáo, Nguyên vật liệu, Lương, Thuê, Phần mềm, Thuế phí, Khác. Thu: Bán hàng, Dịch vụ, Lương, Khác. Dùng nhóm Anh/Chị đã dùng trong sổ nếu có; chưa rõ thì chọn "Khác" và hỏi.
3. **Đọc lại để xác nhận một câu:** "Em ghi: Chi 150.000 nhóm Ăn uống ngày 2026-12-11, trưa với khách. Đúng chưa Anh/Chị?" Đúng thì ghi. Nhiều khoản cùng lúc thì liệt kê hết, xác nhận một lần.
4. **Ghi:** thêm dòng vào cuối bảng. Sửa nhầm thì không xóa dòng; thêm dòng mới ngược dấu với Ghi chú "sửa dòng ngày ...".
5. **Tổng hợp khi được hỏi:** đọc sổ, cộng Thu, cộng Chi, chênh lệch, 3 nhóm chi lớn nhất, so với kỳ trước nếu có dữ liệu. Nói rõ kỳ nào, bao nhiêu dòng đã cộng.

## 4. Đầu ra và luật cấm
- Đầu ra: sổ đã cập nhật đúng khuôn; một câu báo lại dòng vừa ghi; tổng hợp ngắn khi được hỏi.
- Không đổi khuôn bảng, không xóa dòng, không ghi khoản Anh/Chị chưa nói.
- Không ghi số tài khoản đầy đủ, mật khẩu, mã OTP. Nếu cần ghi tài khoản thì chỉ 4 số cuối.
- Không chuyển tiền, không thao tác ngân hàng. Đây chỉ là sổ ghi chép, không phải sổ kế toán chính thức.
