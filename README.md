# MPC ColorTech Studio — 1st RUN Audit & Pantone Coverage Pro

Công cụ kiểm định tuyến tính hóa **1st RUN** (`CGATS.17 M1`) và đối chiếu **độ phủ Pantone+ Solid Coated** chạy trực tiếp trên trình duyệt.

- **Web App (GitHub Pages):** https://nguyenthenampet-beep.github.io/mpc-colortech-1st-run-audit/
- **Repository:** https://github.com/nguyenthenampet-beep/mpc-colortech-1st-run-audit

## Các mô-đun chính

1. **Tổng quan & Chấm điểm 1st RUN (100đ)** — Đánh giá nhanh chất lượng dữ liệu đo 1st RUN (CGATS.17 M1) trên thang điểm 100.
2. **Mô phỏng Chart TC1617x & Khoanh vùng lỗi** — Mô phỏng trực quan chart TC1617x (34 hàng A→2H × 48 cột) và khoanh vùng lỗi TIL Inversion (≥300%).
3. **Độ phủ Pantone+ Solid Coated (M1) vs CRPC6** — Nạp file CSV hoặc dùng dữ liệu Demo thật (TC1617x M1 + Pantone 1.677 màu) để đối chiếu độ phủ màu.
4. **Phương án Khắc phục & Hiệu chỉnh RIP Ngay (Actionable RIP Recipe)** — Đề xuất công thức hiệu chỉnh RIP dựa trên kết quả phân tích.

## Cấu trúc tệp

- `index.html` — Toàn bộ ứng dụng web (giao diện Tailwind CSS CDN, biểu đồ Chart.js CDN, xử lý dữ liệu ngay trên trình duyệt).
- `README.md` — Tài liệu giới thiệu và hướng dẫn cập nhật dự án.

## Hướng dẫn cập nhật & nâng cấp sau này

### Cách 1: Cập nhật trực tiếp trên web GitHub (nhanh nhất, không cần cài Git)

1. Mở repo trên GitHub → chọn **Add file → Upload files**.
2. Đổi tên file HTML bản mới thành `index.html`, rồi kéo thả vào trang upload để ghi đè bản cũ.
3. Nhập mô tả thay đổi ngắn gọn (ví dụ: `v1.1: cập nhật bảng chấm điểm 1st RUN`) → bấm **Commit changes**.
4. Với chỉnh sửa nhỏ, có thể mở `index.html` → bấm biểu tượng cây bút (**Edit this file**) → sửa xong bấm **Commit changes**.

### Cách 2: Cập nhật bằng Git trên máy tính

Tải repo về máy lần đầu:

```bash
git clone https://github.com/nguyenthenampet-beep/mpc-colortech-1st-run-audit.git
cd mpc-colortech-1st-run-audit
```

Mỗi lần có bản nâng cấp mới (sau khi chép đè `index.html`):

```bash
git add index.html
git commit -m "feat: mo ta ban nang cap"
git push origin main
```

Đánh dấu mốc phiên bản (Tag / Release) để dễ tra cứu:

```bash
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin v1.1.0
```

Quay lại phiên bản trước nếu bản mới phát sinh lỗi:

```bash
git revert HEAD
git push origin main
```

*(Hoặc mở mục **Commits** trên GitHub để xem lịch sử và khôi phục mã cũ.)*

### Lưu ý GitHub Pages

- Sau mỗi lần commit lên `main`, GitHub Pages tự động build và cập nhật sau khoảng **30–120 giây** (có thể theo dõi tại tab **Actions → pages build and deployment**).
- Sau khi deploy xong, nhấn `Ctrl + Shift + R` (Windows/Linux) hoặc `Cmd + Shift + R` (macOS) để tải bản mới và tránh cache cũ của trình duyệt.
- Khi dự án mở rộng về sau, bạn có thể tách `styles.css`, `app.js`, hoặc thư mục `data/` trong cùng repo mà đường dẫn web GitHub Pages vẫn giữ nguyên.
