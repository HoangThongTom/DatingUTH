# Bộ dữ liệu kiến trúc cơ sở UTH — Bản ứng viên V1.0 RC

> **Nghiên cứu nội bộ, đủ điều kiện chuyển sang định hướng mỹ thuật với một số giới hạn.** Bản tóm tắt công khai dựa trên báo cáo tổng hợp giai đoạn 01 ngày 29/12/2026. Bộ dữ liệu gốc vẫn được giữ riêng và chưa được kiểm toán độc lập. DatingUTH là dự án sinh viên độc lập, không phải dịch vụ chính thức của UTH.

## Phạm vi và kết quả nghiên cứu

Mục tiêu là minh họa các tiểu cảnh cơ sở dễ nhận ra và có chuyển động, không dùng thay bản sao số hay bản đồ đo đạc. Đã lập hồ sơ sáu địa điểm. Báo cáo tổng hợp ghi nhận sáu bảng tham chiếu được phép dùng có giới hạn khi lên ý tưởng, 25 hồ sơ tư liệu (gồm cả tư liệu bị loại hoặc bị hạn chế), 72 mẫu màu, 93 tệp và gói ZIP nội bộ 74,4 MB. Chưa tạo tài sản đồ họa để phát hành.

| Mã cơ sở | Tên hiển thị | Công trình chính | Công trình phụ hoặc hậu cảnh tùy chọn | Giới hạn |
|---|---|---|---|---|
| UTH-CS01 | Võ Oanh | Tòa A có đầu hồi tam giác, bốn cột, lam đỏ và mái xanh | Tòa D và tháp đồng hồ | Không trộn các thời kỳ kiến trúc. Chưa xác minh hiện trạng cổng |
| UTH-CS02 | An Khánh | Ký túc xá có hành lang ngang, ô cam và sảnh tam giác thấp | Landmark 81 có thể làm nền ngoài trường, chưa đối chiếu độc lập | Chưa rõ cổng và khối giảng đường riêng. Không gán tòa tháp cho UTH |
| UTH-CS03 | Tô Ký | Sân với cột xanh và hành lang trắng | Không bắt buộc | Góc nhìn hạn chế. Không khẳng định mặt bằng chữ U hay thêm mặt ngoài ký túc xá, xưởng khi thiếu bằng chứng |
| UTH-CS04 | Đào Trí | Giảng đường màu kem và đào | Sông Nhà Bè và bến | Tư liệu bàn giao tháng 8/2026. Chưa xác minh hiện trạng sau bàn giao hoặc quyền sở hữu tàu |
| UTH-CS05 | Vũng Tàu | Trung tâm đào tạo có lam ngang và khoang xanh bên phải | Không bắt buộc | Chỉ có góc chính diện hạn chế. Địa chỉ 17 và 17A chưa thống nhất. Không tự thêm mái, mặt bên hay cảnh biển |
| UTH-CS06 | Đồng Nai | Sảnh vòm giữa và hai cánh mái đỏ | Sân bóng, có thể thêm cổng theo tư liệu lịch sử | Mới xác minh một phần. Chưa rõ quan hệ tổ chức và tư cách pháp lý của phân hiệu |

Tên và mã là quy ước dự án trừ khi nguồn xác nhận trực tiếp. Không suy ra cơ sở thứ bảy.

## Thống kê tư liệu và mẫu màu

| Cơ sở | Hồ sơ tham chiếu | Mẫu màu |
|---|---:|---:|
| Võ Oanh | 7 | 17 |
| An Khánh | 3 | 10 |
| Tô Ký | 4 | 11 |
| Đào Trí | 6 | 11 |
| Vũng Tàu | 2 | 10 |
| Đồng Nai | 3 | 13 |
| Tổng | 25 | 72 |

Theo báo cáo, 16 hồ sơ có thể dùng ít nhất một phần làm tham chiếu ý tưởng. Chín hồ sơ chỉ để đối chiếu hoặc bị loại. Việc phân loại phục vụ nghiên cứu không cấp quyền sử dụng tác phẩm. Không dùng DT-REF-006 để dựng hình công trình. Màu kiến trúc là trung vị RGB của các vùng ảnh chọn mẫu, chưa được xác nhận là màu sơn thật hoặc bảng màu mỹ thuật đã duyệt.

## Kiểm tra nội bộ theo báo cáo, chưa chạy lại độc lập

Báo cáo tổng hợp ghi nhận các kiểm tra đạt yêu cầu về mã duy nhất, khóa ngoại, số lượng, tính nhất quán HEX/RGB, tái lập 72/72 mẫu màu, sáu điểm địa lý thống nhất giữa CSV/JSON/GeoJSON, SHA-256 của 25 hồ sơ ảnh, đường dẫn tương đối, cờ đánh dấu thông tin chưa chắc chắn, CRC của ZIP và danh mục 93 tệp.

Đã giữ năm tập lệnh lấy mẫu gốc. Riêng Võ Oanh dùng tập lệnh tái lập vì thiếu tập lệnh độc lập ban đầu. Bảng điều khiển mới được kiểm tra cấu trúc. Đợt tổng hợp chưa kiểm tra giao diện trên trình duyệt, tương tác bộ lọc, bố cục thích ứng và chế độ tối. Các kết quả này chưa xác nhận độc lập độ chính xác của kiến trúc, điểm GPS, ngày tháng, quyền sử dụng hoặc cách diễn giải nguồn.

## Tài liệu bàn giao nội bộ, không kèm trong kho mã

- Phiếu mô tả dữ liệu, README, CHANGELOG, FILES và danh mục dự kiến công bố.
- Dữ liệu cơ sở CSV/JSON/GeoJSON, sổ tư liệu, bảng màu, công trình tiêu biểu, ràng buộc thiết kế và bản quyền.
- Sáu thư mục nghiên cứu, bảng tham chiếu, tư liệu riêng, tập lệnh lấy mẫu và kiểm tra.
- Bảng điều khiển nghiên cứu, báo cáo cuối, báo cáo kiểm tra chất lượng và gói ZIP nội bộ.

93 tệp gốc nằm trong thư mục làm việc cục bộ của tác nhân nghiên cứu. Chưa xác nhận đã tải lên. Giữ dữ liệu gốc và sao lưu trước khi dọn dẹp.

## Quản lý dữ liệu và công bố

**Chưa phê duyệt công bố bộ dữ liệu nội bộ.** Chưa có ảnh tham chiếu nào được xác nhận quyền công bố. Trong khi chờ rà soát điều khoản, không đưa lên Git ảnh nguồn, HTML nhúng ảnh, bản xem trước Google Maps, ZIP nội bộ, đường dẫn riêng, dữ liệu cá nhân hoặc siêu dữ liệu GIS và nguồn. Đối chiếu tệp thực tế với danh mục dự kiến công bố trước khi tải thêm.

Khi lên ý tưởng phải tuân thủ điều khoản về ảnh và nền tảng. Quyền nghiên cứu không đồng nghĩa với quyền phân phối lại hoặc biến đổi ảnh. Rà soát tên và thương hiệu UTH cùng quyền của bên thứ ba trước khi phát hành.

## Nguồn công khai để bắt đầu nghiên cứu

- [Cơ sở vật chất UTH](https://ut.edu.vn/articles/co-so-vat-chat-17.html)
- [Cơ sở vật chất theo đơn vị quản lý chất lượng UTH](https://qm.ut.edu.vn/co-so-vat-chat/)
- [Tuyển sinh UTH](https://tuyensinh.ut.edu.vn/)

Đây là các đầu mối trong báo cáo nghiên cứu, chưa được kiểm chứng độc lập ở lần ghi nhận này.

## Mốc tiếp theo tại thời điểm tổng hợp

Theo báo cáo, đã hoàn tất tổng hợp nghiên cứu giai đoạn 01 và có thể lên ý tưởng với điều kiện kèm theo. Khi đó giai đoạn 02 chưa bắt đầu. So sánh các hướng mỹ thuật trên cùng cơ sở có tư liệu và cùng khung hình. Không tự chọn hướng. Kiểm tra giao diện bảng điều khiển vẫn là việc riêng cần thực hiện. Sản xuất tài sản chính thức, viết mã nguồn và công bố dữ liệu vẫn chưa được duyệt.
