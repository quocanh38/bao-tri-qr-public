<p align="center">
  <img src="assets/feature_graphic_1024x500.png" alt="Bảo Trì QR – Ứng dụng Android quản lý bảo trì thiết bị nhà máy bằng mã QR" width="100%" />
</p>

<h1 align="center">Bảo Trì QR (`vn.baotriqr.app`)</h1>

<p align="center">
  <strong>Ứng dụng Android Offline-first quản lý kiểm tra &amp; bảo trì thiết bị nhà máy bằng mã QR dành cho kỹ thuật viên, tổ cơ điện và doanh nghiệp sản xuất Việt Nam.</strong>
</p>

<p align="center">
  <a href="https://baotriqr.com/">
    <img src="https://img.shields.io/badge/Website-baotriqr.com-0E3A4C" alt="Website baotriqr.com" />
  </a>
  <a href="https://play.google.com/store/apps/details?id=vn.baotriqr.app">
    <img src="https://img.shields.io/badge/Google%20Play-v1.2.5-01875F?logo=googleplay&logoColor=white" alt="Bảo Trì QR trên Google Play" />
  </a>
  <a href="https://baotriqr.com/tai-app/">
    <img src="https://img.shields.io/badge/Android-APK%20d%E1%BB%B1%20ph%C3%B2ng-6B7280?logo=android&logoColor=white" alt="Tải file APK dự phòng" />
  </a>
</p>

**[Xem video 1 phút trên YouTube](https://www.youtube.com/shorts/XbJemrktlDo)** (không tiếng, có phụ đề): kiểm tra một máy, từ mở hồ sơ đến phiếu PDF. Dữ liệu và ảnh minh họa.

> Đây là trang thông tin công khai, hỗ trợ kỹ thuật &amp; góp ý (Issues) chính thức của **Bảo Trì QR**.  
> Trang chủ &amp; tài liệu hướng dẫn đầy đủ: **[https://baotriqr.com](https://baotriqr.com/)**

---

## Cài đặt &amp; Trải nghiệm

### 1. Cài từ Google Play (khuyên dùng)
Bảo Trì QR đã có trên Google Play từ ngày 19/12/2026. Mở **[trang ứng dụng trên Google Play](https://play.google.com/store/apps/details?id=vn.baotriqr.app)** hoặc tìm "Bảo Trì QR" trong CH Play, rồi bấm **Cài đặt**. Bản mới sẽ được cập nhật tự động.

### 2. Tải file APK (dự phòng)
Dành cho máy không có CH Play hoặc không đăng nhập được tài khoản Google. Trang tải APK kèm mã kiểm tra SHA-256: **[baotriqr.com/tai-app/](https://baotriqr.com/tai-app/)**. Cài bằng APK thì không nhận cập nhật tự động.

---

## Ảnh chụp màn hình thực tế

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/screen_1_dashboard.png" width="160" alt="Tổng quan" /><br/><sub><b>1. Tổng quan</b></sub></td>
    <td align="center"><img src="assets/screenshots/screen_2_equipment_detail.png" width="160" alt="Thiết bị &amp; QR" /><br/><sub><b>2. Chi tiết &amp; QR</b></sub></td>
    <td align="center"><img src="assets/screenshots/screen_3_inspection_form.png" width="160" alt="Cảnh báo vượt ngưỡng" /><br/><sub><b>3. Cảnh báo vượt ngưỡng</b></sub></td>
    <td align="center"><img src="assets/screenshots/screen_4_inspection_detail.png" width="160" alt="Phiếu PDF Zalo" /><br/><sub><b>4. Phiếu &amp; PDF Zalo</b></sub></td>
    <td align="center"><img src="assets/screenshots/screen_5_issue_closed.png" width="160" alt="Đóng bất thường" /><br/><sub><b>5. Đóng bất thường</b></sub></td>
  </tr>
</table>

---

## Tính năng nổi bật (v1.2.5)

- **Offline-first:** Quét QR, kiểm tra, chụp ảnh, xuất PDF và in tem đều chạy được trong xưởng không có Wi-Fi/4G. Dữ liệu lưu cục bộ trên điện thoại; gói miễn phí dùng offline cho tối đa 5 thiết bị (thiết bị đã tạo trước đó vẫn giữ nguyên).
- **Quét QR gốc Android có đèn pin:** Quét nhanh trong xưởng thiếu sáng, mở đúng thiết bị &amp; mẫu checklist tương ứng.
- **Checklist có phiên bản &amp; ngưỡng Min–Max:** Hỗ trợ Đạt/Không đạt, Số đo có ngưỡng cảnh báo đỏ tức thì và Văn bản; tự động sinh mục **Bất thường** khi vượt ngưỡng.
- **Ảnh đối chứng tự đóng dấu (Watermark):** Tự động đóng dấu `Mã máy | DD/MM/YYYY HH:mm` chống gian lận báo cáo.
- **In tem QR trực tiếp qua máy in nhiệt Bluetooth (ESC/POS):** Hỗ trợ khổ 58mm/80mm (Xprinter, Rongta, PT-210...), in đơn lẻ hoặc hàng loạt, Wi-Fi/LAN (`IP:9100`) và in PDF khổ A4 (12 tem/trang).
- **Xuất phiếu PDF tiếng Việt &amp; gửi Zalo 1 chạm:** Kèm chữ ký điện tử (E-Signature) và ảnh đối chứng trước/sau sửa chữa.
- **Sao lưu &amp; khôi phục:** Xuất file `.zip` kèm ảnh để chuyển sang máy mới hoặc cất giữ (hoặc `.json` nếu chỉ cần dữ liệu).
- **Gói Pro &amp; Web Dashboard ([baotriqr.com/quan-ly/](https://baotriqr.com/quan-ly/)):** Đồng bộ Cloud đa thiết bị (tối đa 10 thành viên, gồm Chủ &amp; Quản lý), phân quyền Chủ / Quản lý / Kỹ thuật viên, kho vật tư thay thế, phân công sự cố, cảnh báo Telegram và xuất báo cáo Excel (Audit/ISO). Gói Pro đăng ký ngay trong app qua Google Play (hiện chưa hỗ trợ đội trên 10 người).

---

## Tài nguyên &amp; Liên kết chính thức

| Mục | Liên kết |
| :--- | :--- |
| **Trang chủ** | https://baotriqr.com/ |
| **Bảng giá (Miễn phí &amp; Pro)** | https://baotriqr.com/bang-gia/ |
| **Công cụ Tạo &amp; In Tem QR Khổ A4 (Miễn phí)** | https://baotriqr.com/cong-cu/tao-tem-qr-thiet-bi/ |
| **Máy tính KPI Bảo Trì MTBF, MTTR, OEE Online** | https://baotriqr.com/cong-cu/tinh-mtbf-mttr-oee/ |
| **Web Dashboard Quản lý (Xem thử Demo 1 chạm)** | https://baotriqr.com/quan-ly/?demo=1 |
| **Tải App trên Google Play** | https://play.google.com/store/apps/details?id=vn.baotriqr.app |
| **Tải file APK (dự phòng)** | https://baotriqr.com/tai-app/ |
| **Hướng dẫn sử dụng App chi tiết** | https://baotriqr.com/huong-dan-su-dung/ |
| **Thư viện 50+ Checklist, Biểu Mẫu ISO &amp; File Excel (.xlsx)** | https://baotriqr.com/huong-dan/ |
| **Bộ mẫu Checklist Excel tổng hợp** | https://baotriqr.com/mau-checklist-bao-tri-thiet-bi/ |
| **Giới thiệu – Tác giả, Sứ mệnh &amp; Thanh toán** | https://baotriqr.com/gioi-thieu/ |
| **Chính sách bảo mật** | https://baotriqr.com/privacy-policy/ |
| **Yêu cầu xóa tài khoản &amp; dữ liệu** | https://baotriqr.com/xoa-tai-khoan/ |

### Kho Biểu Mẫu Bảo Trì Chuẩn ISO 9001 &amp; Tài Nguyên Mới (Tải Excel Miễn Phí)

- **Biểu mẫu &amp; Sổ sách ISO 9001:**
  - [Trọn bộ 15 biểu mẫu &amp; hồ sơ bảo trì chuẩn ISO 9001 (Tải gói Excel 8 sheet tổng hợp)](https://baotriqr.com/huong-dan/mau-bao-cao-va-so-theo-doi-bao-tri-thiet-bi/)
  - [Mẫu biên bản bàn giao thiết bị (3 mẫu Excel: máy SX, sau sửa chữa, CCDC)](https://baotriqr.com/huong-dan/mau-bien-ban-ban-giao-thiet-bi/)
  - [Mẫu biên bản kiểm tra tình trạng thiết bị định kỳ](https://baotriqr.com/huong-dan/mau-bien-ban-kiem-tra-thiet-bi/)
  - [Mẫu sổ giao ca 3 ca &amp; nhật ký vận hành máy](https://baotriqr.com/huong-dan/mau-so-giao-ca-nhat-ky-van-hanh/)
  - [Mẫu phiếu yêu cầu sửa chữa (Work Order) &amp; nhật ký sửa chữa](https://baotriqr.com/huong-dan/mau-phieu-yeu-cau-sua-chua/)
  - [Mẫu biên bản nghiệm thu sửa chữa thiết bị (ảnh Trước–Sau &amp; chữ ký điện tử)](https://baotriqr.com/huong-dan/mau-bien-ban-nghiem-thu-sua-chua/)
  - [Mẫu lý lịch thiết bị máy móc chuẩn ISO 9001](https://baotriqr.com/huong-dan/mau-ly-lich-thiet-bi-may-moc-iso/)
  - [Mẫu sổ theo dõi vật tư &amp; quản lý phụ tùng bảo trì MRO](https://baotriqr.com/huong-dan/mau-so-theo-doi-vat-tu-phu-tung-bao-tri/)
- **Mã hóa tài sản, In tem QR &amp; Lộ trình triển khai:**
  - [Từ sổ giấy sang quét QR offline trong 1 buổi chiều (Checklist 5 bước cho xưởng &lt; 50 máy)](https://baotriqr.com/huong-dan/so-hoa-bao-tri-tu-so-giay-sang-qr-trong-1-buoi-chieu/)
  - [Hướng dẫn chọn giấy &amp; in tem mã vạch / QR thiết bị chịu dầu nhiệt](https://baotriqr.com/huong-dan/in-tem-ma-vach-qr-thiet-bi-chiu-dau-nhiet/)
  - [Cách đặt mã tài sản cố định &amp; mã hóa thiết bị chuẩn ISO](https://baotriqr.com/huong-dan/cach-dat-ma-tai-san-co-dinh-ma-hoa-thiet-bi/)
- **Ngành dọc &amp; Checklist mới:**
  - [Phần mềm quản lý thiết bị y tế, phòng khám &amp; nha khoa (Nghị định 98)](https://baotriqr.com/huong-dan/phan-mem-quan-ly-thiet-bi-y-te-phong-kham/)
  - [Quản lý &amp; bảo trì thiết bị phòng Gym bằng mã QR](https://baotriqr.com/huong-dan/quan-ly-bao-tri-thiet-bi-phong-gym/)
  - [Quản lý thiết bị nhà hàng &amp; checklist bảo trì bếp công nghiệp F&amp;B](https://baotriqr.com/huong-dan/quan-ly-bao-tri-bep-cong-nghiep-nha-hang/)
  - [Checklist bảo trì máy may công nghiệp &amp; máy dệt](https://baotriqr.com/huong-dan/checklist-bao-tri-may-may-cong-nghiep/)
  - [Checklist bảo trì máy chế biến gỗ xưởng nội thất (CNC, dán cạnh, cưa)](https://baotriqr.com/huong-dan/checklist-bao-tri-may-che-bien-go/)
  - [Checklist bảo trì trạm trộn bê tông &amp; máy xây dựng](https://baotriqr.com/huong-dan/checklist-bao-tri-tram-tron-may-xay-dung/)

---

## Báo lỗi, Góp ý &amp; Hỗ trợ

- **Báo lỗi / Đề xuất tính năng:** Mở trực tiếp một [GitHub Issue tại đây](https://github.com/quocanh38/bao-tri-qr-public/issues).
- **Hỗ trợ trực tiếp qua Facebook:** [Trang Facebook Bảo Trì QR](https://www.facebook.com/baotriqr) ([Nhắn tin Messenger](https://m.me/baotriqr))
- **LinkedIn tác giả:** [linkedin.com/in/quocanh38](https://www.linkedin.com/in/quocanh38)
