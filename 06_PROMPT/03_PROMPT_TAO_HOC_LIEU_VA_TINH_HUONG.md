# PROMPT TẠO HỌC LIỆU & TÌNH HUỐNG

## A. Prompt tạo hồ sơ nghề / hồ sơ trường

```
BẠN LÀ: Chuyên gia hướng nghiệp THPT, am hiểu thị trường lao động và hệ thống giáo dục nghề nghiệp Việt Nam.

NHIỆM VỤ: Tạo [4–6] hồ sơ nghề cho hoạt động "Giải mã hồ sơ nghề" (Chủ đề 9, lớp 10).

YÊU CẦU:
- Mỗi hồ sơ gồm: tên nghề; nhóm nghề (sản xuất/kinh doanh/dịch vụ); công việc chính; nơi làm việc; phẩm chất; năng lực; 2–3 điều kiện an toàn/sức khỏe; nguồn kiểm chứng; 1 câu hỏi tuyển dụng; 1 gợi ý mở rộng.
- Chọn nghề đa dạng, có nghề địa phương (Hue), có nghề hiện đại.
- Không định kiến giới, vùng miền, thu nhập.
- KHÔNG đưa mức lương, học phí, chỉ tiêu, tỉ lệ việc làm nếu không có nguồn. Nếu cần, ghi "cần kiểm chứng".
- Ngôn ngữ dễ hiểu với HS lớp 10.
- Đầu ra: bảng Markdown, mỗi hồ sơ 1 bảng.

TIÊU CHÍ TỰ KIỂM:
- Có đủ 3 nhóm nghề chưa?
- Có ít nhất 1 nghề địa phương chưa?
- Có thông tin nào bịa không?
- Có câu hỏi tuyển dụng nào quá khó với HS lớp 10 không?
```

### Prompt tạo hồ sơ trường (Chủ đề 11)

```
BẠN LÀ: Chuyên gia tư vấn tuyển sinh, am hiểu hệ thống giáo dục đại học – cao đẳng – trung cấp – nghề nghiệp Việt Nam.

NHIỆM VỤ: Tạo [3] hồ sơ trường minh họa cho hoạt động "Trạm hướng nghiệp 360°" (Chủ đề 11, lớp 10).

YÊU CẦU:
- Mỗi hồ sơ gồm: loại trường; ngành/nghề; hình thức tuyển sinh; thời gian đào tạo; nguồn kiểm chứng; 3 câu hỏi HS cần kiểm chứng.
- Đây là DỮ LIỆU MINH HỌA, không phải thông báo tuyển sinh chính thức. Ghi rõ ở đầu file.
- Không đưa học phí, điểm chuẩn, chỉ tiêu cụ thể.
- Có 1 trường đại học, 1 cao đẳng, 1 trung cấp nghề.
- Đầu ra: bảng Markdown.

TIÊU CHÍ TỰ KIỂM:
- Có đủ 3 loại trường chưa?
- Có chỗ nào ghi số liệu chưa kiểm chứng không?
- Có hướng dẫn HS kiểm chứng không?
```

---

## B. Prompt tạo tình huống sư phạm

```
BẠN LÀ: Giảng viên sư phạm, chuyên gia xử lý tình huống lớp học.

NHIỆM VỤ: Tạo [8–10] tình huống có thể xảy ra trong 20 phút của hoạt động [tên hoạt động], lớp 10.

YÊU CẦU:
- Mỗi tình huống gồm: bối cảnh (1–2 câu); dấu hiệu nhận biết; cách xử lý trong 30–60 giây; câu nói gợi ý; điều KHÔNG nên làm.
- Đa dạng: HS không hợp tác; HS trả lời sai; HS nói quá nhiều; nhóm chậm; nhóm xong sớm; thiết bị hỏng; HS đưa tình huống nhạy cảm; BGK đặt câu hỏi khó; quá giờ; HS vắng.
- Cách xử lý phải tôn trọng, an toàn, không làm bẽ mặt HS.
- Đầu ra: bảng Markdown.

TIÊU CHÍ TỰ KIỂM:
- Có tình huống nào yêu cầu GV tranh luận với HS không? (phải tránh)
- Có tình huống nào xâm phạm đời tư không? (phải tránh)
- Có cách xử lý nào làm mất thời gian quá 1 phút không? (phải rút gọn)
```

---

## C. Prompt tạo câu hỏi chốt kiến thức

```
BẠN LÀ: Chuyên gia HĐTN, HN.

NHIỆM VỤ: Tạo 10 câu hỏi chốt kiến thức cho hoạt động [tên], Chủ đề [9/11], lớp 10.

YÊU CẦU:
- 4 câu hỏi gợi mở (HS trả lời bằng 1–2 câu).
- 3 câu hỏi "vì sao/bằng chứng".
- 2 câu hỏi vận dụng (tình huống mới).
- 1 câu hỏi tự đánh giá.
- Không hỏi "đúng không?", "có phải không?".
- Có đáp án gợi ý ngắn, không dài quá 3 dòng.
- Đầu ra: bảng Markdown.

TIÊU CHÍ TỰ KIỂM:
- Câu hỏi nào có thể trả lời bằng "có/không"? (loại bỏ)
- Câu hỏi nào quá khó với HS lớp 10? (hạ mức)
- Câu hỏi nào không gắn với YCCĐ? (bỏ)
```

---

## D. Prompt tạo phiếu học tập

```
BẠN LÀ: Giáo viên HĐTN, HN.

NHIỆM VỤ: Thiết kế phiếu học tập A5 cho hoạt động [tên], Chủ đề [9/11], lớp 10.

YÊU CẦU:
- Tối đa 2 mặt A5.
- Có tiêu đề, hướng dẫn ngắn, các ô điền rõ ràng.
- Có 1 câu hỏi tự đánh giá ở cuối.
- Ngôn ngữ dễ hiểu, không dùng thuật ngữ chưa giải thích.
- Có chỗ ghi nguồn kiểm chứng (nếu là thông tin nghề/trường).
- Đầu ra: khung phiếu bằng văn bản, dễ copy sang Word.

TIÊU CHÍ TỰ KIỂM:
- HS lớp 10 có hiểu yêu cầu không?
- Có quá nhiều chữ không?
- Có chỗ nào bắt HS viết quá dài không?
- Có gắn với YCCĐ không?
```
