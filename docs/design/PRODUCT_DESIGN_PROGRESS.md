# DatingUTH — Tiến độ thiết kế sản phẩm

**Checkpoint: 30/12/2026 · 8/16 quyết định Product Design đã xác nhận (50%).**

Dự án sinh viên độc lập, chưa phát hành ứng dụng. Tài liệu này là bản tổng kết công khai, không chứa ảnh tham chiếu, dữ liệu cá nhân hoặc hồ sơ nội bộ.

## 1. Campus World — tổng kết R&D

- Nghiên cứu kiến trúc sáu cơ sở: hoàn thành có điều kiện; AD-01–AD-17 giữ nguyên.
- Thử nghiệm SVG và Blender/EEVEE trên công trình hư cấu, ARS V0.1/V0.2: kết thúc giai đoạn R&D.
- CAMPUS-WEB-TEST-01 được chấp nhận làm bằng chứng khả thi kỹ thuật theo báo cáo nội bộ: pan/zoom, chuyển cảnh ánh sáng dựng sẵn, lớp mưa, tải tiến dần, giảm chuyển động và fallback tĩnh.
- Hybrid pipeline: ưu tiên master geometry Blender, render EEVEE, cảnh 2.5D dựng sẵn và lớp môi trường riêng; chưa nghiệm thu mỹ thuật hoặc hiệu năng production. Kiểm thử trình duyệt mô phỏng không thay thế thiết bị thật.
- STYLE-C02 là nền tảng hình học thử nghiệm; STYLE-C04 là ứng viên mỹ thuật; không phải asset UTH chính thức.
- Nguyên tắc: PRESERVE ARCHITECTURE — REFINE ARTISTIC STYLE. Không xóa chi tiết master để tối ưu.
- VO-A-C01 vẫn ON HOLD do chưa xác nhận quyền sử dụng nguồn và phát hành asset. Không đưa ảnh nguồn lên GitHub.
- MVP phải hoạt động độc lập với việc phát hành asset Campus World, có Campus List thay thế.

## 2. Product Design System

| ID | Quyết định | Định hướng | Trạng thái |
|---|---|---|---|
| PD-01 | Brand Identity | D+ — Warm, Refined & Youthful (45% gần gũi, 35% tinh tế, 20% trẻ trung) | CONFIRMED |
| PD-02 | Visual Style | D — Warm Modern Premium (50% personality-first, 30% minimalism, 20% photo-first) | CONFIRMED |
| PD-03 | Color System | D+ — Warm Coral × Coastal Teal (70% neutral, 20% coral, 10% teal) | CONFIRMED |
| PD-04 | Typography | D — Be Vietnam Pro 90% × Lora 10%, serif có chọn lọc | CONFIRMED |
| PD-05 | Navigation | D — Adaptive Unified Navigation: Discovery, Campus, Inbox, Profile | CONFIRMED |
| PD-06 | Responsive Layout | C+ — Intelligent Task-Adaptive Responsive Layout | CONFIRMED |
| PD-07 | Campus World Integration | C+ — Adaptive Immersive Campus Experience | CONFIRMED |
| PD-08 | Onboarding | D+ — Adaptive Guided Onboarding with Privacy-first Activation | CONFIRMED |
| PD-09 | Authentication | E+ — Layered Passwordless Authentication with Secure Eligibility Gate (đề xuất) | AWAITING APPROVAL |
| PD-10 | User Profile | Chờ xét duyệt | PENDING |
| PD-11 | Privacy Controls | Chờ xét duyệt | PENDING |
| PD-12 | Discovery | Chờ xét duyệt | PENDING |
| PD-13 | Matching | Chờ xét duyệt | PENDING |
| PD-14 | Chat | Chờ xét duyệt | PENDING |
| PD-15 | Accessibility | Chờ xét duyệt | PENDING |
| PD-16 | Motion Design | Chờ xét duyệt | PENDING |

Group 01 (4/4) và Group 02 (3/3) đã hoàn thành; Group 03 (1/4) đang xét duyệt. Các tỷ trọng trên là định hướng thiết kế, không phải tỷ lệ diện tích cố định.

### Nền tảng giao diện

- Ấm áp, tinh tế, trẻ trung, ưu tiên tính cách và điểm chung.
- Màu ứng viên: Coral #B95460, Teal #247B79, Warm Cream #FAF6F0, Primary Text #342D32. Chưa khóa token hoặc Light/Dark Mode.
- Be Vietnam Pro 400/600 làm font hệ thống; Lora 600 dùng có chọn lọc ở tiêu đề cảm xúc. Cần kiểm thử tiếng Việt, khả năng đọc và tải font.
- Mobile bottom navigation, desktop sidebar; Inbox gộp New Matches và Conversations.
- Bố cục theo tác vụ, content-driven breakpoints; 11 viewport kiểm thử, chưa khóa breakpoint.
- Campus World độc lập, có World Overview, Campus List, Focus, Detail, Immersive, Static và List-only. Giữ tùy chọn thời gian/thời tiết độc lập theme sản phẩm.

### Onboarding và an toàn

- MVP hẹn hò chỉ dành cho người đủ 18 tuổi; email trường, tuổi và tư cách sinh viên cần kiểm tra độc lập.
- Không yêu cầu mật khẩu trường, GPS hoặc dữ liệu sinh viên thu thập trái phép.
- Welcome & Eligibility → Trust & Privacy → Personalization → Review & Activation.
- Hồ sơ không công khai khi đang thiết lập; xem trước và xác nhận kích hoạt rõ ràng.
- Sở thích, bio và campus tùy chọn; không tự bật quyền hiển thị.
- Select Campus, Explore Campus và Enable Campus Visibility là ba hành động độc lập.
- Chỉ chat khi match còn hiệu lực và có quyền truy cập; block/unmatch thu hồi quyền tương ứng.

## 3. Authentication — checkpoint tiếp theo

Phương án E+ đang chờ chủ dự án xác nhận: mock auth nội bộ; Email OTP có điều kiện cho pilot; Passkey nâng cao; Magic Link sau kiểm thử; Institutional SSO chỉ khi được UTH cho phép. Phân tách xác thực, quyền kiểm soát email, tuổi, tư cách sinh viên và phân quyền.

Chưa xác nhận nhà cung cấp hoặc cơ chế xác minh tuổi và sinh viên thực tế. Không mở hẹn hò cho người thật nếu chưa đạt các điều kiện phát hành. Định danh nội bộ, phòng ngừa email được cấp lại, quản lý phiên, recovery, kiểm soát quyền máy chủ và kiểm thử bảo mật là các yêu cầu đề xuất cần duyệt.

## 4. Trạng thái bàn giao

- Product Design: 8/16 (50%), PD-09 chờ duyệt.
- Campus Art Direction: 17/17, Bible phê duyệt có điều kiện.
- Design System, Design Tokens, Tech Stack: chưa khóa.
- Application source code: chưa bắt đầu.
- Prototype nội bộ dùng dữ liệu giả lập; không có pilot người dùng thật.
- Hồ sơ nghiên cứu và sao lưu được quản lý riêng, không phát hành trên repository.

Tiếp theo: xác nhận PD-09, rồi PD-10 — User Profile. Không lặp lại R&D kiến trúc khi chưa có lý do kỹ thuật rõ ràng.
