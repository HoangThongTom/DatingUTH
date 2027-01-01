# UTH Campus World — Giai đoạn 02 · Định hướng mỹ thuật

**Trạng thái** — Hoàn thành, phê duyệt có điều kiện
**Mốc tiếp theo** — Vòng duyệt ý tưởng 01 đã sẵn sàng để xem xét, chưa duyệt sản xuất
**Cập nhật** — 29/12/2026

Bản tóm tắt công khai ghi nhận định hướng được duyệt theo biên bản bàn giao tại thời điểm trên. Cẩm nang mỹ thuật nội bộ, đặc tả sản xuất cuối cùng và bộ tài sản đồ họa không nằm trong bản này. Các giai đoạn Campus World tách biệt với lộ trình tổng thể DatingUTH.

## Danh mục quyết định

Chủ dự án đã xác nhận cả 17 quyết định. Các tỷ trọng thể hiện ưu tiên sáng tạo định tính, không quy định ngân sách kỹ thuật.

| Mã | Chủ đề | Định hướng đã xác nhận |
|---|---|---|
| AD-01 | Phong cách | Thế giới anime thu nhỏ theo góc nhìn trục đo, 2.5D ấm áp, trưởng thành và cao cấp |
| AD-02 | Cách điệu kiến trúc | 60% mô hình thu nhỏ cách điệu, 40% anime bán hiện thực |
| AD-03 | Góc nhìn | Phép chiếu trục đo mềm mại, thích ứng với tư liệu hiện có, không xoay 360° |
| AD-04 | Tỷ lệ | Thu nhỏ cân đối theo từng công trình, giữ bản sắc kiến trúc |
| AD-05 | Nét vẽ | Viền màu mềm mại tùy ngữ cảnh |
| AD-06 | Bảng màu | Ấm áp, mang chất điện ảnh, điều chỉnh dựa trên màu kiến trúc tham khảo |
| AD-07 | Vật liệu | Phối chất liệu hội họa linh hoạt, 60% chuyển sắc mềm, 30% vẽ tay, 10% màu phẳng |
| AD-08 | Ánh sáng | Chiếu sáng điện ảnh thích ứng, 50% định hướng, 30% điện ảnh, 15% môi trường, 5% khí quyển |
| AD-09 | Cảnh quan | Anime ấm áp, linh hoạt, 55% tự nhiên, 25% lãng mạn, 15% tối giản, 5% chi tiết |
| AD-10 | Nhân vật nền | Chỉ dùng người lớn hư cấu, 65% anime thu nhỏ, 30% bóng dáng, 5% chi tiết bán hiện thực |
| AD-11 | Ngày và đêm | Chu kỳ kết hợp sáu trạng thái mỹ thuật, tự động theo giờ Việt Nam và cho phép chọn thủ công |
| AD-12 | Thời tiết | Bốn trạng thái nghệ thuật thích ứng cho MVP. Tỷ trọng nghiên cứu gồm 30% trời quang, 40% có mây rải rác, 15% âm u, 15% mưa nhẹ |
| AD-13 | Chuyển động | Chuyển động môi trường thích ứng, 65% tự nhiên, 25% điện ảnh, 10% khoảng lặng |
| AD-14 | Chủ đề theo mùa | Phù hợp Việt Nam, 55% quanh năm, 20% nhiệt đới, 15% văn hóa, 10% lãng mạn. MVP dùng chủ đề quanh năm |
| AD-15 | Bố cục bản đồ | Các mô hình cơ sở liên kết linh hoạt, 50% độc lập, 25% liên tục, 15% lấy cảm hứng địa lý, 10% không khí thống nhất |
| AD-16 | Tương tác | Trải nghiệm cơ sở thích ứng, 55% khám phá, 25% điện ảnh, 15% tối giản, 5% tương tác nhỏ |
| AD-17 | Tối ưu di động | Thích ứng theo khả năng thiết bị, 50% cân bằng, 30% tăng dần, 15% hiệu năng, 5% chất lượng tối đa |

## Nhận diện và trải nghiệm

- Hình ảnh đặc trưng là giờ vàng với mây rải rác.
- Cảnh lãng mạn tham chiếu là ban đêm có mưa nhẹ.
- Cảnh đối chiếu kiến trúc là buổi chiều trời quang.
- Sáu mô hình tiểu cảnh độc lập trên nền mềm cùng thuộc một thế giới minh họa. Không dùng thay bản đồ địa lý hoặc bản sao số.
- Bố trí so le trên di động và máy tính. Có toàn cảnh, di chuyển, thu phóng, tập trung vào cơ sở, thẻ thông tin và nút khám phá cơ sở riêng.
- Điều khiển riêng thời gian, thời tiết nghệ thuật, chủ đề, chất lượng hình ảnh và chuyển động. Mặc định dùng chủ đề quanh năm và tự động chọn chất lượng. Mức cân bằng là mốc tham chiếu mỹ thuật.
- Danh sách cơ sở, bàn phím, trình đọc màn hình, chế độ giảm chuyển động và cảnh tĩnh là yêu cầu thiết kế, chưa xác minh triển khai.
- Tải dần theo thứ tự giao diện và danh sách thiết yếu → tổng quan → chi tiết thường → chi tiết khi tập trung → hiệu ứng tùy chọn.
- Không hiển thị vị trí trực tiếp, GPS, trạng thái trực tuyến hoặc nhân vật nền có thể nhận dạng. Không tự công khai hồ sơ. Khám phá là chức năng riêng, phải tôn trọng điều kiện tham gia, sự đồng ý và thao tác chặn. Chế độ hẹn hò yêu cầu thiết kế an toàn cho người từ đủ 18 tuổi. Email trường không đủ chứng minh tuổi hoặc tình trạng theo học.

## Bằng chứng và quản lý

Bộ dữ liệu giai đoạn 01 vẫn là bản ứng viên nội bộ V1.0 RC. Theo báo cáo, sáu cơ sở có 25 hồ sơ tham chiếu (16 hồ sơ nghiên cứu có điều kiện, 9 hồ sơ bị loại hoặc chỉ để đối chiếu), 93 tệp và 72 mẫu màu có thể tái lập (49 kiến trúc, 21 môi trường, 2 vùng lân cận). Chưa xác nhận quyền công bố ảnh nào (0/25). Không gán hai mẫu màu lân cận cho tòa D.

Báo cáo rà soát cuối ghi nhận đã kiểm tra mã băm của 25/25 tư liệu, đối chiếu khớp 93/93 tệp giữa gói ZIP và bản cục bộ, tái lập 72/72 mẫu màu. Dự thảo cẩm nang nội bộ gồm 20 chương, 8 phụ lục và sáu hồ sơ cơ sở. Báo cáo ghi nhận đạt các kiểm tra về tính nhất quán nội dung Markdown/HTML, điều hướng, tìm kiếm, chế độ sáng tối và bố cục trên Edge chạy không giao diện ở kích thước máy tính và điện thoại. Các kết quả này chỉ áp dụng cho tài liệu, chưa được kiểm chứng độc lập hoặc đo hiệu năng thiết bị. Còn phải kiểm tra thiết bị thật, khả năng tiếp cận trên trình duyệt, giao diện bảng điều khiển giai đoạn 01 và quyền sử dụng nguồn.

| Hạng mục | Trạng thái |
|---|---|
| AD-01–AD-17 | Đã xác nhận 17/17 |
| Rà soát mỹ thuật cuối | Đã duyệt |
| Cẩm nang mỹ thuật v1.0 | Duyệt có điều kiện |
| Campus World giai đoạn 02 | Hoàn thành, duyệt có điều kiện |
| Bàn giao và hướng dẫn phiên sau | Đã chuẩn bị nội bộ |
| Vòng duyệt ý tưởng 01 | Sẵn sàng xem xét, chờ phê duyệt |
| Hệ thống thiết kế | Chưa chốt |
| Sản xuất bản ý tưởng và tài sản đồ họa | Chưa duyệt |
| Giai đoạn 03 | Chưa bắt đầu |
| Phát hành công khai ảnh nguồn, tài sản hoặc ứng dụng | Chưa duyệt |

## Giới hạn theo cơ sở

| Cơ sở | Đặc điểm phải giữ và giới hạn |
|---|---|
| Võ Oanh | Tòa A có đầu hồi, bốn cột tròn, lam đỏ, mái xanh và bậc thềm rộng. Tòa D là công trình phụ riêng |
| An Khánh | Nhịp hành lang ký túc xá, ô cam và sảnh vào. Không suy đoán đường chân trời hay cổng |
| Tô Ký | Sân quan sát được, cột xanh, hành lang trắng và cầu thang. Không suy ra mặt bằng chữ U |
| Đào Trí | Khối giảng đường kem và đào cùng môi trường quan sát được. Không tự dựng bố cục bến hoặc vị trí so với mặt nước |
| Vũng Tàu | Mặt chính, lam ngang, khoang xanh. Không suy đoán mái, mặt bên hoặc bãi biển |
| Đồng Nai | Vòm giữa và hai cánh mái đỏ. Không suy diễn tư cách pháp lý phân hiệu hay chức năng tòa nhà |

## Mốc tiếp theo — Thử nghiệm kiến trúc VO-A

Đề xuất đầu tiên VO-A-C01 chỉ gồm tòa A tại Võ Oanh. Dùng VO-REF-003 làm tư liệu nghiên cứu chính. VO-REF-007 chỉ dùng đối chiếu lối vào. Xét quyền sử dụng từng tư liệu trước khi sản xuất.

- Giờ vàng, mây rải rác, chủ đề quanh năm, mức chi tiết tham chiếu LOD 1 và nền tiểu cảnh mềm.
- Giữ đầu hồi, bốn cột tròn, lam đỏ, mái xanh và bậc thềm rộng.
- Mẫu đầu chưa gồm tòa D, tháp đồng hồ, cổng chưa xác minh, nhân vật, chuyển động, giao diện hoặc trang trí lễ hội. Vẫn giữ tòa D trong hồ sơ nghiên cứu.
- Duyệt riêng phạm vi sử dụng nguồn, góc nhìn và đề bài ý tưởng trước khi tạo ảnh.
- Rà soát kiến trúc và mỹ thuật trước khi tạo biến thể. Đo hiệu năng kết xuất và thiết bị trước khi mở rộng sản xuất.

Góc nhìn chính xác, mã HEX, thời lượng chuyển động, ngân sách bộ nhớ bề mặt, số khung hình mỗi giây và bộ kết xuất vẫn đang nghiên cứu. PWA, thời tiết thực, gói sự kiện theo mùa và chất lượng hình ảnh nâng cao được hoãn hoặc cần xác minh. Chưa xác nhận hoàn thành mã nguồn hay tài sản sản xuất.

## Tài liệu liên quan

- [Bộ dữ liệu cơ sở V1.0 RC](../research/CAMPUS_DATASET_V1_RC.md)
- [Đề bài nghiên cứu Campus World](CAMPUS_WORLD_RESEARCH_PROMPT.md)
- [Kế hoạch tổng thể V1.2](../planning/MASTER_PLAN.md)

Cẩm nang nội bộ, ảnh nguồn, kho nghiên cứu, tệp bàn giao và đường dẫn cục bộ được giữ riêng.
