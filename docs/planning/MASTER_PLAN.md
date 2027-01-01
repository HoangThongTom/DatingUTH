# DatingUTH — Kế hoạch tổng thể v1.2

**Dự thảo ngày 29/12/2026.** Phân biệt yêu cầu đã xác nhận với đề xuất. Chưa triển khai sản phẩm. Các trạng thái dưới đây phản ánh thời điểm lập kế hoạch. Xem [tiến độ thiết kế](../design/PRODUCT_DESIGN_PROGRESS.md) để biết quyết định mới hơn.

## 1. Tầm nhìn sản phẩm
Dự án sinh viên độc lập có tiềm năng khởi nghiệp quy mô nhỏ, lấy cảm hứng từ DatingVNU. Chưa xác minh tính năng và mức độ phổ biến của đối thủ. Ứng dụng web ưu tiên điện thoại, hỗ trợ hẹn hò và kết nối trong trường bằng hệ thống gợi ý và bản đồ minh họa có chuyển động Campus World. Đề xuất miễn phí bản đầu, phát triển ứng dụng di động riêng sau.

## 2. Yêu cầu đã xác nhận
- Chỉ đăng nhập bằng địa chỉ thuộc tên miền @ut.edu.vn.
- Người dùng tự nguyện nhập thông tin hồ sơ.
- Không truy cập cơ sở dữ liệu, cổng sinh viên, danh sách sinh viên hoặc mật khẩu của trường. Không thu thập tự động hồ sơ sinh viên.
- Mỗi cơ sở UTH có minh họa và chuyển động riêng dựa trên kiến trúc thực tế.
- Không tự nhận có quan hệ chính thức với UTH.

## 3. Điều kiện tham gia và xác thực
Đề xuất phiên bản khả dụng tối thiểu (MVP) chỉ dành cho người từ đủ 18 tuổi. Một số sinh viên năm nhất mới 17 tuổi. Nếu có chế độ ngoài hẹn hò cho người chưa thành niên, cần biện pháp bảo vệ riêng và tách quyền truy cập theo tuổi. Email không chứng minh tuổi, tư cách sinh viên hay danh tính. Trước khi ra mắt, xác minh chính sách email trường, khả năng nhận thư và cách bảo đảm độ tuổi tương xứng. Máy chủ chuẩn hóa và đối chiếu chính xác tên miền, giới hạn thời hạn và số lần thử mã dùng một lần (OTP), bảo vệ phiên đăng nhập và định kỳ xét lại điều kiện tham gia. Chỉ dùng OAuth khi nhà cung cấp của trường hỗ trợ. Không yêu cầu mật khẩu trường. Xin sự đồng ý trước khi thu thập hồ sơ.

## 4. Hành trình người dùng
Trang giới thiệu → đăng nhập bằng email → xác minh OTP → kiểm tra tuổi → đồng ý tham gia → tạo hồ sơ → chọn sở thích, tiêu chí và cơ sở → khám phá → hai bên cùng thích → ghép đôi → trò chuyện. Người dùng có thể hủy ghép đôi, báo cáo, chặn, ẩn hoặc xóa hồ sơ.

## 5. Mô hình và cách thu thập dữ liệu
Đề xuất bắt buộc có email đã xác minh (riêng tư), tên hiển thị, ngày sinh (riêng tư, chỉ hiện tuổi tính được), ảnh, sở thích, mục tiêu kết nối và tiêu chí ghép đôi (riêng tư). Các trường tùy chọn có thể ẩn gồm giới thiệu, giới tính, ngành, khoa, khóa học, chiều cao, tính cách tự mô tả, MBTI, lối sống, hoạt động và cơ sở học tập. Tránh thu thập mã sinh viên, họ tên pháp lý, số định danh, điện thoại, địa chỉ nhà, lịch học hoặc GPS chính xác trừ khi có yêu cầu riêng được giải trình và phê duyệt. Không suy đoán đặc điểm nhạy cảm. Cần sự đồng ý và phân quyền phù hợp cho lựa chọn nhạy cảm.

Nguồn dữ liệu gồm thông tin xác thực, hồ sơ và ảnh do người dùng tạo, các tương tác được phép ghi nhận như thích, bỏ qua và ghép đôi. Chỉ dùng dữ liệu giả lập khi phát triển. Không cần dữ liệu sinh viên thật để bắt đầu.

## 6. Phạm vi và ưu tiên phát hành
| Phiên bản | Tính năng |
|---|---|
| V1 | Xác thực OTP, kiểm tra tuổi, đồng ý tham gia, hướng dẫn ban đầu, hồ sơ và ảnh, sở thích, tiêu chí, chọn cơ sở, khám phá, thích hoặc bỏ qua, ghép đôi hai chiều, gợi ý đơn giản, trò chuyện, thông báo, quyền riêng tư, chặn, báo cáo, hủy ghép đôi, bảng kiểm duyệt, xóa tài khoản và bản đồ minh họa |
| V2 | Thích thầm, tùy chọn gợi ý mở lời bằng AI, kết bạn hoặc học tập sau khi duyệt an toàn, bộ lọc nâng cao, chỉ đường và thống kê cơ sở có bảo vệ quyền riêng tư |
| V3 | Hẹn hò giấu mặt tự nguyện, sự kiện, tâm sự có kiểm duyệt, chủ đề bản đồ theo mùa và gợi ý nâng cao |
| V4 | Ứng dụng riêng cho Android và iOS, có thể mở rộng sang nhiều trường khi được duyệt |

Khi phát triển một mình và thiếu nguồn lực, ưu tiên đơn giản hóa chuyển động và gợi ý, giữ nguyên biện pháp an toàn. Giao dịch xử lý hai lượt thích phải bảo đảm mỗi cặp có tối đa một kết nối. Chỉ cho trò chuyện khi ghép đôi còn hiệu lực và không bên nào chặn bên kia. Thu hồi quyền ngay khi chặn hoặc hủy ghép đôi.

## 7. Campus World
Mỗi cơ sở có minh họa thu nhỏ riêng, thống nhất góc nhìn, bảng màu, tỷ lệ và ánh sáng. Đề xuất dùng Campus World mặc định, tùy chọn bản đồ địa lý để chỉ đường thực tế. Ghi rõ tính minh họa khi hình ảnh không theo địa lý. Hỗ trợ di chuyển, thu phóng, chọn và làm nổi bật cơ sở, chuyển góc nhìn, thẻ thông tin và nút khám phá cơ sở.

Người dùng tự khai báo, có thể bỏ qua, chọn nhiều cơ sở và kiểm soát hiển thị. Chỉ giới thiệu người tự nguyện bật khám phá theo cơ sở. Tránh để bộ lọc hoặc số kết quả tiết lộ cơ sở đã ẩn. Không cung cấp vị trí trực tiếp, lịch sử di chuyển, khoảng cách chính xác hoặc trạng thái hiện diện. Chỉ thống kê tổng hợp khi có ngưỡng quy mô nhóm phù hợp và biện pháp chống suy ngược.

Các đầu mối chưa xác minh khi lập kế hoạch gồm Võ Oanh (02 Võ Oanh), An Khánh (10 đường số 12), Tô Ký (70 Tô Ký), Đào Trí (33 Đào Trí), Vũng Tàu (17 đường 3 tháng 2) và Bình An – Đồng Nai (trung tâm giáo dục). Xác minh tên chính thức, địa chỉ, tọa độ và hoạt động trước khi dùng. Xem [đề bài nghiên cứu](../design/CAMPUS_WORLD_RESEARCH_PROMPT.md).

Đề xuất ban đầu chưa chốt là phong cách anime 2.5D ấm áp với góc nhìn trục đo. Chuyển động gồm mây, lá cây, trái tim trang trí và góc nhìn. Ngày đêm và mùa là tùy chọn. Nhân vật minh họa không đại diện người dùng thật.

## 8. Hệ thống gợi ý
Lọc trước theo tuổi, trạng thái xác minh, quyền hiển thị hồ sơ, tiêu chí hai chiều, danh sách chặn và cơ sở tự nguyện chọn. Sau đó mã hóa sở thích, tính độ tương đồng và xếp hạng người đủ điều kiện. Khởi đầu với lọc theo quy tắc, điểm có trọng số và độ tương đồng cosin dựa trên nội dung. Bản đầu không cần huấn luyện mô hình.

Công thức thử nghiệm tùy chọn S=0.30I+0.20P+0.20G+0.10L+0.10A+0.10C lần lượt xét sở thích, tính cách, mục tiêu, lối sống, hoạt động và cơ sở. Chỉ tính cơ sở khi phù hợp với lựa chọn của người dùng. Chuẩn hóa lại trọng số khi thiếu dữ liệu và tránh tính trùng. Điểm thể hiện độ tương đồng, không dự báo xác suất hẹn hò thành công. Đánh giá bằng phản hồi thực tế. Không suy đoán thuộc tính nhạy cảm hoặc mặc định huấn luyện trên hội thoại riêng. Chỉ dùng lọc cộng tác hoặc kết hợp khi đủ dữ liệu tương tác phù hợp và có sự đồng ý.

## 9. Giao diện và trải nghiệm
Bố cục thích ứng, ưu tiên điện thoại. Đề xuất chế độ sáng và tối. Chủ dự án duyệt nhận diện, bảng màu, phông chữ, biểu trưng và mỹ thuật. Điều hướng dự kiến gồm Khám phá, Cơ sở, Ghép đôi, Trò chuyện và Hồ sơ.

Các màn hình gồm trang mở đầu, giới thiệu và câu hỏi thường gặp, đăng nhập và OTP, tuổi và sự đồng ý, hướng dẫn ban đầu, tạo hồ sơ, sở thích và tiêu chí, bản đồ và thẻ cơ sở, khám phá và chi tiết hồ sơ, thông báo và danh sách ghép đôi, danh sách và phòng trò chuyện, thông báo, xem và sửa hồ sơ, cài đặt, quyền riêng tư, báo cáo, chặn, điều khoản, chính sách riêng tư, quản trị người dùng, báo cáo và phân tích. Hỗ trợ bàn phím, trình đọc màn hình, giảm chuyển động và thiết bị cấu hình thấp.

## 10. Kiến trúc đề xuất
- Next.js, TypeScript, Tailwind CSS, shadcn/ui và Motion.
- FastAPI theo kiến trúc nguyên khối chia mô-đun, gồm hệ thống gợi ý. Dùng NumPy, Pandas và scikit-learn.
- Supabase Auth, PostgreSQL với bảo mật cấp hàng (RLS), Realtime và kho lưu trữ riêng.
- SMTP hoặc dịch vụ email. Kiểm tra khả năng nhận thư trước.
- SVG/WebP và CSS/GSAP cho bản đồ minh họa. Có thể dùng MapLibre với nhà cung cấp ô bản đồ có giấy phép cho chế độ địa lý.
- Docker, GitHub Actions, Pytest, Playwright và OpenAPI.
- Đề xuất Vercel cho giao diện, Cloud Run cho máy chủ, Sentry có lọc dữ liệu cá nhân. Kiểm tra chi phí, vị trí lưu dữ liệu và chính sách.
- MVP chưa cần vi dịch vụ hoặc bộ máy đồ họa 3D. Chưa chốt công nghệ.

Ứng dụng khách → API có xác thực hoặc dịch vụ Supabase giới hạn quyền → cơ sở dữ liệu và kho lưu trữ. Áp dụng phân quyền tại máy chủ và qua RLS. Không để lộ khóa đặc quyền trong trình duyệt.

## 11. Phác thảo cơ sở dữ liệu
Nhà cung cấp quản lý người dùng xác thực. Dự kiến có thông tin xác minh email và tuổi cùng các bảng `profiles`, `photos`, `interests`, `user_interests`, `preferences`, `campuses`, `user_campuses`, `likes`, `passes`, `matches`, `conversations`, `conversation_members`, `messages`, `notifications`, `blocks`, `reports`, `moderation_actions`, `privacy_consents`, `audit_logs`. Chỉ thêm `recommendations` khi có lý do phù hợp.

- `campuses` gồm `id`, `official_name`, `address`, `lat/lon`, mô tả, tham chiếu hình ảnh, nguồn và trạng thái hoạt động.
- `user_campuses` gồm `user_id`, `campus_id`, `is_primary`, `is_visible`, `created_at`. Dùng khóa duy nhất kết hợp và thực thi quyền hiển thị.

Cần thiết kế sơ đồ thực thể – quan hệ (ERD), ràng buộc, hợp đồng API và quy trình chuyển đổi dữ liệu.

## 12. Quyền riêng tư, bảo mật và kiểm duyệt
Giới hạn tần suất OTP, bảo vệ phiên, HTTPS, RLS, phân quyền, xác thực đa yếu tố và phân quyền theo vai trò cho quản trị viên (MFA/RBAC), nhật ký kiểm tra, kho ảnh riêng, URL có hạn, xóa EXIF, kiểm tra tệp tải lên, sao lưu và thử khôi phục, quản lý bí mật, xóa tài khoản và quy định lưu dữ liệu.

Chỉ cho quản trị viên xem chứng cứ cần thiết trong báo cáo và ghi lại lý do. Không cho duyệt hội thoại tùy ý. Xác định quy trình phản hồi báo cáo, chống thư rác, đình chỉ, khiếu nại và xử lý sự cố. Không đưa dữ liệu thật lên GitHub. Trước khi ra mắt phải rà soát quyền riêng tư và pháp lý, gồm quy định Việt Nam áp dụng cho dữ liệu cá nhân, bảo đảm độ tuổi và quyền dùng thương hiệu, ảnh cơ sở. Không theo dõi vị trí.

## 13. Lộ trình tham khảo 12 tuần, chưa cam kết
| Tuần | Kết quả dự kiến |
|---|---|
| 1 | Nghiên cứu đối thủ, khảo sát nhu cầu sinh viên, đánh giá OTP và nghiên cứu kiến trúc cơ sở |
| 2 | Tài liệu yêu cầu sản phẩm, câu chuyện người dùng, phạm vi, quyết định về an toàn, tuổi và quyền riêng tư |
| 3 | Nhận diện được duyệt, hệ thống thiết kế và mẫu thử mỹ thuật cơ sở |
| 4 | ERD, đặc tả API và kiến trúc bảo mật |
| 5 | Xác thực và hồ sơ |
| 6 | Khám phá, chọn cơ sở, thích và bỏ qua |
| 7 | Ghép đôi có kiểm soát giao dịch và trò chuyện |
| 8 | Gợi ý cơ bản và tích hợp Campus World |
| 9 | Tích hợp chức năng |
| 10 | Rà soát kiểm duyệt, quyền riêng tư và bảo mật đã xây dựng xuyên suốt |
| 11 | Kiểm thử và thử nghiệm nội bộ đợt đầu (alpha) |
| 12 | Thử nghiệm giới hạn (beta) hoặc bản ứng viên phát hành nếu đạt điều kiện |

## 14. Kiểm thử và đánh giá
Kiểm thử đơn vị, tích hợp và toàn trình. Bao gồm lỗi OTP, bỏ qua xác thực, truy cập chéo dữ liệu người dùng, suy ra cơ sở ẩn, thao tác chặn và hủy ghép đôi đồng thời, ghép đôi trùng, lạm dụng tệp, xóa tài khoản, giảm chuyển động, hiệu năng di động và khôi phục bản sao lưu.

Đánh giá kích hoạt, hoàn thành xác minh, tỷ lệ ghép đôi, bắt đầu trò chuyện, duy trì người dùng, độ bao phủ và đa dạng, độ trễ, lỗi và xử lý báo cáo. Chỉ dùng Precision@K, Recall@K và NDCG@K khi có nhãn phản hồi có ý nghĩa. Đề xuất khảo sát ít nhất 100 người, thử alpha với 20–30 người, beta với 50–100 người và đặt mục tiêu 500 đăng ký khi ra mắt. Đây là mục tiêu, chưa phải dự báo.

## 15. Cấu trúc kho mã dự kiến
`frontend/`, `backend/app/recommendation/`, `backend/tests/`, `ai-engine/` (sổ tay phân tích và dữ liệu giả lập), `database/migrations/`, `database/policies/`, `infrastructure/`, `docs/planning/`, `docs/research/`, `docs/design/`, `docs/architecture/`, `docs/api/`, `docs/security/`, `.github/workflows/`, `.env.example`, `.gitignore`, `README.md`. Chưa tạo khung mã nguồn hoặc chọn giấy phép.

## 16. Rủi ro và điều kiện phát hành
Rủi ro gồm không nhận được thư, khai sai tuổi, tài khoản ngoài trường, quấy rối, lộ dữ liệu, mật độ người dùng thấp, gợi ý chưa kiểm chứng, chi phí đám mây, quyền sử dụng tài sản và thương hiệu, thiếu nhân sự kiểm duyệt. Phải đánh giá trước khi triển khai. Phát hành công khai cần vượt qua kiểm thử an toàn, xác minh đáng tin cậy, đủ năng lực kiểm duyệt, có chính sách dữ liệu và được chủ dự án phê duyệt.

## 17. Tình trạng và việc tiếp theo tại thời điểm lập dự thảo
Đã thống nhất ý tưởng và giới hạn dữ liệu. Kế hoạch còn ở dạng dự thảo. Dự án cần minh họa cơ sở nhưng chưa duyệt phong cách ở mốc này. Nghiên cứu DatingVNU, khảo sát nhu cầu, xác minh danh sách và kiến trúc cơ sở từ nguồn có thẩm quyền, thử OTP, thống nhất cách kiểm tra tuổi, quyền riêng tư, quyền thương hiệu và ngân sách. Duyệt yêu cầu và định hướng mỹ thuật trước khi viết mã hoặc tạo tài sản chính thức.
