# NGĂN NỘP BÀI – LƯU BẢN CUỐI & BIÊN NHẬN

> **Mục đích:** giữ **một nơi duy nhất** chứa bản nộp, bản nguồn và bằng chứng đã gửi BTC.
>
> **Không để file lẫn trong các ngăn lý thuyết.** Khi cần nộp lại hoặc đối chiếu, chỉ mở ngăn này.

---

## 1. CẤU TRÚC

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

### Quy ước

| Thư mục | Chứa gì | Không chứa gì |
|---|---|---|
| `PDF/` | File PDF **đã gửi** hoặc **sẵn sàng gửi** | File nháp, file DOCX |
| `NGUON/` | File Word/Google Docs nguồn để sửa | PDF, ảnh |
| `BIEN_NHAN/` | Ảnh chụp email, phản hồi BTC | File bài nộp |

---

## 2. CHECKLIST TRƯỚC KHI LƯU

- [ ] PDF đã kiểm tra trên máy tính và điện thoại.
- [ ] Tên file đúng cú pháp `CLBIP_NVSV2026_...pdf`.
- [ ] Không còn placeholder `[...]`, `TODO`, ghi chú.
- [ ] Đã có bản DOCX nguồn tương ứng.
- [ ] Đã chụp ảnh email trước khi gửi.
- [ ] Đã lưu phản hồi của BTC (nếu có).

---

## 3. SAU KHI GỬI

1. Chụp màn hình hộp thư **Sent** có tiêu đề, người nhận, file đính kèm.
2. Lưu vào `BIEN_NHAN/` với tên:
   ```
   2026-12-04_email_da_gui.png
   ```
3. Nếu BTC trả lời, lưu thêm:
   ```
   2026-12-04_phan_hoi_BTC.png
   ```
4. Ghi chú nhanh vào cuối file này:

```
- Thời gian gửi: ................
- Người gửi: ....................
- Tên file: ......................
- Email nhận phản hồi: ...........
- Ghi chú: .......................
```

---

## 4. PHƯƠNG ÁN DỰ PHÒNG

| Tình huống | Việc làm |
|---|---|
| Email bị trả lại | Kiểm tra địa chỉ, gửi lại; gọi BTC |
| File quá lớn | Nén PDF hoặc gửi link dự phòng nếu BTC cho phép |
| BTC không phản hồi | Gửi email nhắc sau 12 giờ; lưu biên nhận |
| Cần sửa sau khi gửi | Gửi lại bản `_Lan2`, ghi rõ "bản thay thế" |
| Mất file | Khôi phục từ `NGUON/` và xuất lại PDF |

---

## 5. LIÊN KẾT

- Quy trình xuất PDF: `../08_MAU_BAI_NOP/02_QUY_TRINH_XUAT_PDF.md`
- Rule nộp bài: `../02_RULE/02_RULE_NOP_BAI_DINH_DANG.md`
- Mẫu kế hoạch bài dạy: `../08_MAU_BAI_NOP/00_MAU_KE_HOACH_BAI_DAY_CV5512.md`
- Mẫu kế hoạch chủ đề: `../08_MAU_BAI_NOP/01_MAU_KE_HOACH_CHU_DE_DAY_DU.md`
