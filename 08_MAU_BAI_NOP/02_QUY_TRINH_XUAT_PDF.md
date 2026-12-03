# QUY TRÌNH XUẤT PDF, ĐẶT TÊN VÀ NỘP BÀI

> **Mục tiêu:** từ file Markdown/Word hoàn chỉnh → **01 file PDF đúng chuẩn** → gửi BTC trước hạn → lưu biên nhận.
>
> **Hạn nộp:** trước **04/12/2026**.  
> **Kênh nộp:** `clbipkth@gmail.com`.  
> **Định dạng bắt buộc:** **PDF**.  
> **Khuyến nghị:** gửi trước **20h00 ngày 04/12/2026**.

---

## 0. CHECKLIST TRƯỚC KHI XUẤT PDF

### Nội dung

- [ ] Đã chốt **1 chủ đề** và **1 lát cắt 20 phút**.
- [ ] Đã chọn **2–3 YCCĐ**.
- [ ] Đã có đủ **4 hoạt động**, mỗi hoạt động có **a) b) c) d)**.
- [ ] Mỗi **d)** có **bảng 4 bước**.
- [ ] Tổng thời gian = **20:00**.
- [ ] GV thuyết giảng ≤ **4–5 phút** (20–25%).
- [ ] Có **ma trận YCCĐ – hoạt động – sản phẩm – đánh giá**.
- [ ] Có **phương án dự phòng**.
- [ ] Có **phụ lục** (phiếu học tập, bảng kiểm).
- [ ] Không có số liệu chưa kiểm chứng.
- [ ] Không có lời thoại thuộc lòng của HS.
- [ ] Không có lỗi chính tả, lỗi dấu tiếng Việt.

### Kỹ thuật

- [ ] File nguồn đã lưu bản cuối (`.docx` hoặc Google Docs).
- [ ] Không còn chỗ `[...]`, `TODO`, ghi chú trong ngoặc vuông.
- [ ] Tất cả bảng đã được kiểm tra không tràn lề.
- [ ] Hình ảnh (nếu có) rõ, có chú thích.
- [ ] Đã có **bộ PDF dự phòng** trong `09_BAN_NOP/PDF/`.

---

## 1. CHUYỂN TỪ MARKDOWN SANG WORD

### Cách A – Copy thủ công (khuyến nghị, kiểm soát tốt nhất)

1. Mở file `.md` bằng trình đọc Markdown hoặc VS Code.
2. Mở **Word** → chọn khổ **A4**.
3. Copy từng phần theo thứ tự:
   - Phần đầu (trường, tổ, tên bài).
   - Mục I → II → III → IV.
4. Dán bằng **Keep Text Only** để tránh lỗi font.
5. Định dạng lại:
   - Tiêu đề cấp 1: in đậm, 14–15 pt, chữ hoa.
   - Tiêu đề cấp 2: in đậm, 13–14 pt.
   - Nội dung: Times New Roman, 13–14 pt.
6. Chuyển các bảng Markdown thành bảng Word:
   - Chọn đoạn có dấu `|`.
   - `Insert` → `Table` → `Convert Text to Table`.
   - Chọn dấu phân cách `|`.
   - Kẻ viền, căn chỉnh, đặt độ rộng cột.

> **Mẹo:** Làm từng mục, lưu liên tục. Không dán toàn bộ một lần vì dễ vỡ bảng.

### Cách B – Google Docs

1. Upload file `.md` hoặc copy nội dung vào Google Docs.
2. Chọn `File` → `Download` → `Microsoft Word (.docx)`.
3. Mở bằng Word để chỉnh lề, font, bảng.
4. Xuất PDF từ Word hoặc Google Docs.

> **Lưu ý:** Google Docs có thể tự đổi font tiếng Việt. Kiểm tra lại sau khi tải về.

### Cách C – Pandoc (nếu quen công cụ)

```bash
pandoc baitap.md -o baitap.docx --reference-doc=mau.docx
```

- Cần file `mau.docx` đã định dạng sẵn.
- Sau đó mở Word kiểm tra bảng, font, lề.
- Không dùng Pandoc nếu chưa kiểm tra kỹ vì bảng phức tạp dễ lỗi.

---

## 2. ĐỊNH DẠNG WORD TRƯỚC KHI XUẤT

### 2.1. Trang

| Thuộc tính | Giá trị |
|---|---|
| Khổ giấy | A4 |
| Lề trên | 2,0 cm |
| Lề dưới | 2,0 cm |
| Lề trái | 3,0 cm |
| Lề phải | 2,0 cm |
| Hướng | Dọc (trừ bảng rộng có thể xoay ngang 1 trang) |

### 2.2. Font và đoạn

| Thuộc tính | Giá trị |
|---|---|
| Font | Times New Roman |
| Cỡ chữ | 13–14 pt |
| Giãn dòng | 1,3–1,5 |
| Giãn đoạn | 6 pt |
| Căn lề | Hai bên hoặc trái |
| Thụt đầu dòng | 1 cm (nếu dùng) |

### 2.3. Tiêu đề

- **Cấp 1:** in đậm, 14–15 pt, chữ hoa, có thể căn giữa.
- **Cấp 2:** in đậm, 13–14 pt.
- **Cấp 3:** in đậm, 13 pt.
- Không dùng quá 3 cấp tiêu đề.

### 2.4. Bảng

- Có viền rõ.
- Chữ trong bảng ≥ 11 pt.
- Header in đậm, nền nhạt (nếu muốn).
- Bật **Repeat Header Rows** cho bảng dài.
- Tắt **Allow row to break across pages** nếu hàng bị cắt xấu.
- Kiểm tra không có cột nào bị tràn ra ngoài lề.
- Bảng rộng: giảm cỡ chữ hoặc xoay ngang 1 trang, không thu nhỏ đến mức không đọc được.

### 2.5. Header/Footer

- Header: tên chủ đề/bài dạy (nếu cần).
- Footer: số trang ở giữa hoặc bên phải.
- Không đặt thông tin cá nhân quá dài trong footer.

### 2.6. Ngắt trang

- Ngắt trang trước **I. MỤC TIÊU** nếu phần đầu quá dài.
- Ngắt trang trước **III. TIẾN TRÌNH** nếu cần.
- Không để tiêu đề nằm cuối trang một mình; dùng `Keep with next`.
- Không ngắt trang giữa bảng.

---

## 3. XUẤT PDF

### 3.1. Từ Microsoft Word

1. `File` → `Save As`.
2. Chọn định dạng **PDF**.
3. Chọn **Best for printing** (nếu có) hoặc **Standard**.
4. `Options`:
   - Xuất **toàn bộ tài liệu**.
   - Bật **Document properties** (nếu muốn).
   - Tắt **bookmarks** nếu không cần.
5. Bấm `Save`.
6. Mở file PDF vừa tạo để kiểm tra.

### 3.2. Từ Google Docs

1. `File` → `Download` → `PDF Document (.pdf)`.
2. Kiểm tra file tải về.
3. Nếu bảng bị lỗi, tải `.docx` rồi xuất lại bằng Word.

### 3.3. Từ LibreOffice

1. `File` → `Export as PDF`.
2. Chọn `PDF/A` nếu BTC yêu cầu (thường không cần).
3. Kiểm tra font nhúng.

> **Không chấp nhận:** in ra giấy rồi chụp ảnh; xuất ảnh `.jpg/.png`; gửi file `.docx` thay PDF; gửi link Google Docs thay file đính kèm (trừ khi BTC yêu cầu).

---

## 4. KIỂM TRA PDF SAU KHI XUẤT

### 4.1. Kiểm tra bằng mắt

- [ ] Trang 1: đúng tên chủ đề, tên bài, lớp, thời lượng.
- [ ] Trang 1: không có chỗ `[...]` hoặc ghi chú.
- [ ] Các tiêu đề I–IV rõ ràng.
- [ ] Bảng 4 bước không bị vỡ.
- [ ] Không có bảng tràn lề.
- [ ] Không có chữ bị mất dấu.
- [ ] Số trang đúng thứ tự.
- [ ] Trang cuối có đủ phụ lục/checklist.

### 4.2. Kiểm tra kỹ thuật

- [ ] Mở PDF trên **máy tính**.
- [ ] Mở PDF trên **điện thoại**.
- [ ] Phóng to 150%: chữ vẫn rõ.
- [ ] Kiểm tra dung lượng: khuyến nghị **< 10 MB**.
- [ ] Kiểm tra font: không bị thay bằng font lạ.
- [ ] Kiểm tra copy/paste thử một đoạn: nếu copy ra chữ lỗi, có thể PDF là ảnh.
- [ ] Kiểm tra metadata: tên file, tiêu đề (nếu cần).

### 4.3. Kiểm tra nội dung lần cuối

- [ ] Tổng thời gian = 20:00 (cộng tay).
- [ ] GV thuyết giảng ≤ 4–5 phút.
- [ ] Mỗi hoạt động có sản phẩm.
- [ ] Có ít nhất 1 hoạt động nhóm.
- [ ] Có ít nhất 1 hoạt động cả lớp.
- [ ] Có phương án dự phòng.
- [ ] Không có số liệu chưa kiểm chứng.

---

## 5. ĐẶT TÊN FILE

### 5.1. Cú pháp

```
[CLBIP_NVSV2026]_[TenDoi]_[ChuDe]_[KeHoachBaiDay].pdf
```

### 5.2. Ví dụ

```
CLBIP_NVSV2026_Doi01_ChuDe9_KeHoachBaiDay.pdf
CLBIP_NVSV2026_Doi01_ChuDe11_KeHoachBaiDay.pdf
```

### 5.3. Quy tắc

- Không dấu, không khoảng trắng, không ký tự đặc biệt.
- Nếu nộp bản dự phòng: thêm `_DuPhong`.
- Nếu BTC yêu cầu ghi rõ trường/lớp: thêm `_Lop10`.
- Không đổi tên sau khi đã gửi; nếu phải gửi lại, thêm `_Lan2`.

---

## 6. CẤU TRÚC THƯ MỤC NỘP BÀI

```
09_BAN_NOP/
├── 00_README_NOP_BAI.md
├── PDF/
│   ├── CLBIP_NVSV2026_Doi01_ChuDe9_KeHoachBaiDay.pdf
│   └── CLBIP_NVSV2026_Doi01_ChuDe11_KeHoachBaiDay.pdf
├── NGUON/
│   ├── KeHoachBaiDay_ChuDe9.docx
│   └── KeHoachBaiDay_ChuDe11.docx
└── BIEN_NHAN/
    ├── 2026-12-04_email_da_gui.png
    └── 2026-12-04_phan_hoi_BTC.png
```

> **Quy tắc:** PDF là bản nộp; DOCX là bản nguồn để sửa; ảnh biên nhận là bằng chứng đã gửi.

---

## 7. EMAIL NỘP BÀI

### 7.1. Tiêu đề

```
[CLB IP 2026] Kế hoạch bài dạy – Đội ... – Chủ đề ...
```

### 7.2. Nội dung mẫu

```
Kính gửi Ban Tổ chức Hội thi Nghiệp vụ sinh viên CLB IP 2026,

Đội ................ gửi file Kế hoạch bài dạy (PDF) cho phần thi Tổ chức Hoạt động trải nghiệm.

- Chủ đề: ................................................
- Lớp mô phỏng: ...........................................
- Người đại diện: ................ – SĐT: ................
- File đính kèm: ..........................................

Kính mong BTC kiểm tra và phản hồi. Trân trọng cảm ơn BTC.
```

### 7.3. Trước khi bấm gửi

- [ ] Đúng địa chỉ `clbipkth@gmail.com`.
- [ ] Đúng tiêu đề.
- [ ] Đính kèm đúng file PDF (không phải DOCX).
- [ ] Tên file đúng cú pháp.
- [ ] Dung lượng < 10 MB.
- [ ] Đã thử mở file đính kèm bằng chính email vừa gửi.
- [ ] Đã bật **yêu cầu xác nhận đã đọc** (nếu muốn).
- [ ] Đã lưu ảnh chụp màn hình trước khi gửi.

### 7.4. Sau khi gửi

- [ ] Lưu ảnh chụp màn hình email đã gửi.
- [ ] Lưu email phản hồi (nếu có).
- [ ] Lưu bản PDF vào `09_BAN_NOP/PDF/`.
- [ ] Ghi lại thời gian gửi, người gửi, tên file.
- [ ] Nếu sau 12 giờ chưa có phản hồi, gửi email nhắc nhẹ.

---

## 8. XỬ LÝ SỰ CỐ THƯỜNG GẶP

| Sự cố | Nguyên nhân | Cách xử lý |
|---|---|---|
| PDF bị mất dấu tiếng Việt | Font không tương thích | Dùng Times New Roman, xuất lại; kiểm tra bảng mã Unicode |
| Bảng bị tràn lề | Cột quá rộng | Giảm độ rộng cột, giảm cỡ chữ, xoay ngang trang |
| Bảng bị cắt giữa trang | Row break | Tắt `Allow row to break across pages`; ngắt trang hợp lý |
| Chữ bị nhảy font | Dán từ web/Markdown | Dán `Keep Text Only`, định dạng lại |
| File PDF quá lớn | Hình ảnh dung lượng cao | Nén ảnh, giảm DPI, xuất Standard |
| PDF bị mờ | Xuất ảnh/scan | Xuất trực tiếp từ Word, không chụp ảnh |
| Không mở được trên điện thoại | PDF lỗi | Xuất lại; thử bằng ứng dụng khác |
| Gửi nhầm file DOCX | Thao tác nhanh | Gửi lại email xin lỗi, đính kèm PDF đúng |
| Gửi quá hạn | Chậm trễ | Gửi ngay, gọi điện BTC, lưu biên nhận |

---

## 9. LỊCH ĐÓNG GÓI (04/12/2026)

| Thời gian | Việc cần làm | Kết quả |
|---|---|---|
| 08:00–09:00 | Chốt nội dung, xóa placeholder | Bản Word cuối |
| 09:00–10:00 | Định dạng trang, bảng, font | Bản Word sạch |
| 10:00–10:30 | Xuất PDF lần 1 | PDF nháp |
| 10:30–11:00 | Kiểm tra PDF, sửa lỗi | Danh sách lỗi |
| 11:00–12:00 | Sửa và xuất PDF lần 2 | PDF chính thức |
| 14:00–15:00 | Kiểm tra trên 2 thiết bị | Xác nhận đạt |
| 15:00–16:00 | Đặt tên, lưu thư mục | File sẵn sàng |
| 16:00–17:00 | Gửi email, lưu biên nhận | Đã nộp |
| 17:00–18:00 | Kiểm tra lại email, xác nhận | Biên nhận đầy đủ |

> **Nguyên tắc:** Không để đến tối 04/12 mới xuất PDF. Luôn có **1 bản PDF dự phòng** đã kiểm tra.

---

## 10. CHECKLIST NỘP BÀI CUỐI CÙNG

- [ ] Đã chọn đúng chủ đề và lát cắt.
- [ ] Đã có bản Word cuối, không còn placeholder.
- [ ] Đã xuất PDF, không phải ảnh chụp.
- [ ] Đã kiểm tra 3 trang đầu, 3 trang cuối, tất cả bảng.
- [ ] Đã kiểm tra trên máy tính và điện thoại.
- [ ] Đã đặt tên đúng cú pháp.
- [ ] Đã lưu PDF vào `09_BAN_NOP/PDF/`.
- [ ] Đã lưu DOCX vào `09_BAN_NOP/NGUON/`.
- [ ] Đã gửi đúng email, đúng tiêu đề.
- [ ] Đã lưu ảnh biên nhận vào `09_BAN_NOP/BIEN_NHAN/`.
- [ ] Đã có phương án dự phòng nếu BTC không nhận được file.

---

## 11. LIÊN KẾT

- Rule nộp bài gốc: `../02_RULE/02_RULE_NOP_BAI_DINH_DANG.md`
- Mẫu kế hoạch bài dạy: `00_MAU_KE_HOACH_BAI_DAY_CV5512.md`
- Mẫu kế hoạch chủ đề: `01_MAU_KE_HOACH_CHU_DE_DAY_DU.md`
- Thư mục nộp bài: `../09_BAN_NOP/00_README_NOP_BAI.md`
- Rubric tự chấm: `../07_DANH_GIA/00_RUBRIC_VA_BANG_KIEM.md`
