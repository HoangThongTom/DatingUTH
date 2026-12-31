# DatingUTH — Tiến độ thiết kế sản phẩm

**Checkpoint: 31/12/2026 · 14/16 quyết định Product Design đã xác nhận (87,5%).**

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
| PD-09 | Authentication | E+ — Layered Passwordless Authentication with Secure Eligibility Gate (33 nguyên tắc) | CONFIRMED |
| PD-10 | User Profile | D+ — Adaptive Personality-First Profile with Integrated Safety & Moderation (44 nguyên tắc) | CONFIRMED |
| PD-11 | Privacy Controls | D+ — Adaptive Privacy & Safety Control System (54 nguyên tắc) | CONFIRMED |
| PD-12 | Discovery | D+ — Adaptive Personality-First Discovery with Privacy-aware Recommendation (54 nguyên tắc) | CONFIRMED |
| PD-13 | Matching | D+ — Adaptive Mutual Matching with Privacy & Lifecycle Protection (48 nguyên tắc) | CONFIRMED |
| PD-14 | Chat | D+ — Adaptive Privacy-first Messaging with Integrated Safety & Reliable Delivery (64 nguyên tắc) | CONFIRMED |
| PD-15 | Accessibility | D+ — Vietnamese-first Adaptive Accessibility with WCAG 2.2 AA Target (64 nguyên tắc đề xuất) | AWAITING APPROVAL |
| PD-16 | Motion Design | Chờ xét duyệt | PENDING |

Group 01 (4/4), Group 02 (3/3), Group 03 (4/4) và Group 04 (3/3) đã hoàn thành. Group 05 (0/2) đang xét duyệt. Group 03 có 155 nguyên tắc, Group 04 có 166 nguyên tắc theo báo cáo bàn giao. Các tỷ trọng trên là định hướng thiết kế, không phải tỷ lệ diện tích cố định.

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

## 3. Authentication — đã xác nhận

Phương án E+ đã được xác nhận: mock auth nội bộ; Email OTP có điều kiện cho pilot; Passkey nâng cao; Magic Link sau kiểm thử; Institutional SSO chỉ khi được UTH cho phép. Phân tách xác thực, quyền kiểm soát email, tuổi, tư cách sinh viên và phân quyền.

Chưa xác nhận nhà cung cấp hoặc cơ chế xác minh tuổi và sinh viên thực tế. Không mở hẹn hò cho người thật nếu chưa đạt các điều kiện phát hành. Định danh nội bộ, phòng ngừa email được cấp lại, quản lý phiên, recovery, kiểm soát quyền máy chủ và kiểm thử bảo mật là các yêu cầu thiết kế đã xác nhận, chưa triển khai hoặc kiểm thử.

## 4. Hồ sơ, quyền riêng tư và an toàn

- Hồ sơ ưu tiên tính cách; kiểm duyệt theo từng thành phần và phiên bản nội dung, chỉ phát hành nội dung hợp lệ và được phép hiển thị.
- Privacy Center kết hợp quyền tại chỗ; Active/Hidden; V0 (chỉ mình tôi), V1 (match đủ quyền), V2 (người có thể khám phá); không công khai Internet.
- Quyền Campus hiển thị, khám phá và AI riêng biệt. Trong MVP, ẩn Campus thu hồi cả hai quyền khám phá và AI; không tự bật lại.
- Block hai chiều, Unmatch và Report độc lập; bằng chứng giới hạn theo vụ việc; hỗ trợ khiếu nại, xuất và xóa dữ liệu, quản lý phiên.
- Quyền hiển thị do người dùng thiết lập khác với hạn chế do hệ thống thực thi. Không tự mở hồ sơ sau đình chỉ.
- Thông báo Private mặc định. Moderator/Admin không có quyền tùy ý đọc hội thoại.

## 5. Community Guidelines & Moderation

Yêu cầu nội quy là bắt buộc trong thiết kế sản phẩm; chính sách chi tiết chưa được phê duyệt.

- Cấm dùng ứng dụng để tìm FWB, ONS, bạn tình, gạ gẫm tình dục, yêu cầu/gửi ảnh nhạy cảm, quấy rối, xúc phạm, đe dọa, cưỡng ép, giả mạo, lừa đảo và xâm phạm riêng tư.
- Phân biệt hành vi vi phạm với tán tỉnh lịch sự, từ chối, trao đổi ranh giới và trích dẫn để báo cáo.
- Khung ứng viên: cảnh cáo, hạn chế 6 giờ, đình chỉ 24 giờ, 3 ngày, 7 ngày, 30 ngày, cấm vĩnh viễn. Chưa khóa mức xử phạt hoặc ma trận áp dụng.
- Temporary Protective Suspension có mốc xem xét, không tính là kết luận vi phạm; xử lý bằng chứng, ngữ cảnh, mức độ gây hại và tái phạm hợp lệ.
- AI hỗ trợ phân loại ảnh/hồ sơ và bằng chứng báo cáo hợp lệ; không tự ban chỉ theo từ khóa hay dự đoán. Không mặc định giám sát toàn bộ Chat. Human review, quyền khiếu nại, sửa quyết định sai, phân quyền theo vụ việc và audit log.
- Ba tài liệu chi tiết được Agent báo cáo lưu cục bộ ở Draft v0.1; chưa công bố trên GitHub, chưa duyệt chính sách. Cần vòng Community Guidelines & Moderation Policy Review riêng trước khi khóa Design System.

## 6. Connection Experience — Group 04 hoàn thành

### Discovery (PD-12)

- Balanced 50%, Personality-first 35%, Photo-first 15% là định hướng trình bày, không phải trọng số AI.
- Một hồ sơ mỗi lần; Mobile focused, Tablet centered, Desktop expanded two-pane; nút Like/Pass và Swipe tùy chọn, hoàn tác Pass gần nhất miễn phí nếu còn quyền.
- Eligibility-first, privacy-aware, explainable recommendation: kiểm tra điều kiện và quyền hai chiều trước xếp hạng, chọn đặc trưng có phép, đa dạng hóa và kiểm tra lại quyền trước khi hiển thị.
- Rule-based + Content-based cho MVP; cosine, Jaccard và weighted scoring là ứng viên nghiên cứu. Không chấm ngoại hình, không hiển thị phần trăm tương thích, không sử dụng chat hoặc lịch sử kiểm duyệt để tính điểm.
- Không phạt hồ sơ ít dữ liệu; fallback cơ bản; không tạo Like/Match giả hoặc ép lướt liên tục.

### Matching (PD-13)

- Mutual Like độc lập, máy chủ xác nhận; Adaptive Celebration/Inline/Quiet Inbox; không ép nhắn tin hoặc đặt hạn Match.
- Pending Like riêng tư, rút miễn phí trước Match; vô hiệu hóa khi Hidden hoặc mất quyền phù hợp, không tự phục hồi.
- Hidden không mặc định kết thúc Match hiện có nếu còn đủ quyền. Block/Unmatch thu hồi Chat; không tự đề xuất lại sau Unmatch trong MVP.
- Restricted Match do đình chỉ toàn bộ: giữ quan hệ có giới hạn, không tự mở lại Chat; cần đủ quyền và cả hai xác nhận tiếp tục. Không phục hồi sau Block/Unmatch.
- Chống trùng Match, xử lý đồng thời và nhất quán nhiều thiết bị là yêu cầu kỹ thuật, chưa triển khai.

### Chat (PD-14)

- Minimal 65%, Contextual 25%, Emotional 10%; Unified Inbox phân biệt New Matches và Conversations.
- Text-first MVP: văn bản, emoji Unicode, reply, Delete for Me, trạng thái gửi do máy chủ xác nhận, bản nháp tạm và khôi phục khi mất mạng.
- Hoãn gửi ảnh (sau này cần consent), voice, sticker/GIF, reaction, edit/unsend, read receipts, typing indicators và AI Icebreaker. Không mặc định Online/Last Seen.
- Kiểm tra quyền đọc/gửi độc lập và liên tục; thu hồi Realtime khi mất quyền, không tự gửi lại ngoài ý muốn. Báo cáo bằng chứng người dùng lựa chọn.
- Mã hóa khi truyền và lưu trữ là yêu cầu thiết kế, chưa khóa kiến trúc mã hóa; không tuyên bố E2EE. Không dùng Chat để tính tương thích hoặc mặc định huấn luyện AI.

## 7. Checkpoint tiếp theo — PD-15 Accessibility (chờ duyệt)

D+ — Vietnamese-first Adaptive Accessibility with WCAG 2.2 AA Target, AC-01–AC-64 là đề xuất chưa phê duyệt.

- Accessible Foundation + System Preferences + Personal Preferences; chữ 200%, reflow 320 CSS px/zoom 400%, keyboard, screen reader, OTP một trường nhập, nút thay thế swipe, Campus List và Reduced Motion.
- Báo cáo Agent đã đo 66 cặp từ 12 HEX ứng viên: 20 cặp từ 4,5:1; 11 cặp từ 3:1 đến dưới 4,5:1; 35 cặp dưới 3:1.
- Các kết quả báo cáo: trắng trên Primary Coral 4,67:1; Primary Coral trên Warm Cream 4,34:1 (không đạt chữ thường); Coastal Teal trên Teal Surface 4,11:1; Border trên trắng 1,34:1. Đề xuất Deep Coral/Deep Teal cho chữ trên nền tương ứng; nghiên cứu viền chức năng/focus ring. Giữ 12 HEX ứng viên, chưa khóa token.
- 0/11 viewport được kiểm thử trên ứng dụng thực tế; chưa tuyên bố đạt WCAG. Cần kiểm thử thiết bị, công nghệ hỗ trợ, luồng thiết yếu và cổng nghiệm thu accessibility.

## 8. Trạng thái bàn giao — 31/12/2026

| Nhóm | Tiến độ |
|---|---:|
| Brand Identity & Visual Foundation | 4/4 |
| Navigation & Layout | 3/3 |
| User Experience & Privacy | 4/4 |
| Connection Experience | 3/3 |
| Accessibility & Motion | 0/2 |
| **Product Design** | **14/16 — 87,5%** |

- Campus Art Direction: 17/17, Bible phê duyệt có điều kiện; VO-A-C01 ON HOLD.
- Design System, Design Tokens, Tech Stack, schema và thuật toán AI: chưa khóa.
- Application source code: chưa bắt đầu; không có pilot người dùng thật.
- Chính sách kiểm duyệt, thời hạn lưu trữ, phương thức xác minh tuổi và tư cách sinh viên: còn mở.
- Hồ sơ nội bộ, mockup và ảnh nghiên cứu không phát hành trên repository.

Tiếp theo: xét duyệt PD-15 → PD-16 Motion Design → Final Product Design Review và vòng duyệt Community Guidelines & Moderation trước khi khóa Design System. Không tự đánh dấu các quyết định còn lại đã hoàn thành.
