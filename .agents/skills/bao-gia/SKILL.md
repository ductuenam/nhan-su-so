---
name: bao-gia
description: Lập báo giá cho khách theo đúng bảng giá trong bộ não. Hỏi đủ thông tin (khách, hạng mục, số lượng, thời gian, có VAT hay không, ưu đãi được phép), tính tiền từng dòng theo bảng giá ngăn 02, rồi điền mẫu báo giá để Anh/Chị gửi. Dùng khi Anh/Chị nói "báo giá cho khách ...", "lập báo giá ...", "khách hỏi giá ...". Không bịa giá, không tự giảm giá, không tự gửi.
metadata:
  nguon: nhan-su-so
  phien_ban: 1.0.0
---

# Báo giá

## 1. Khi nào gọi
Khách hỏi giá hoặc Anh/Chị cần một bản báo giá chính thức có tính tiền.

## 2. Đọc từ đâu trong bộ não
`02_SAN_PHAM_VA_BANG_GIA` là nguồn DUY NHẤT cho đơn giá, gói, điều kiện thanh toán, ưu đãi, hiệu lực báo giá. Thông tin công ty (tên, địa chỉ, người liên hệ) lấy ở ngăn `01`. Giọng văn ngăn `04`. Ngăn `02` trống hoặc không có hạng mục khách hỏi thì dừng và hỏi Anh/Chị, không tự đặt giá.

## 3. Các bước
1. **Hỏi cho đủ** (hỏi một lượt, tối đa 5 câu, bỏ câu nào đã biết): tên khách và người nhận; hạng mục khách cần; số lượng hoặc thời gian; đơn giá đã gồm hay chưa gồm VAT và có xuất hóa đơn không; có ưu đãi nào Anh/Chị đã cho phép áp dụng không; ngày báo giá và thời hạn hiệu lực (nếu ngăn `02` chưa ghi).
2. **Tra bảng giá:** với mỗi hạng mục, chép nguyên đơn giá từ ngăn `02` và ghi tên mục đã tra. Hạng mục không có trong bảng thì đánh dấu `CHƯA CÓ GIÁ, Anh/Chị cần cho giá`, không đưa vào tổng.
3. **Tính tiền:** thành tiền bằng đơn giá nhân số lượng; cộng ra tổng; áp ưu đãi chỉ khi ngăn `02` ghi rõ điều kiện và khách đủ điều kiện; tính VAT theo tỷ lệ Anh/Chị cho biết. Tính hai lần, ghi cách tính từng dòng. Đơn vị VNĐ, định dạng có dấu chấm ngăn hàng nghìn.
4. **Điền mẫu:**
```
BÁO GIÁ
Ngày: yyyy-mm-dd        Có hiệu lực đến: yyyy-mm-dd
Kính gửi: <tên khách>
Từ: <tên Anh/Chị hoặc công ty>

| STT | Hạng mục | Số lượng | Đơn giá | Thành tiền |
| :-- | :-- | :-- | :-- | :-- |
| 1 | ... | ... | ... | ... |

Tạm tính: ...
Ưu đãi: ... (nếu có, ghi căn cứ)
VAT (...%): ...
TỔNG CỘNG: ...

Điều kiện thanh toán: (chép từ ngăn 02, chưa có thì để "Anh/Chị bổ sung")
Chính sách đổi trả, bảo hành: (chép từ ngăn 02, chưa có thì bỏ trống)
Liên hệ: ...
```
5. **Rà lại:** tổng khớp phép tính; mọi đơn giá khớp ngăn `02`; không có chỗ trống chưa nói rõ với Anh/Chị.

## 4. Đầu ra và luật cấm
- Đầu ra: `10_NHAN_SU_SO/ket-qua/yyyy-mm-dd_bao-gia-<khach>.md` kèm mục "Anh/Chị cần quyết" (hạng mục chưa có giá, ưu đãi ngoài bảng). Đầu tệp ghi "NHÁP, chưa gửi".
- Không bịa giá, không làm tròn có lợi cho ai, không tự giảm giá, không tự thêm phí.
- Không tự gửi cho khách. Anh/Chị kiểm tra rồi tự gửi.
