# DatingUTH

> Cùng trường, cùng tần số, biết đâu cùng tương lai.

**Your campus. Your connection.**

DatingUTH là dự án sinh viên độc lập hướng đến nền tảng hẹn hò và kết nối cộng đồng sinh viên Trường Đại học Giao thông vận tải TP.HCM (UTH), kết hợp hệ thống gợi ý và bản đồ minh họa tương tác **UTH Campus World**.

> **Trạng thái:** Product Research & Planning — chưa có ứng dụng chạy được. DatingUTH không phải sản phẩm chính thức của UTH, không hàm ý được trường tài trợ hay phê duyệt.

## Concept

- Đăng nhập bằng email `@ut.edu.vn`, dự kiến xác thực bằng OTP.
- Sinh viên tự nhập hồ sơ, sở thích, ảnh và cơ sở học tập.
- Không truy cập cơ sở dữ liệu, cổng sinh viên hay danh sách sinh viên của trường.
- Khám phá hồ sơ, Like/Pass, ghép đôi hai chiều và nhắn tin sau khi match.
- Recommendation System dựa trên sở thích và tiêu chí kết nối.
- UTH Campus World: từng cơ sở được minh họa riêng theo kiến trúc thực tế, có animation và tương tác khám phá.
- Quyền riêng tư, chặn, báo cáo, unmatch và xóa tài khoản ngay từ MVP.

## Documentation

| Tài liệu | Nội dung |
|---|---|
| [Project Master Plan](docs/planning/MASTER_PLAN.md) | Phạm vi, yêu cầu, kiến trúc đề xuất, AI, bảo mật và roadmap |
| [UTH Campus World — AI Research Prompt](docs/design/CAMPUS_WORLD_RESEARCH_PROMPT.md) | Prompt nghiên cứu kiến trúc, art direction và quy trình sản xuất asset |

## Technology stack (proposed)

Next.js · TypeScript · Tailwind CSS · FastAPI · PostgreSQL · Supabase · NumPy · scikit-learn · SVG/WebP · GSAP

Stack chưa được khóa; ưu tiên web mobile-first và thử nghiệm quy mô nhỏ trước khi mở rộng.

## Development status

- [x] Initial concept and core data constraints
- [x] Draft master plan
- [x] Campus World concept and research brief
- [ ] Validate campus locations, architectural references and email OTP
- [ ] Confirm age eligibility, privacy and branding policies
- [ ] Approve art direction and product requirements
- [ ] Finalize architecture, database and APIs
- [ ] Implement and test MVP
- [ ] Closed beta and launch readiness review

## Privacy & safety

Email trường chỉ xác nhận quyền kiểm soát hộp thư, không tự chứng minh tuổi hay tình trạng sinh viên hiện tại. MVP dự kiến dành cho người từ 18 tuổi, nhưng cơ chế kiểm tra tuổi chưa chốt. Không theo dõi GPS, không hiển thị vị trí thực của sinh viên. Chỉ sử dụng dữ liệu giả lập trong repository; không commit dữ liệu cá nhân, tin nhắn, ảnh hồ sơ hay bí mật hệ thống.

Chưa có license phần mềm hoặc quyền sử dụng thương hiệu/ảnh được xác nhận. Không coi tài liệu này là giấy phép sử dụng tài sản bên thứ ba.
