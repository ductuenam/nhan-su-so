---
name: mo-hinh-tai-chinh-va-dong-tien
description: Dựng mô hình tài chính đơn giản cho doanh nghiệp nhỏ, gồm giá vốn, lãi trên mỗi đơn vị, biên lợi nhuận, điểm hòa vốn, tách số có và chưa VAT, đối chiếu lợi nhuận trên giấy với dòng tiền thật, và 3 kịch bản (thận trọng, cơ sở, thuận lợi) khác nhau ở biến đầu vào thật. Dùng khi Anh/Chị nói "tính điểm hòa vốn", "giá bán thế này lãi bao nhiêu", "dòng tiền 3 tháng tới", "có nên giảm giá không". Không khuyên mua bán chứng khoán hay tiền số, không chuyển tiền.
metadata:
  nguon: nhan-su-so
  phien_ban: 1.0.0
---

# Mô hình tài chính và dòng tiền

## 1. Khi nào gọi
Cần tính lãi lỗ cho sản phẩm hoặc gói dịch vụ, điểm hòa vốn, hoặc dự báo tiền mặt vài tháng tới.

## 2. Đọc từ đâu trong bộ não
Ngăn `02` (giá bán, gói); `09_CONG_VIEC_VA_LICH/SO_THU_CHI.md` (thu chi thực tế, nếu có); tệp chi phí Anh/Chị đưa. Cần tối thiểu: giá bán (có hay chưa VAT), giá vốn hoặc chi phí biến đổi cho mỗi đơn vị, chi phí cố định theo tháng, và (nếu dự báo tiền) số tiền mặt đầu kỳ cùng lịch thu chi lớn. Thiếu thì hỏi, không đoán.

## 3. Các bước
1. **Khóa số liệu:** lập bảng đầu vào, mỗi số ghi nguồn (từ bộ não, từ Anh/Chị nói, hay giả định). Đơn vị VNĐ, tháng nào.
2. **Tách VAT:** giá chưa VAT bằng giá có VAT chia (1 cộng thuế suất). Tính lãi trên giá chưa VAT.
3. **Lãi đơn vị:** lãi gộp mỗi đơn vị bằng giá bán (chưa VAT) trừ chi phí biến đổi; biên lãi gộp bằng lãi gộp chia giá bán.
4. **Điểm hòa vốn:** số đơn vị cần bán bằng chi phí cố định chia lãi gộp mỗi đơn vị. Quy ra doanh thu và số đơn mỗi ngày hay mỗi tuần để dễ hình dung.
5. **Dòng tiền thật:** lập bảng theo tháng: tiền vào (khi khách THỰC TRẢ, không phải khi bán), tiền ra (khi THỰC CHI), số dư cuối. Chỉ rõ tháng đầu tiên số dư âm (nếu có) và vì sao. Phân biệt với lợi nhuận trên giấy.
6. **Ba kịch bản:** thận trọng, cơ sở, thuận lợi; khác nhau ở biến thật (số đơn bán, giá, tỷ lệ khách trả chậm). Ghi rõ biến nào đổi và đổi bao nhiêu, không đổi tất cả lung tung.
7. **Cảnh báo:** giá bán thấp hơn giá vốn; hòa vốn xa hơn khả năng bán thực tế; tiền mặt không đủ qua tháng nào.
8. **Gắn nhãn:** mỗi con số là `SỐ LIỆU THẬT` (Anh/Chị cung cấp), `TÍNH RA` hay `GIẢ ĐỊNH`.

## 4. Đầu ra và luật cấm
- Đầu ra: `10_NHAN_SU_SO/ket-qua/yyyy-mm-dd_mo-hinh-tai-chinh-<ten>.md` gồm: bảng đầu vào có nhãn, lãi đơn vị, hòa vốn, bảng dòng tiền, 3 kịch bản, cảnh báo, điều cần Anh/Chị xác nhận.
- Không bịa số liệu để cho đủ bảng. Không chuyển tiền, không duyệt chi.
- Không khuyên mua bán cổ phiếu, tiền số, vay đầu tư.
- Ghi rõ: đây là bản tính từ số liệu Anh/Chị cung cấp, không phải tư vấn tài chính hay thuế chính thức.
