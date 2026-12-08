# ĐT01: Phân tích kết quả học tập và thói quen học tập của học sinh

- **Học phần:** Chuyên đề chuyên sâu Kỹ thuật CNTT 1 — Trường Đại học Nguyễn Tất Thành
- **Lớp:** 24DTH1B
- **Giảng viên hướng dẫn:** ThS. Đào Lê Thành
- **Nhóm thực hiện:**
  - **Phan Gia Huy** — MSSV: `2400007259` (Nguồn & SHA-256, kiểm định 33 cột & lệch mã `failures`, hồ sơ `G3 = 0`, `pd.merge` 13 thuộc tính kiểm chứng 382 học sinh trùng, Hình 3.1–3.2, tổng hợp báo cáo & QA cuối notebook)
  - **Bùi Lê Cát Lượng** — MSSV: `2400007107` (Thống kê mô tả, độ nhạy, GroupBy & Pivot Table)
  - **Triệu Hoàng Đăng Khoa** — MSSV: `2400007908` (Trực quan hóa 6 biểu đồ & kết luận/giới hạn)

## Cấu trúc thư mục

- `01_BAO_CAO/`: Báo cáo tiểu luận hoàn thiện theo mẫu trường (`DT01_Bao_cao_nhom.docx`, `DT01_Bao_cao_nhom.pdf`, 32 trang, cấu trúc 4 chương).
- `03_MA_NGUON/`:
  - `DT01_Phan_tich_nhom.ipynb`: Notebook hoàn chỉnh (26 ô, 12 ô mã chạy sạch `0` lỗi, có ô kiểm thử QA tổng hợp ở cuối).
  - `data/raw/`: Dữ liệu gốc UCI (`student-mat.csv`, `student-por.csv`, `student.txt`, `source_metadata.json`).
  - `data/processed/`: 2 tệp CSV đã chuẩn hóa (`395×37` và `649×37`).
  - `outputs/tables/`: 20 bảng CSV kết quả.
  - `outputs/figures/`: 8 biểu đồ PNG 300 DPI (`hinh_3_1`, `hinh_3_2` và `hinh_1`–`hinh_6`).
  - `requirements.txt` & `HUONG_DAN_CHAY.txt`: Môi trường tương thích JupyterLab và Google Colab.

## Cách chạy nhanh

```bash
cd 03_MA_NGUON
python -m pip install -r requirements.txt
python -m jupyterlab
```

Mở `DT01_Phan_tich_nhom.ipynb` và chọn **Restart Kernel and Run All Cells**.
