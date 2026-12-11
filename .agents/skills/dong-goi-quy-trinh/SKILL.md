---
name: dong-goi-quy-trinh
description: Biến một việc Anh/Chị hay làm thành quy trình viết ra giấy và một kỹ năng Claude dùng lại được, từ việc vừa làm xong trong cuộc trò chuyện hoặc từ các câu em hỏi lần lượt. Có thể tạo thêm trợ lý riêng cho việc đó. Dùng khi Anh/Chị nói "đóng gói việc này thành quy trình", "đóng gói cuộc trò chuyện này thành kỹ năng", "tạo kỹ năng cho việc ...", "tạo skill cho việc ...", "quy trình hóa việc ...", "sửa quy trình ...", "tạo trợ lý riêng cho ...". Kỹ năng tạo ra chỉ làm bản nháp, không tự gửi, đăng, chi tiền.
metadata:
  nguon: nhan-su-so
  phien_ban: 1.1.0
---

# Đóng gói quy trình thành kỹ năng

## 1. Khi nào gọi
- "Đóng gói việc tôi vừa làm thành một kỹ năng", "đóng gói cuộc trò chuyện này".
- "Tôi muốn quy trình hóa việc ...", "tạo kỹ năng cho việc ...", "em hỏi tôi từng câu".
- "Sửa quy trình X: ..." (sửa kỹ năng đã tạo).
- "Tạo trợ lý riêng cho ...".
Không dùng cho việc chỉ làm một lần (nhờ đội làm luôn: `giao-viec-cho-doi`) hay ghi việc, nhắc lịch.

## 2. Đọc từ đâu trong bộ não
- Cuộc trò chuyện vừa rồi (nếu Anh/Chị đã làm xong một việc ưng ý).
- `INDEX.md` để biết ngăn nào có dữ liệu việc đó cần (giá `02`, khách `03`, giọng văn `04`, quy trình `05`).
- `05_QUY_TRINH_VA_CONG_VIEC/quy-trinh/MUC_LUC.md` và `10_NHAN_SU_SO/SO_KY_NANG.md` để biết đã có gì, tránh trùng.
Kỹ năng tạo ra chỉ TRỎ đường dẫn ngăn bộ não, không chép giá hay dữ liệu vào trong kỹ năng.

## 3. Các bước
Báo tiến độ phần trăm ở đầu mỗi lượt trả lời (tối đa 4 dòng).

**Bước A. Chọn đường vào.**
- *Đường 1, có sẵn việc vừa làm:* Anh/Chị vừa làm xong việc ưng ý trong cuộc trò chuyện. Em tự rút ra: việc gì, các bước đã làm, dữ liệu đã dùng, đầu ra mẫu (chính kết quả Anh/Chị đã ưng ý), điều Anh/Chị đã sửa hay chê. Rồi chỉ hỏi những chỗ còn thiếu.
- *Đường 2, chưa có:* hỏi LẦN LƯỢT TỪNG CÂU, mỗi câu kèm một đề xuất để Anh/Chị chỉ cần nói "ừ" hoặc sửa. Tối đa 6 câu:
  1. Việc gì? (đề xuất tên gọi ngắn)
  2. Khi nào gọi? Anh/Chị thường nói câu nào? (đề xuất 2 đến 3 câu kích hoạt)
  3. Cần dữ liệu gì? Nằm ngăn nào của bộ não? (nếu ngăn đó trống, đề nghị nạp trước và nói "nạp bộ não")
  4. Các bước làm? (đề xuất 3 đến 6 bước)
  5. Đầu ra: định dạng, độ dài, lưu ở đâu? (đề xuất tệp trong `10_NHAN_SU_SO/ket-qua/`)
  6. Điều cấm? (đề xuất theo luật chung ở mục 4)

**Bước B. Đặt tên và kiểm trùng.** Tên kỹ năng: chữ thường không dấu, nối bằng gạch ngang, tối đa 64 ký tự, ví dụ `chuc-mung-sinh-nhat-khach`. Liệt kê các thư mục trong `.claude/skills/` và `.agents/skills/`; nếu đã có tên đó thì đổi tên khác (thêm hậu tố mô tả), không bao giờ ghi đè kỹ năng đang có.

**Bước C. Đọc lại và xin xác nhận (một câu).** Tóm tắt trong 6 đến 8 dòng: tên, câu kích hoạt, dữ liệu, các bước, đầu ra, điều cấm. Hỏi: "Em tạo kỹ năng này nhé?" Chưa được đồng ý thì chưa ghi tệp nào.

**Bước D. Viết quy trình cho người đọc.** Tạo `05_QUY_TRINH_VA_CONG_VIEC/quy-trinh/<tên>.md` (tạo thư mục `quy-trinh` nếu chưa có), viết bằng lời thường: mục đích, khi nào dùng, cần chuẩn bị gì, các bước, kết quả mẫu, lưu ý. Thêm một dòng vào `05_QUY_TRINH_VA_CONG_VIEC/quy-trinh/MUC_LUC.md` (tạo nếu chưa có) với khuôn `| Quy trình | Làm gì | Kỹ năng | Cập nhật |`. KHÔNG sửa `INDEX.md`.

**Bước E. Sinh kỹ năng.** Tạo `.claude/skills/<tên>/SKILL.md` rồi chép nguyên thư mục sang `.agents/skills/<tên>/`. Nếu máy hỏi quyền ghi vào thư mục `.claude`, nói Anh/Chị bấm cho phép (đây là kỹ năng của chính Anh/Chị). Chưa được ghi thì báo rõ, giữ bản `.agents` và nhờ Anh/Chị cho phép rồi em lưu lại. Khuôn:
```
---
name: <tên, trùng tên thư mục>
description: <tối đa 1024 ký tự: làm gì + KHI NÀO dùng, nêu các câu Anh/Chị hay nói. Không dùng dấu hai chấm theo sau bởi khoảng trắng nếu không bọc trong ngoặc kép>
metadata:
  nguon: hoc-vien
  phien_ban: 1.0.0
  tao_luc: <yyyy-mm-dd>
---
# <Tên việc>
## 1. Khi nào gọi
## 2. Đọc từ đâu trong bộ não   (chỉ đường dẫn ngăn và tệp, không chép dữ liệu)
## 3. Các bước
## 4. Đầu ra và luật cấm
```
Dưới 200 dòng. Chỉ thêm thư mục `references/` khi cần tệp mẫu đầu ra dài (đặt kết quả mẫu Anh/Chị đã ưng vào đó).

**Bước F. Chạy thử 2 lần.** Dùng 2 ví dụ thật Anh/Chị đưa (hoặc dữ liệu có trong bộ não). Làm đúng theo kỹ năng vừa viết, lưu kết quả vào `10_NHAN_SU_SO/ket-qua/`. Sau mỗi lần, gọi trợ lý `kiem-duyet-ket-qua` chấm theo tiêu chí đầu ra ở bước 5 của Đường 2 (hoặc theo mẫu Anh/Chị đã ưng). Kết luận CẦN SỬA thì sửa kỹ năng (cả hai bản), chạy lại và gọi `kiem-duyet-ket-qua` chấm LẠI bản đã sửa; tối đa 3 vòng, không đưa Anh/Chị bản chưa được chấm lại. Đưa Anh/Chị xem kết quả; Anh/Chị nói OK mới coi là xong. Không OK thì hỏi chỗ chưa ưng và sửa.

**Bước G. Ghi sổ.**
- `10_NHAN_SU_SO/SO_KY_NANG.md`: tìm mục `## Kỹ năng riêng của Anh/Chị`; chưa có thì thêm vào CUỐI tệp mục đó kèm bảng `| Kỹ năng | Gói | Làm gì | Câu gọi mẫu |`. Thêm một dòng: Gói là `Của Anh/Chị`, kèm câu gọi mẫu.
- `09_CONG_VIEC_VA_LICH/NHAT_KY.md`: thêm một gạch đầu dòng vào mục ngày hôm nay (cuối tệp): "Tạo kỹ năng <tên>".
- Báo Anh/Chị: kỹ năng đã sẵn sàng, câu để gọi, nơi quy trình viết ra.

**Bước H. Sửa quy trình về sau.** Khi Anh/Chị nói "Sửa quy trình X: ...": mở tệp quy trình và kỹ năng X, hỏi lại nếu chưa rõ, đọc lại thay đổi và xin xác nhận. Chép bản cũ vào `.sao-luu/<yyyymmdd-hhmm>-sua-<tên>/` (giữ đường dẫn), sửa cả tệp quy trình lẫn kỹ năng (hai bản `.claude` và `.agents`), tăng `phien_ban` (1.0.0 thành 1.0.1, 1.1.0...), cập nhật cột Cập nhật ở `MUC_LUC.md`. Chỉ sửa kỹ năng có `nguon: hoc-vien`; kỹ năng của gói thì không sửa, đề nghị Anh/Chị tạo bản riêng với tên khác.

**Bước I. Trợ lý riêng (khi Anh/Chị yêu cầu, hoặc em đề xuất khi một quy trình nhiều bước hay dùng cần một vai riêng).** Tạo `.claude/agents/<tên>.md`:
```
---
name: <tên, chữ thường không dấu gạch ngang>
description: <Dùng KHI ... KHÔNG dùng khi ...>
tools: <công cụ tối thiểu, ví dụ Read, Write, Glob, Grep>
metadata:
  nguon: hoc-vien
  phien_ban: 1.0.0
---
```
Thân tệp: xưng "em", gọi "Anh/Chị", đọc bộ não qua `INDEX.md` rồi đúng ngăn, giá chỉ lấy ngăn `02`, thiếu thì hỏi, chỉ làm bản nháp, lưu kết quả `10_NHAN_SU_SO/ket-qua/`, và dòng "Kỹ năng: đọc `.claude/skills/<tên-kỹ-năng>/SKILL.md`". Không có khối hooks. Tên không trùng tệp đang có. Thêm một dòng vào `10_NHAN_SU_SO/DOI_NHAN_SU.md` dưới mục `## Trợ lý riêng của Anh/Chị` (thêm mục và bảng `| Trợ lý | Tên gọi | Làm gì | Câu gọi mẫu |` vào CUỐI tệp nếu chưa có).

## 4. Đầu ra và luật cấm
- Đầu ra: tệp quy trình, kỹ năng (hai bản), dòng sổ kỹ năng, dòng nhật ký, (nếu có) trợ lý riêng; đều chỉ là tệp trong thư mục này.
- Không tạo kỹ năng làm việc ra ngoài (gửi tin, đăng bài, gửi email, chi tiền, đặt hàng). Kỹ năng chỉ làm bản nháp và hỏi Anh/Chị.
- Không ghi mật khẩu, khóa, số tài khoản, số thẻ vào kỹ năng hay quy trình. Gặp thì dừng và nhắc Anh/Chị giữ ở nơi an toàn.
- Một kỹ năng một việc rõ ràng. Việc quá rộng thì đề nghị tách thành nhiều kỹ năng.
- Không ghi đè hay xóa kỹ năng, trợ lý đang có. Không sửa tệp có `nguon: nhan-su-so` hay của gói khác.
- Không chép giá, bảng giá, dữ liệu khách vào kỹ năng; chỉ trỏ đường dẫn ngăn bộ não.
- Chưa được Anh/Chị xác nhận ở bước C thì không ghi tệp.
