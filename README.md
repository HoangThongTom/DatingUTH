<div align="center">

# 💗 DatingUTH

### Your campus. Your connection.

*Cùng trường, cùng tần số, biết đâu cùng tương lai.*

![Status: Product Design](https://img.shields.io/badge/Status-Product%20Design-DB2777?style=for-the-badge)
![Product Design: 14/16](https://img.shields.io/badge/Product%20Design-14%2F16%20(87.5%25)-0F766E?style=for-the-badge)
![Plan: V1.2](https://img.shields.io/badge/Master%20Plan-V1.2-7C3AED?style=for-the-badge)
![Platform: Web](https://img.shields.io/badge/Platform-Web%20First-2563EB?style=for-the-badge)
![Project: Independent](https://img.shields.io/badge/Project-Independent-0F766E?style=for-the-badge)

**Student Dating Platform · Recommendation System · Animated Campus World**

[Giới thiệu](#-giới-thiệu) · [Tính năng](#-tính-năng) · [Campus World](#-uth-campus-world) · [AI Matching](#-recommendation-system) · [Roadmap](#-roadmap) · [Tài liệu](#-tài-liệu)

</div>

> [!IMPORTANT]
> DatingUTH đang trong giai đoạn thiết kế sản phẩm và lập kế hoạch kỹ thuật; đã kết thúc thử nghiệm Campus World trên công trình hư cấu, chưa có ứng dụng hẹn hò hoạt động hoặc bản triển khai công khai. Đây là dự án sinh viên độc lập, không phải sản phẩm chính thức của Trường Đại học Giao thông vận tải TP.HCM (UTH). Các tính năng, công nghệ và mốc thời gian dưới đây là định hướng phát triển, không phải tính năng đã hoàn thành.

---

## 📌 Tiến độ hiện tại — 31/12/2026

### Biểu đồ tiến độ tổng quan

```mermaid
pie showData
    title Checklist toàn dự án — 50,0% hạng mục đã đánh dấu hoàn thành
    "Đã hoàn thành" : 12
    "Chưa hoàn thành" : 12
```

| Phạm vi theo dõi | Tiến độ trực quan | Hoàn thành |
|---|:---|---:|
| Checklist toàn dự án | `████████░░░░░░░░` | **12/24 · 50,0%** |
| Campus World Art Direction (quyết định AD) | `████████████████` | 17/17 · 100% |
| Product Design (quyết định PD) | `██████████████░░` | **14/16 · 87,5%** |

### Tiến độ từng nhóm Product Design

| Nhóm | Tiến độ | Hoàn thành |
|---|:---|---:|
| 01 · Brand Identity & Visual Foundation | `████████████████` | 4/4 · 100% |
| 02 · Navigation & Layout | `████████████████` | 3/3 · 100% |
| 03 · User Experience & Privacy | `████████████████` | 4/4 · 100% |
| 04 · Connection Experience | `████████████████` | 3/3 · 100% |
| 05 · Accessibility & Motion | `░░░░░░░░░░░░░░░░` | 0/2 · 0% |
| **Tổng Product Design** | `██████████████░░` | **14/16 · 87,5%** |

> Tỷ lệ checklist = số mục đã đánh dấu hoàn thành / tổng số mục trong Progress checklist bên dưới. Các mục không có trọng số nên đây không phải tỷ lệ hoàn thành mã nguồn, khối lượng công việc hay mức sẵn sàng phát hành. 100% quyết định Art Direction vẫn là phê duyệt có điều kiện; 87,5% chỉ là tiến độ Product Design. Biểu đồ là snapshot được cập nhật cùng các checkpoint, không tự động đồng bộ khi sửa checklist.

### Trạng thái chi tiết

| Hạng mục | Trạng thái |
|---|---|
| Nghiên cứu kiến trúc | Hoàn thành có điều kiện |
| Campus World Art Direction | 17/17 quyết định; Bible phê duyệt có điều kiện |
| Thử nghiệm công trình hư cấu SVG / Blender / ARS / Web | Hoàn thành R&D; bằng chứng khả thi kỹ thuật |
| Group 01 — Brand Identity & Visual Foundation | 4/4 |
| Group 02 — Navigation & Layout | 3/3 |
| Group 03 — User Experience & Privacy | 4/4 |
| Group 04 — Connection Experience | 3/3 |
| Group 05 — Accessibility & Motion | 0/2 |
| Product Design | **14/16 — 87,5%** |
| PD-15 — Accessibility | D+ đề xuất, chờ phê duyệt |
| PD-16 — Motion Design | Chưa xét duyệt |
| Community Guidelines & Moderation | Draft v0.1 — chờ duyệt riêng |
| VO-A-C01 | ON HOLD — quyền sử dụng chưa xác nhận |
| Design System / Tech Stack | Chưa khóa |
| Source code ứng dụng | Chưa bắt đầu |

Chi tiết: [Tiến độ Product Design và tổng kết R&D](docs/design/PRODUCT_DESIGN_PROGRESS.md).

---

## 💡 Giới thiệu

DatingUTH là dự án xây dựng nền tảng hẹn hò và kết nối dành cho cộng đồng sinh viên UTH, lấy cảm hứng từ ý tưởng dating nội bộ trường đại học. Thay vì chỉ hiển thị hồ sơ ngẫu nhiên, dự án hướng đến trải nghiệm khám phá theo sở thích, mục tiêu kết nối và cơ sở học tập.

Điểm nhấn của sản phẩm là **UTH Campus World** — bản đồ tương tác với các cơ sở được tái hiện bằng hình minh họa kiến trúc riêng, mang cảm giác khám phá một thế giới thu nhỏ.

### Mục tiêu

- Xây dựng môi trường kết nối với quyền truy cập giới hạn bằng email trường.
- Đưa Recommendation System vào một bài toán có người dùng thực tế.
- Tạo trải nghiệm khám phá cơ sở học tập bằng hình vẽ và animation.
- Tôn trọng quyền tự quyết, quyền riêng tư và an toàn của người dùng.
- Phát triển sản phẩm từ nghiên cứu, thiết kế, kỹ thuật đến kiểm thử và vận hành.

### Nguyên tắc dữ liệu

| Hạng mục | Định hướng |
|---|---|
| Đăng nhập | Passwordless theo lớp; OTP email trường có điều kiện, Passkey nghiên cứu nâng cao, SSO chỉ khi UTH cho phép |
| Hồ sơ | Sinh viên tự nhập và tự quản lý |
| Dữ liệu nhà trường | Không truy cập database, cổng sinh viên hoặc danh sách sinh viên |
| Nguồn dữ liệu AI | Hồ sơ tự khai và phản hồi tương tác được phép sử dụng |
| Vị trí | Chỉ cơ sở học tập tự chọn; không theo dõi GPS |
| Độ tuổi | MVP hẹn hò 18+ đã xác nhận; cơ chế bảo đảm độ tuổi chưa chốt |
| Phạm vi | Web mobile-first trước, ứng dụng native sau |

Xác thực email chỉ chứng minh quyền kiểm soát hộp thư, không tự chứng minh danh tính, tuổi hay tình trạng sinh viên hiện tại.

---

## ✨ Tính năng

| Module | Mô tả | Phiên bản dự kiến |
|---|---|---|
| Authentication | Đăng nhập email UTH, OTP, quản lý phiên | V1 |
| Eligibility & Consent | Xác minh độc lập tuổi 18+, tư cách sinh viên và email; đồng thuận, xem trước và kích hoạt hồ sơ | V1 |
| Personal Profile | Tên hiển thị, ảnh, bio, ngành, sở thích | V1 |
| Preferences | Tiêu chí tìm kiếm, mục tiêu kết nối, quyền hiển thị | V1 |
| Discovery | Một hồ sơ mỗi lần, ưu tiên tính cách, Like/Pass và hoàn tác Pass có điều kiện | V1 |
| Mutual Matching | Like hai chiều, kiểm tra quyền máy chủ; rút Like trước Match, không ép nhắn tin | V1 |
| Real-time Chat | Text-first: văn bản, emoji, reply, Delete for Me; gửi ảnh và giọng nói sau MVP | V1 |
| UTH Campus World | Bản đồ minh họa động, chọn và khám phá cơ sở | V1 |
| Recommendation | Xếp hạng hồ sơ đủ điều kiện bằng thuật toán gợi ý | V1 |
| Privacy & Safety | Privacy Center, quyền từng trường, block/unmatch/report, khiếu nại, xuất và xóa dữ liệu | V1 |
| Administration | Kiểm duyệt theo vụ việc, bằng chứng tối thiểu, RBAC, audit log và khiếu nại | V1 |
| Secret Crush / AI Icebreaker | Crush bí mật và gợi ý mở đầu trò chuyện | V2 |
| Friendship / Study Mode | Tìm bạn bè, bạn học và đồng đội; cần đánh giá an toàn riêng | V2 |
| Campus Events / Seasonal Themes | Sự kiện và chủ đề bản đồ theo mùa | V3 |
| Native Mobile | Android / iOS | V4 |

### User journey

```mermaid
flowchart TD
    A["Truy cập DatingUTH"] --> B["Nhập email @ut.edu.vn"]
    B --> C{"Xác thực OTP"}
    C -->|Không hợp lệ| B
    C -->|Thành công| D{"Đã xác minh đủ 18+ và tư cách sinh viên?"}
    D -->|Không| X["Không mở chế độ hẹn hò"]
    D -->|Có| E["Đồng ý điều khoản và quyền riêng tư"]
    E --> F["Tự tạo hồ sơ và sở thích"]
    F --> G["Chọn tiêu chí; campus tùy chọn"]
    G --> P["Xem trước và chủ động kích hoạt hồ sơ"]
    P --> H["Discovery / Campus World"]
    H --> I{"Hai bên cùng Like?"}
    I -->|Chưa| H
    I -->|Có| J["Mutual Match"]
    J --> K["Real-time Chat"]
    K --> L["Unmatch / Block / Report khi cần"]
```

### Hồ sơ cá nhân

| Nhóm | Dữ liệu dự kiến |
|---|---|
| Xác thực riêng tư | Email, trạng thái xác thực, ngày sinh |
| Hồ sơ hiển thị | Tên hiển thị và ảnh chính khi kích hoạt; tuổi cụ thể chỉ khi có dữ liệu đáng tin cậy và quyền hiển thị |
| Tự chọn | Bio, ngành, khoa, khóa, giới tính, tính cách, MBTI, cơ sở |
| Sở thích | Âm nhạc, phim, thể thao, công nghệ, học tập, du lịch |
| Tiêu chí riêng tư | Khoảng tuổi phù hợp, mục tiêu kết nối, ưu tiên cơ sở |

Không yêu cầu mật khẩu email trường, MSSV công khai, lịch học, địa chỉ nhà hoặc tọa độ GPS của sinh viên. Thu thập tối thiểu và cho phép ẩn các trường tùy chọn.

---

## 🏫 UTH Campus World

### Concept

Mỗi cơ sở UTH được thiết kế thành một mô hình kiến trúc minh họa độc lập, có đặc điểm nhận diện dựa trên hình ảnh thật. Các mô hình cùng sử dụng một Art Direction thống nhất, với góc camera thích ứng theo bằng chứng kiến trúc từng cơ sở.

Phong cách đã xác nhận: **Adaptive Cozy Isometric Anime World (2.5D)** — 17/17 quyết định Art Direction; Bible v1.0 được phê duyệt có điều kiện, chưa khóa Design System.

| Cơ sở trong phạm vi nghiên cứu | Địa chỉ tham khảo |
|---|---|
| Võ Oanh | 02 Võ Oanh |
| An Khánh | 10 đường số 12, An Khánh |
| Tô Ký | 70 Tô Ký |
| Đào Trí | 33 Đào Trí |
| Vũng Tàu | 17 đường 3 tháng 2 |
| Đồng Nai (cơ sở thực hành) | Bình An, Đồng Nai |

Sáu địa điểm đã có Reference Board theo báo cáo nghiên cứu ngày 29/12/2026. Danh tính tổ chức Đồng Nai, địa chỉ 17/17A Vũng Tàu và một số hiện trạng kiến trúc còn chưa xác minh đầy đủ. Phạm vi thiết kế là Illustrated Campus Diorama, không phải Digital Twin.

### Architectural research — V1.0 RC

| Chỉ số | Kết quả báo cáo |
|---|---:|
| Reference Boards | 6/6 |
| Campus POI | 6 |
| Hồ sơ ảnh tham chiếu (gồm cả ảnh loại trừ) | 25 |
| Mẫu màu tái lập | 72/72 |
| Tệp trong bộ nghiên cứu nội bộ | 93 |
| Asset sản xuất chính thức | 0 |
| Ảnh xác nhận quyền phát hành | 0 |

Automated validation được báo cáo PASS; Dashboard Visual QA còn tồn đọng. Dataset nội bộ chưa được phê duyệt công bố. Chi tiết: [Campus Dataset V1.0 RC](docs/research/CAMPUS_DATASET_V1_RC.md). Phase 02 Art Direction của Campus World đã hoàn thành có điều kiện. Concept Gate 01 đang chờ duyệt; chưa có concept hoặc asset sản xuất.

### Art Direction — Phase 02

| Hạng mục | Trạng thái |
|---|---|
| 17 quyết định AD-01–AD-17 | CONFIRMED — 100% |
| Final Art Direction Review | APPROVED |
| Art Direction Bible v1.0 | CONDITIONALLY APPROVED |
| Campus World Phase 02 | COMPLETED — CONDITIONAL APPROVAL |
| Concept Gate 01 / VO-A-C01 | ON HOLD — quyền sử dụng nguồn chưa xác nhận |
| Design System / renderer | Chưa khóa |
| Concept / asset production | NOT APPROVED |

**Định hướng:** sáu diorama nền mềm độc lập, hội họa anime trưởng thành, ánh sáng điện ảnh, thời tiết nghệ thuật và chất lượng thích ứng mobile. Golden Hour + Partly Cloudy là hình ảnh thương hiệu; Night + Light Rain là trải nghiệm lãng mạn tham chiếu. Campus List, Reduced Motion và Static là yêu cầu thiết kế.

**Checkpoint kiến trúc:** VO-A-C01 — Tòa A Võ Oanh vẫn tạm giữ. R&D công trình hư cấu đã kết thúc tại ARS V0.2 và CAMPUS-WEB-TEST-01; Blender/EEVEE và cảnh 2.5D dựng sẵn là hướng kỹ thuật ưu tiên có điều kiện, chưa nghiệm thu sản xuất. MVP có thể hoạt động với Campus List ngay cả khi asset chưa được phát hành. Bible và hồ sơ chuyển phiên giữ nội bộ. Xem [Phase 02 Art Direction](docs/design/ART_DIRECTION_PHASE_02.md).

### Interactive experience

```mermaid
flowchart LR
    A["Campus World"] --> B["Chọn cơ sở minh họa"]
    B --> C["Highlight và Camera Zoom"]
    C --> D["Campus Information Card"]
    D --> E["Explore Campus"]
    E --> G["Kiểm tra điều kiện, quyền hiển thị và block"]
    G --> F["Hồ sơ đủ điều kiện và tự nguyện hiển thị"]
```

| Thành phần | Thiết kế dự kiến |
|---|---|
| Architecture | Công trình nhận diện có căn cứ; không bắt buộc cổng hoặc mặt khuất |
| Environment | Cây xanh, đường đi, cảnh quan phù hợp |
| Ambient animation | Mây trôi, lá bay, cây đung đưa; chuyển động có khoảng nghỉ |
| Interaction | Pan, zoom, hover, select, camera transition |
| Optional expansion | Theme Pack Valentine, Tết, Giáng sinh; thời tiết thực và PWA sau MVP |
| Day/Night & Weather | Sáu trạng thái thời gian, bốn thời tiết nghệ thuật trong phạm vi MVP mục tiêu |
| Real Map | Nghiên cứu riêng ngoài MVP |

Các nhân vật chuyển động chỉ để trang trí; không biểu diễn sinh viên thật. Nếu bố cục không đúng tỷ lệ địa lý, phải ghi rõ là bản đồ minh họa. Không hiển thị người đang có mặt tại cơ sở, khoảng cách giữa các cá nhân hoặc vị trí trực tiếp.

### Asset production workflow

Research → Architectural Reference Boards → Art Direction → Design System → Campus Assets → Animation → Interactive Prototype → Optimization.

Ưu tiên PNG/WebP trong suốt, SVG khi có vector thật và layer animation độc lập. Chỉ tạo asset chính thức sau khi xác minh tham chiếu, quyền sử dụng và duyệt phong cách.

**Chưa có asset kiến trúc chính thức.** Ảnh nghiên cứu được giữ nội bộ; không đưa ảnh chưa rõ quyền sử dụng lên repository. Xem [Campus Dataset V1.0 RC](docs/research/CAMPUS_DATASET_V1_RC.md) và [Campus World Research Prompt](docs/design/CAMPUS_WORLD_RESEARCH_PROMPT.md).

---

## 🧠 Recommendation System

### Mục tiêu

Gợi ý những hồ sơ đủ điều kiện có sở thích và tiêu chí kết nối phù hợp với nhau. Phiên bản đầu sử dụng thuật toán nhẹ, giải thích được và không đòi hỏi dataset sinh viên có sẵn.

```mermaid
flowchart TD
    A["User-generated Profiles"] --> B["Eligibility Filtering"]
    B --> C["Preprocessing & Feature Encoding"]
    C --> D["Content-based Similarity"]
    D --> E["Weighted Scoring & Ranking"]
    E --> F["Top-K Recommendations"]
    F --> G["Like / Pass / Match Feedback"]
    G -.-> H["Evaluation & Weight Tuning"]
    H -.-> E
```

Bộ lọc kiểm tra độ tuổi, tư cách sinh viên, xác thực, khả năng hiển thị, block, trạng thái hạn chế và tiêu chí hai chiều trước khi tính điểm. Chỉ sử dụng đặc trưng được cấp quyền, đa dạng hóa và kiểm tra lại quyền trước khi trả kết quả. MVP ưu tiên rule-based + content-based; không chấm ngoại hình, không hiển thị phần trăm tương thích và không dùng nội dung Chat hay lịch sử kiểm duyệt để tính điểm.

### Công thức thử nghiệm

$$
S = 0.30I + 0.20P + 0.20G + 0.10L + 0.10A + 0.10C
$$

| Ký hiệu | Đặc trưng | Trọng số thử nghiệm |
|---|---|---:|
| I | Sở thích | 30% |
| P | Tính cách tự mô tả | 20% |
| G | Mục tiêu kết nối | 20% |
| L | Phong cách sống | 10% |
| A | Hoạt động yêu thích | 10% |
| C | Ưu tiên cơ sở học tập | 10% |

Trọng số chưa được kiểm chứng. Chuẩn hóa lại khi thiếu dữ liệu hoặc không ưu tiên cơ sở, tránh tính trùng đặc trưng. Điểm số không đại diện cho xác suất yêu nhau thành công.

| Giai đoạn | Phương pháp |
|---|---|
| Baseline | Rule-based filtering |
| MVP | Weighted scoring, content-based filtering, cosine similarity |
| Growth | Collaborative filtering khi đủ phản hồi phù hợp |
| Advanced | Hybrid recommendation, embeddings tùy nhu cầu và sự đồng ý |

### Dataset & evaluation

- Development: hồ sơ giả lập và test cases, không dùng dữ liệu sinh viên thật.
- Alpha/Beta: hồ sơ tự nguyện cung cấp và tương tác được phép sử dụng.
- Evaluation: coverage, diversity, latency, mutual match rate; Precision@K, Recall@K, NDCG@K khi có nhãn phản hồi phù hợp.
- Không mặc định sử dụng tin nhắn riêng tư để huấn luyện AI hoặc suy đoán đặc điểm cá nhân nhạy cảm.

---

## 🛠️ Technology stack

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

| Layer | Công nghệ đề xuất |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS, shadcn/ui |
| Motion & Campus rendering | HTML/CSS + WebP, SVG, Canvas 2D, PixiJS (ứng viên benchmark); GSAP / Motion (nghiên cứu animation) |
| Backend | Python, FastAPI modular monolith |
| Database & Auth | PostgreSQL, Supabase Auth, RLS |
| Messaging & Storage | Supabase Realtime, private Storage |
| Data Science | NumPy, Pandas, scikit-learn |
| Testing | Pytest, Playwright |
| Infrastructure | Docker, GitHub Actions |
| Hosting | Vercel, Google Cloud Run (đề xuất) |
| Observability | Sentry với lọc dữ liệu cá nhân |
| Mobile (sau MVP) | React Native, Expo |

Stack chưa chốt. Ưu tiên giảm độ phức tạp, chi phí và tải trên điện thoại; chưa cần microservices hoặc 3D engine.

## 🏗️ System architecture

```mermaid
flowchart TD
    U["Web / Mobile Browser"] --> FE["Next.js Frontend"]
    FE --> AUTH["Supabase Auth"]
    FE --> API["FastAPI REST API"]
    FE --> RT["Supabase Realtime"]
    API --> ML["Recommendation Module"]
    API --> DB[("PostgreSQL + RLS")]
    ML --> DB
    RT --> DB
    API --> ST["Private Object Storage"]
    AUTH --> EM["OTP Email Provider"]
    ADM["Restricted Admin Dashboard"] --> API
```

Sơ đồ logic đề xuất, không phải hệ thống đã triển khai. API và RLS kiểm tra quyền truy cập; không đưa khóa quản trị vào client.

### Database overview

| Domain | Bảng dự kiến |
|---|---|
| Identity | profiles, email/age eligibility metadata, privacy_consents |
| Profile | photos, interests, user_interests, preferences |
| Campus | campuses, user_campuses |
| Matching | likes, passes, matches |
| Chat | conversations, conversation_members, messages |
| Safety | blocks, reports, moderation_actions, audit_logs |
| System | notifications, recommendations (nếu cần) |

Quan hệ campus nhiều-nhiều hỗ trợ sinh viên học ở nhiều cơ sở. Match duy nhất cho mỗi cặp người dùng; chat yêu cầu match còn hiệu lực và không có block.

---

## 🔐 Privacy & safety

> [!WARNING]
> Không triển khai công khai khi chưa kiểm tra khả năng xác thực email, phương án bảo đảm độ tuổi, quy định dữ liệu cá nhân, quyền sử dụng thương hiệu và năng lực kiểm duyệt.

- Xác thực OTP có thời hạn và giới hạn yêu cầu; kiểm tra domain phía server.
- HTTPS, quản lý phiên, kiểm soát quyền API và RLS.
- Ảnh lưu ở private bucket; URL giới hạn thời gian, loại bỏ EXIF.
- Không công khai email, ngày sinh đầy đủ, MSSV hay GPS.
- Chỉ mở chat sau mutual match và kiểm tra quyền liên tục; thu hồi quyền khi unmatch/block hoặc đình chỉ toàn bộ. Không tự khôi phục Match/Chat sau đình chỉ.
- Cho phép báo cáo, chặn, ẩn hồ sơ, khiếu nại, xuất và yêu cầu xóa dữ liệu. Thông báo Private mặc định.
- Admin có MFA, quyền tối thiểu và audit logs; không tự do đọc tin nhắn.
- Không tiết lộ cơ sở đã ẩn thông qua bộ lọc, AI hoặc thống kê. Khi ẩn Campus, thu hồi quyền Campus Discovery và sử dụng Campus cho AI trong MVP.
- Không commit secrets, hồ sơ thật, ảnh cá nhân hoặc tin nhắn vào GitHub.

Sinh viên có thể nhập học khi 17 tuổi. MVP dating dành cho người từ 18 tuổi; nếu mở rộng chế độ kết bạn/học tập cho người chưa thành niên, cần tách nhóm tuổi và đánh giá an toàn riêng trước khi triển khai.

---

## 🛡️ Nội quy cộng đồng & kiểm duyệt

DatingUTH hướng đến kết nối chân thành, văn minh và an toàn. Định hướng nội quy cấm tìm FWB/ONS, gạ gẫm tình dục, yêu cầu hoặc gửi ảnh nhạy cảm, quấy rối, xúc phạm, đe dọa, cưỡng ép, giả mạo, lừa đảo và xâm phạm quyền riêng tư. Tán tỉnh lịch sự, từ chối và trao đổi ranh giới cá nhân không mặc định là vi phạm.

Khung xử lý ứng viên gồm cảnh cáo, hạn chế 6 giờ, đình chỉ 24 giờ/3 ngày/7 ngày/30 ngày và cấm vĩnh viễn. Có biện pháp đình chỉ bảo vệ có thời hạn xem xét, không phải kết luận vi phạm. Mức phạt cụ thể chưa khóa; cần xét bằng chứng, ngữ cảnh, mức độ gây hại và tái phạm hợp lệ. Người dùng được khiếu nại.

AI hỗ trợ phân loại hồ sơ, ảnh và bằng chứng báo cáo; không tự xử phạt chỉ dựa vào từ khóa hoặc dự đoán, không mặc định quét toàn bộ hội thoại riêng tư. Moderator chỉ truy cập chứng cứ cần thiết theo vụ việc. Ba tài liệu nội quy, kiểm duyệt và ma trận xử phạt vẫn ở Draft v0.1, chờ vòng phê duyệt riêng; bản chi tiết giữ cục bộ.

## ♿ Accessibility — đang xét duyệt

PD-15 đề xuất Vietnamese-first Adaptive Accessibility, mục tiêu WCAG 2.2 AA, hỗ trợ chữ lớn, keyboard, screen reader, OTP dễ tiếp cận, Campus List và Reduced Motion. Báo cáo thiết kế đã đo 66 cặp màu ứng viên; cần điều chỉnh vai trò màu chữ, viền chức năng và focus ring. Chưa kiểm thử 11 viewport trên ứng dụng thực tế, chưa tuyên bố đạt WCAG. PD-15 và PD-16 chưa phê duyệt.

---

## 📅 Roadmap

| Phase | Tuần dự kiến | Deliverables | Trạng thái |
|---|---|---|---|
| 01 · Research | 1 | Khảo sát nhu cầu, DatingVNU, ảnh cơ sở, OTP feasibility | Tiếp theo |
| 02 · Planning | 2 | PRD, user stories, age/privacy policy | Bản nháp |
| 03 · Branding & UI/UX | 3 | Art Direction, Design System, prototype | Campus World Art Direction hoàn thành có điều kiện; R&D kỹ thuật hoàn thành; Product Design 14/16 (87,5%) |
| 04 · System Design | 4 | ERD, API, security architecture | Chưa bắt đầu |
| 05 · Core Development | 5–7 | Auth, profile, discovery, match, chat | Chưa bắt đầu |
| 06 · AI & Campus | 8–9 | Recommendation baseline, Campus World integration | Chưa bắt đầu |
| 07 · Security & Testing | 10–11 | Moderation, kiểm thử và closed alpha | Chưa bắt đầu |
| 08 · Release | 12+ | Closed beta, release candidate khi đủ điều kiện | Chưa bắt đầu |

12 tuần chỉ là ước tính lập kế hoạch; bảo mật phải được thiết kế xuyên suốt, không đợi đến cuối dự án.

### Progress checklist

- [x] Khởi tạo repository
- [x] Concept và yêu cầu nguồn dữ liệu
- [x] Master Plan V1.2
- [x] Campus World research brief
- [x] Tổng hợp nghiên cứu kiến trúc sáu cơ sở (RC; có giới hạn theo báo cáo)
- [ ] Rà soát quyền sử dụng ảnh và hoàn thành Dashboard Visual QA
- [ ] Khảo sát nhu cầu và kiểm tra OTP
- [x] Xác nhận định hướng MVP hẹn hò 18+
- [ ] Xác nhận cơ chế xác minh tuổi, tư cách sinh viên và chính sách quyền riêng tư
- [x] Xác nhận 17 quyết định Campus World Art Direction
- [x] Tổng duyệt và phê duyệt có điều kiện Art Direction Bible v1.0
- [x] Chuẩn bị Handoff và Concept Gate 01 (nội bộ)
- [ ] Duyệt quyền nguồn và phạm vi thử nghiệm VO-A-C01
- [x] Kết thúc thử nghiệm công trình hư cấu và CAMPUS-WEB-TEST-01
- [x] Duyệt Product Design Group 01 đến Group 04 (PD-01–PD-14)
- [x] Ghi nhận yêu cầu nội quy và kiểm duyệt cộng đồng; dự thảo v0.1
- [ ] Duyệt PD-15 — Accessibility và PD-16 — Motion Design
- [ ] Final Product Design Review và duyệt Community Guidelines & Moderation Policy
- [ ] Hoàn thiện và khóa Design System
- [ ] Hoàn thiện asset minh họa
- [ ] Chốt stack, ERD và API
- [ ] Phát triển source code và AI baseline
- [ ] Kiểm thử an toàn, alpha và beta
- [ ] Đánh giá điều kiện public launch

---

## 📂 Repository structure

**Hiện tại:**

```text
DatingUTH/
├── README.md
└── docs/
    ├── planning/
    │   └── MASTER_PLAN.md
    ├── design/
    │   ├── CAMPUS_WORLD_RESEARCH_PROMPT.md
    │   ├── ART_DIRECTION_PHASE_02.md
    │   └── PRODUCT_DESIGN_PROGRESS.md
    └── research/
        └── CAMPUS_DATASET_V1_RC.md
```

**Dự kiến khi triển khai:**

```text
DatingUTH/
├── frontend/          # Web app and UI
├── backend/           # API, matching and moderation
├── ai-engine/         # Research, evaluation, synthetic datasets
├── database/          # Migrations and access policies
├── infrastructure/    # Docker and deployment
├── docs/              # Planning, architecture, design and security
└── .github/workflows/ # CI/CD
```

Các thư mục source code ở sơ đồ thứ hai chưa được tạo.

## 🚀 Getting started

Hiện repository chỉ chứa tài liệu. Để đọc và nghiên cứu:

```bash
git clone https://github.com/HoangThongTom/DatingUTH.git
cd DatingUTH
```

Mở thư mục bằng IDE và đọc các tài liệu bên dưới. Chưa có package manifest, môi trường backend hoặc lệnh chạy ứng dụng. Hướng dẫn cài đặt sẽ bổ sung khi source code tồn tại.

## 📚 Tài liệu

| Document | Description |
|---|---|
| [Project Master Plan V1.2](docs/planning/MASTER_PLAN.md) | Tổng quan sản phẩm, yêu cầu, AI, kiến trúc, bảo mật và roadmap |
| [Campus World Research Prompt](docs/design/CAMPUS_WORLD_RESEARCH_PROMPT.md) | Quy trình nghiên cứu kiến trúc, art direction, asset và animation |
| [Campus Dataset V1.0 RC](docs/research/CAMPUS_DATASET_V1_RC.md) | Tổng kết nghiên cứu sáu cơ sở, QA báo cáo, giới hạn thiết kế và quyền sử dụng |
| [Phase 02 Art Direction](docs/design/ART_DIRECTION_PHASE_02.md) | 17 quyết định, phạm vi MVP, trạng thái Bible và Concept Gate 01 |
| [Product Design Progress](docs/design/PRODUCT_DESIGN_PROGRESS.md) | Tổng kết R&D, checkpoint 14/16, quyền riêng tư, Matching, Chat, kiểm duyệt và Accessibility đang xét duyệt |

## 🤝 Contributions

Đề xuất tính năng, nguồn ảnh kiến trúc có quyền sử dụng và góp ý kỹ thuật có thể gửi qua GitHub Issues nếu được bật. Không gửi dữ liệu cá nhân, ảnh hồ sơ, tin nhắn hoặc thông tin đăng nhập. Thay đổi phạm vi sản phẩm, art direction hay kiến trúc cần được thống nhất trước khi triển khai.

## 👨‍💻 Author

**HoangThongTom** — [GitHub Profile](https://github.com/HoangThongTom)

Personal project · Data Science & Artificial Intelligence

## 📄 License & disclaimer

Chưa chọn giấy phép phần mềm. Repository công khai không đồng nghĩa với việc cấp quyền sử dụng lại nội dung. Hình ảnh, tên và nhận diện UTH thuộc các chủ thể có quyền tương ứng; cần xác minh quyền sử dụng trước khi công bố asset hoặc sản phẩm. Không có tuyên bố hợp tác hay tài trợ chính thức từ UTH.

---

<div align="center">

**DatingUTH — Your campus. Your connection. ♡**

*Built around meaningful connections, thoughtful design and responsible technology.*

</div>
