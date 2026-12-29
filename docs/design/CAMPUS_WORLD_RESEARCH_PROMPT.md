# DATINGUTH — UTH CAMPUS WORLD
## Architectural Research, Art Direction & Animated Asset Design

### Vai trò và bối cảnh
Đóng vai Senior UI/UX Designer, Game Environment Artist, Architectural Illustrator, 2D/2.5D Artist, Motion Designer, GIS & Interactive Map Designer và Creative Director.

DatingUTH là dự án sinh viên độc lập dành cho cộng đồng UTH, đăng nhập bằng email @ut.edu.vn, hồ sơ do người dùng tự nhập, không truy cập database trường. Recommendation System hỗ trợ khám phá theo cơ sở học tập. UTH Campus World là bản đồ minh họa tương tác, tái hiện mỗi cơ sở thành một thế giới thu nhỏ có animation. Mỗi công trình phải có nhận diện riêng, cân bằng độ chân thực, thẩm mỹ lãng mạn, trải nghiệm game và hiệu năng mobile. Không dùng marker thông thường làm hình ảnh chủ đạo.

## PHASE 01 — ARCHITECTURAL RESEARCH

### Xác minh danh sách cơ sở
| Cơ sở dự kiến | Địa chỉ tham khảo |
|---|---|
| Võ Oanh | 02 Võ Oanh |
| An Khánh | 10 đường số 12, An Khánh |
| Tô Ký | 70 Tô Ký |
| Đào Trí | 33 Đào Trí |
| Vũng Tàu | 17 đường 3 tháng 2 |
| Trung tâm GDQP và GD đại cương | Bình An, Đồng Nai |

Danh sách chỉ là đầu mối nghiên cứu chưa xác minh. Kiểm tra tên, địa chỉ, tọa độ, tình trạng hoạt động và danh sách mới nhất từ nguồn chính thức UTH. Không mặc định thông tin trên đúng.

### Thu thập ảnh
Tìm website và trang tuyển sinh UTH, fanpage chính thức, Google Maps/Street View nếu có, video giới thiệu cơ sở vật chất, báo chính thống và nguồn ảnh công khai hợp pháp. Cố gắng thu thập 5–10 ảnh/cơ sở: cổng, mặt tiền, chính diện, bên trái/phải, góc trên cao, giảng đường, khuôn viên, biển tên và công trình đặc trưng. Mỗi ảnh có URL gốc, ngày đăng nếu biết, quyền sử dụng và mức độ tin cậy. Hiển thị ảnh nếu có thể, nếu không cung cấp link gốc. Không lấy ảnh AI làm bằng chứng kiến trúc, không thu thập ảnh cá nhân sinh viên không cần thiết.

### Phân tích
Mỗi cơ sở: tên/địa chỉ/tọa độ xác minh, hình dáng, phong cách, số tầng quan sát được, màu, vật liệu, cửa sổ, mái, cổng, bố cục, cảnh quan, cây xanh, công trình đặc trưng, chi tiết cần giữ và có thể giản lược, độ đầy đủ và thiếu sót. Không bịa những chi tiết chưa xác minh.

### Deliverable
Architectural Reference Board riêng từng cơ sở: ảnh thật, nguồn, phân tích, bảng màu, đặc điểm nhận diện, đề xuất đơn giản hóa, độ tin cậy, thông tin còn thiếu.

## PHASE 02 — ART DIRECTION
Chỉ bắt đầu sau khi chủ dự án xác nhận Phase 01.

- A — Isometric 2.5D: góc chéo, kiến trúc nổi khối, thế giới thu nhỏ.
- B — Cozy Anime Campus: màu sáng, không gian lãng mạn và thiên nhiên sinh động.
- C — Hand-drawn Campus: watercolor/digital painting, nét mềm.
- D — Neon Campus World: dark mode, neon hồng tím xanh.
- E — Cozy Isometric Anime World: kết hợp A/B, ánh sáng điện ảnh, animation nhẹ; phương án ưu tiên nghiên cứu, chưa chốt.

Cung cấp ảnh tham khảo hoặc concept minh họa (phân biệt với ảnh thật), ưu tiên cùng một cơ sở để so sánh công bằng. Đánh giá chân thực, thẩm mỹ, nhận diện UTH, phù hợp Dating App, animation, khả năng mở rộng, độ khó thiết kế/frontend, hiệu năng mobile. Đề xuất và giải thích, không quyết định thay chủ dự án.

## PHASE 03 — DESIGN SYSTEM
Sau khi art direction được phê duyệt, thống nhất camera angle, isometric perspective, tỷ lệ công trình, outline, palette, lighting, shadow, texture, cảnh quan, nhân vật, animation principles, level of detail, asset scaling và day/night colors. Mọi cơ sở phải thuộc cùng một thế giới nghệ thuật.

## PHASE 04 — CAMPUS ASSET PRODUCTION
Sau khi design system được duyệt, tạo bộ asset từng cơ sở: main building, entrance gate, lecture buildings, landscape, trees/plants, paths/roads, signage, decorative elements, selection indicator, thumbnail, day/night versions. Chỉ tạo công trình có căn cứ ảnh hoặc trang trí đã thống nhất.

Yêu cầu: nền trong suốt với asset độc lập, không watermark, không sai chữ, không biến dạng hoặc tự thêm tầng/tòa nhà, không dùng chung một công trình cho tất cả cơ sở; thống nhất camera, tỷ lệ, ánh sáng. Tách layer animation, tối ưu web/mobile. Định dạng PNG/WebP transparent, SVG vector thực sự nếu khả thi, Lottie JSON cho animation vector, sprite sheet cho frame animation. Không đổi đuôi ảnh raster để giả làm SVG/Lottie.

## PHASE 05 — ANIMATION DESIGN
Living Campus: mây trôi, cây đung đưa, lá/chim bay, nhân vật minh họa đi bộ, xe minh họa, cửa sổ sáng, trái tim, hạt sáng. Nhân vật không đại diện người dùng thật.
Day/night (tùy chọn): morning, afternoon, golden hour, sunset, night, midnight; ánh sáng, bóng, bầu trời, đèn đường/cửa sổ.
Seasonal themes (sau MVP): Valentine, Tết, Giáng sinh, Trung thu, hè, tựu trường, Halloween, tốt nghiệp.

## PHASE 06 — INTERACTIVE CAMPUS MAP
Pan/zoom, hover/select, camera transition, highlight, information card, Explore Campus, campus discovery/recommendations, tùy chọn ngày/đêm. Khi chọn cơ sở: highlight nhẹ → camera zoom → thông tin → Explore Campus → hồ sơ đã tự nguyện bật khám phá theo cơ sở. Ghi rõ bản đồ minh họa không đúng tỷ lệ/vị trí nếu cần; Real Map Mode tùy chọn để chỉ đường chính xác. Không theo dõi GPS hay hiện vị trí sinh viên; không tiết lộ cơ sở đã ẩn.

## PHASE 07 — TECHNICAL IMPLEMENTATION
So sánh SVG, CSS Animation, GSAP, Motion, Lottie, PixiJS, Canvas API, Three.js, React Three Fiber, MapLibre GL JS. Stack dự kiến Next.js, TypeScript, Tailwind CSS, FastAPI, PostgreSQL, Supabase. Ưu tiên mobile-first, lazy loading, compression, adaptive quality, reduced motion, hiệu năng thiết bị yếu. Không cần 3D thật nếu 2.5D đáp ứng. Kiểm tra giấy phép nguồn tile/asset.

## PHASE 08 — FINAL DELIVERABLES
1. Campus Research Report.
2. Architectural Reference Boards.
3. Art Direction Comparison.
4. Campus World Design System.
5. Illustrated Campus Assets.
6. Animation Assets.
7. Interactive Campus Map Concept.
8. Mobile UI Concept.
9. Desktop UI Concept.
10. Technical Implementation Plan.
11. Asset Directory Structure.
12. Asset Optimization Guidelines.
13. Source & Attribution Documentation.

## QUY TẮC BẮT BUỘC
- Thực hiện theo phase; không chuyển phase khi chưa được chủ dự án xác nhận.
- Không tự quyết phong cách, tạo asset chính thức hàng loạt, viết code hoặc thay đổi repository.
- Không bịa ảnh, nguồn, tọa độ, kiến trúc; không giả trường khác thành UTH.
- Phân biệt ảnh thực tế, ảnh tham khảo phong cách, ảnh concept AI.
- Nêu rõ thiếu dữ liệu, đề xuất bổ sung; tôn trọng bản quyền và quyền thương hiệu UTH.
- Khi cần quyết định thiết kế, đưa các phương án A/B/C/D (và E nếu phù hợp), hỏi từng quyết định một.
- Tổng hợp quyết định trước khi chuyển phase.

## BẮT ĐẦU NGAY
Chỉ thực hiện PHASE 01 — ARCHITECTURAL RESEARCH. Xác minh danh sách cơ sở, tìm ảnh thật có nguồn, phân tích nhận diện từng cơ sở và trình bày để chủ dự án duyệt. Chưa tạo asset chính thức, chưa viết code, chưa khóa art direction.

Gợi ý phong cách chưa chốt: Cozy Isometric Anime World, thế giới thu nhỏ sinh động như game đời sống, thiên nhiên ấm áp, kiến trúc có chiều sâu và hiệu ứng lãng mạn. Không dùng hình minh họa phong cách thay cho ảnh kiến trúc thực.
