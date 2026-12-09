# Phân công viết báo cáo — Bãi đỗ xe thông minh

- **Đề tài:** Bãi đỗ xe thông minh
- **Nhóm:** 15 — **Lớp học phần:** 172928
- **Số lượng thành viên:** 4 (chia đều **25% / người**)

---

## 1. Bảng phân công viết báo cáo chi tiết

| MSSV | Họ và tên | Vai trò chính | Các mục báo cáo phụ trách | Đầu mục công việc cụ thể | Tỷ trọng |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `20235263` | **Nguyễn Quốc Anh** | Backend, Giao diện & CSDL | - **Mục 3.4** (`sections/04-system-design.tex`)<br>- **Mục 4.2** (`sections/05-implementation.tex`)<br>- **Mục 4.3** (`sections/05-implementation.tex`) | - Thiết kế Cơ sở dữ liệu: vẽ lược đồ CSDL, mô tả các bảng và cách lưu trữ ảnh/phiên gửi xe.<br>- Xây dựng Backend: mô tả kiến trúc server (`server/Project-IOT`), lập bảng danh mục API endpoints, luồng xử lý dữ liệu.<br>- Xây dựng Giao diện: mô tả các màn hình chức năng và chèn ảnh chụp giao diện thực tế vào `images/`.<br>- Phối hợp: gửi danh sách test case Backend/UI cho Cường ở Mục 5.1. | **25%** |
| `20235392` | **Lưu Quang Nhật** | Phần cứng, Giao thức & Firmware | - **Mục 3.2** (`sections/04-system-design.tex`)<br>- **Mục 3.3** (`sections/04-system-design.tex`)<br>- **Mục 4.1** (`sections/05-implementation.tex`) | - Lựa chọn phần cứng: lập bảng danh mục vật tư (ESP32, RC522, OV7670, HC-SR04, SG90, LCD1602, Buzzer...), thông số, lý do chọn và bảng chân kết nối.<br>- Giao thức truyền thông: trình bày giao thức Wi-Fi/HTTP, định dạng bản tin và luồng gửi phiên/ảnh từ ESP32 lên Server.<br>- Xây dựng Firmware: mô tả cấu trúc firmware ESP32, các driver cảm biến/cơ cấu chấp hành (`driver/*`), chèn đoạn mã hoặc sơ đồ luồng minh họa.<br>- Phối hợp: gửi test case phần cứng/firmware cho Cường ở Mục 5.1. | **25%** |
| `20235426` | **Nguyễn Mạnh Thắng** | Phân tích yêu cầu, Kiến trúc tổng thể & Tổng hợp | - **Mục 1** (`sections/02-introduction.tex`)<br>- **Mục 2** (`sections/03-requirements.tex`)<br>- **Mục 3.1** (`sections/04-system-design.tex`)<br>- **Mục 8** (`sections/09-team-assignment.tex`) | - Mở đầu: viết Đặt vấn đề, Mục tiêu dự án (tổng quát & cụ thể) và Phạm vi dự án.<br>- Phân tích yêu cầu: xác định Đối tượng người dùng, Yêu cầu chức năng và Yêu cầu phi chức năng.<br>- Kiến trúc tổng thể: vẽ sơ đồ kiến trúc hệ thống (lưu vào `images/`), mô tả các thành phần và luồng dữ liệu tổng quan.<br>- Hoàn thiện bảng phân công nhóm (Mục 8) và điều phối ghép nội dung toàn bộ báo cáo. | **25%** |
| `20235288` | **Phùng Đắc Cường** | Kiểm thử, Demo, Đánh giá & Kết luận | - **Mục 5** (`sections/06-testing-results.tex`)<br>- **Mục 6** (`sections/07-evaluation.tex`)<br>- **Mục 7** (`sections/08-conclusion.tex`)<br>- **Tài liệu tham khảo** (`sections/10-references.tex`) | - Kiểm thử và kết quả: hoàn thiện bảng kịch bản kiểm thử (Mục 5.1), tổng hợp kết quả/số liệu thực tế (Mục 5.2), chụp ảnh mô hình + quay và gắn link video demo (Mục 5.3).<br>- Đánh giá: phân tích Ưu điểm, Hạn chế và So sánh với mục tiêu ban đầu.<br>- Kết luận và hướng phát triển.<br>- Bổ sung `references.bib`, bật trích dẫn nếu cần, rà soát chính tả và định dạng LaTeX trước khi xuất PDF. | **25%** |

---

## 2. Thứ tự phối hợp theo giai đoạn

| Giai đoạn | Nội dung thực hiện | Người thực hiện chính | Đầu ra / Mốc bàn giao |
| :--- | :--- | :--- | :--- |
| **Giai đoạn 1**<br>*(Khung & Thiết kế)* | Chốt phạm vi, yêu cầu, sơ đồ kiến trúc tổng thể; song song chốt phần cứng, giao thức và lược đồ CSDL. | **Thắng**, **Nhật**, **Quốc Anh** | Hoàn tất Mục 1, Mục 2 và Mục 3 (`02-introduction.tex`, `03-requirements.tex`, `04-system-design.tex`). |
| **Giai đoạn 2**<br>*(Triển khai & Kịch bản kiểm thử)* | Viết chi tiết Firmware, Backend/API, Giao diện; đồng thời gửi bộ test case thực tế sang cho người phụ trách kiểm thử. | **Nhật**, **Quốc Anh** *(bàn giao test case cho **Cường**)* | Hoàn tất Mục 4 (`05-implementation.tex`) và danh sách test case đầu vào cho Mục 5.1. |
| **Giai đoạn 3**<br>*(Kiểm thử, Đánh giá & Hoàn thiện)* | Chạy kiểm thử toàn hệ thống, chụp ảnh/quay video demo, viết đánh giá - kết luận; rà soát trích dẫn, cập nhật bảng phân công và build bản PDF cuối. | **Cường**, **Thắng** *(cùng cả nhóm rà soát)* | Hoàn tất Mục 5, 6, 7, 8, Tài liệu tham khảo và xuất `main.pdf` hoàn chỉnh. |

---

## 3. Lưu ý khi làm việc với Git & LaTeX

1. **Tránh xung đột (merge conflict) trên 2 file viết chung:**
   - `sections/04-system-design.tex`: **Thắng** (3.1), **Nhật** (3.2, 3.3), **Quốc Anh** (3.4).
   - `sections/05-implementation.tex`: **Nhật** (4.1), **Quốc Anh** (4.2, 4.3).
   - Quy ước: luôn `git pull` trước khi sửa, chỉ chỉnh đúng `\subsection` của mình và `commit`/`push` gọn theo từng tiểu mục.
2. **Quản lý hình ảnh:** Toàn bộ sơ đồ, ảnh chụp giao diện và ảnh demo lưu trong thư mục `images/` với tên file không dấu, viết thường, dùng dấu gạch nối (ví dụ: `architecture.png`, `interface.png`, `demo.png`) rồi chèn bằng macro `\reportfigure{ten-file.png}{Chú thích}`.
3. **Tài liệu tham khảo:** Khi thêm tài liệu vào `references.bib`, đổi `\usereferencesfalse` thành `\usereferencestrue` trong `info.tex` và dùng `\cite{key}` trong bài viết.
