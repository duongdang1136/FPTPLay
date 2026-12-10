# iPhone Navigation — Template handoff

- **Dự án / Nền tảng:** FPT Play / Ứng dụng iPhone
- **Mục tiêu / Phạm vi:** Chuẩn hóa điều hướng cấp ứng dụng, stack theo khu vực, playback presentation, external routing và phục hồi trạng thái
- **Phiên bản / Ngày cập nhật / Người phụ trách:** v0.1 Draft / 10-12-2026 / Dylan (AI)
- **Trạng thái handoff:** **Bị chặn** — còn 5 quyết định P0 của Product tại Mục 5

> Khung dùng để soạn tài liệu handoff cho Dev và Stakeholder. Nhân bản dòng bảng hoặc khối nội dung khi cần; mục không áp dụng ghi N/A.

**Quy ước sử dụng**

- Mục 1 là nội dung cố định; người dùng tự điền link. Skill phải giữ nguyên toàn bộ mục này, bao gồm các link đã điền.
- Skill chỉ tạo/cập nhật nội dung trong phạm vi được giao ở mục 2–5. Mỗi mục có thể gắn nhiều skill; tên skill đã được chốt bên dưới, link sẽ bổ sung khi xây dựng skill.
- Flow / Structure / Behavior / State / Interaction rules là khung kiểm tra nội dung. Chỉ mô tả các ý áp dụng; ý không áp dụng có thể bỏ hoặc ghi N/A.
- Trạng thái chung mô tả một lần ở mục 4. Mục 5 dẫn chiếu tình huống tương ứng và chỉ bổ sung ngoại lệ của thành phần.
- Thông tin chưa chốt ghi **Cần xác nhận: [Nội dung]** ngay trong Mô tả hoặc ghi chú của mục liên quan; không tự suy diễn thành yêu cầu đã thống nhất.

**Skills áp dụng toàn tài liệu**

| Skill | Vai trò | Link |
| --- | --- | --- |
| `ba-source-analysis` | Đọc nguồn, xác định phạm vi, phần kế thừa và thông tin cần xác nhận. | |
| `ba-spec-review` | Rà soát thiếu sót, mâu thuẫn, trùng lặp và tính nhất quán giữa các mục. | |
| `ba-template-assembly` | Đưa nội dung vào đúng bố cục template, bảo toàn mục 1 và chỉ cập nhật phần được giao. | |

> Các tên skill là danh mục đã thống nhất để xây dựng; chưa phải skill đã triển khai.

## 1. Disclaimer & Tài liệu tham chiếu

<!-- Nội dung cố định: giữ nguyên khi tái sử dụng hoặc chạy skill. Người dùng tự điền các link bên dưới. -->

Để đảm bảo tính đồng nhất và tránh trùng lặp, tài liệu này kế thừa các mô tả tính năng từ các nguồn liên quan sau:

- **Thiết kế:**
- **Jira task:**
- **Tài liệu liên quan:**
- **Data Licensing:**

**Lưu ý:** Hình ảnh minh họa trong tài liệu này tập trung thể hiện luồng nghiệp vụ (user flow) và tương tác (interaction). Để cập nhật giao diện (UI) mới nhất, vui lòng tham khảo trực tiếp tại link thiết kế. Quyền sử dụng dữ liệu và nội dung được tham chiếu tại Data Licensing.

## 2. Model overview

**Skills:** `ba-model-overview` — Link: [Bổ sung sau]

```mermaid
flowchart TD
    U["Người dùng iPhone"] -->|"Chọn khu vực / nội dung / Back"| PN["Primary Navigation"]
    PN -->|"Mỗi khu vực giữ stack riêng"| NS["Navigation Stack"]
    NS -->|"Mở Detail / màn con"| D["Destination / Content Detail"]
    D -->|"Mở playback"| PP["Playback Presentation"]
    PP --> FP["Full Player"]
    PP --> MV["Mini View"]
    PP --> PIP["Picture in Picture"]

    ER["Universal Link / Push / Live Activity / CTA"] --> R["Shared Router"]
    R --> V["Parse & Validate"]
    V --> G["Login / Entitlement / Availability Gate"]
    G -->|"Đủ điều kiện"| C["Dựng navigation context"]
    C --> D
    G -->|"Không hợp lệ / hủy / lỗi"| FB["Fallback hợp lệ"]

    LC["Lifecycle / Restoration"] --> PN
    LC --> NS
    LC --> PP
    LC --> R
```

- **Vai trò các thành phần:**
  - **Primary Navigation:** chuyển giữa các khu vực cấp cao; mỗi khu vực sở hữu navigation stack và state riêng.
  - **Navigation Stack:** quản lý hành trình `Root/Landing → Collection/List → Content Detail → Child Detail` trong một khu vực.
  - **Playback Presentation:** quản lý Player inline, Full Player, Mini View và PiP; playback state tách khỏi nhưng liên kết với navigation context.
  - **Shared Router:** tiếp nhận internal/external route, validate, kiểm tra điều kiện, dựng context, deduplicate và mở destination/fallback.
  - **Lifecycle / Restoration:** phục hồi phần state còn hợp lệ khi foreground hoặc process được khởi tạo lại.
- **Luồng chính:** Người dùng vào từ primary navigation hoặc external entry → hệ thống xác định destination → kiểm tra login/quyền/availability → dựng stack/context hợp lệ → mở destination hoặc playback surface → Back/dismiss trả về context gần nhất còn hợp lệ.
- **Ranh giới sở hữu đề xuất:** khu vực cấp cao sở hữu stack; Player sở hữu playback state; Router sở hữu external entry; từng feature sở hữu eligibility/business rule.
- **Cần xác nhận:** mô hình trên là baseline đề xuất từ research, chưa phải yêu cầu đã được Product phê duyệt toàn bộ.

## 3. Layout Overview

**Skills:** `ba-layout-overview` — Link: [Bổ sung sau]

| Screen | Section | Feature / Thành phần | Vị trí / Thứ tự | Mô tả tổng quan |
| --- | --- | --- | --- | --- |
| App Shell | Primary Navigation | Top-level area selector | Cấp ứng dụng | Chuyển khu vực cấp cao và khôi phục stack gần nhất còn hợp lệ. **Cần xác nhận:** danh sách, thứ tự khu vực và hành vi reselection. |
| Area Root / Child Screen | Navigation Stack | Root, List, Detail, Child Detail | Trong từng khu vực | Push/pop theo context; Back về ancestor gần nhất còn hợp lệ, không mặc định về Home. |
| Modal / Sheet | Temporary Task | Modal, sheet, confirmation | Trên context hiện tại | Dành cho tác vụ ngắn; dismiss trả về context nền; tránh chồng nhiều modal. |
| Content Detail | Playback Entry | Inline Player / CTA mở Player | Trong Detail | Mở Full Player và giữ content/playback context theo feature contract. |
| Full Player | Playback Surface | Full-screen playback | Presentation trên content context | Giữ content ID, item/kênh, progress, play/pause, subtitle/audio và entitlement state. **Cần xác nhận:** ownership và context khi vào từ external route. |
| App Shell | Mini View | App-level playback accessory | Overlay/accessory cấp ứng dụng | Playback tiếp tục khi rời Player/Detail nếu policy cho phép; không phải route trong stack. **Cần xác nhận:** tap mở Full Player hay Detail. |
| System Surface | Picture in Picture | PiP playback | Ngoài app / system-managed | Quay lại app phải khôi phục đúng content context và không tạo playback session thứ hai. |
| Router | External Entry | Universal Link, Push, Live Activity, internal CTA | Trước destination | Dùng chung pipeline parse, validate, gate, context construction, fallback và tracking. |
| Gate Flow | Login / Entitlement | Authentication and access gate | Xen giữa router và destination | Thành công resume pending route đúng một lần; hủy/thất bại giữ context/fallback hợp lệ. |
| App Lifecycle | Restoration | Foreground / cold start / process restoration | Cấp ứng dụng | Phục hồi state còn hiệu lực; external route mới khi cold start ưu tiên hơn stack cũ. |

## 4. Layout Overview — Các trạng thái chung

**Skills:** `ba-common-states` — Link: [Bổ sung sau]; `ba-user-flow` — Link: [Bổ sung sau]

| Tình huống | Link tham chiếu | Mô tả |
| --- | --- | --- |
| Mất mạng | Research §9, §12.4 | **Flow:** Route/navigation cần dữ liệu nhưng không có mạng → giữ context hiện tại → cho phép thử lại khi phù hợp.<br>**Structure:** Hiển thị trạng thái lỗi tại destination/context hợp lệ; không để loading vô hạn.<br>**Behavior:** Không tự pop về Home, không tự đóng Detail hoặc dừng playback nếu playback hiện tại vẫn hoạt động.<br>**State:** Route có thể ở trạng thái rejected/fallback; dữ liệu màn hình giữ bản còn hợp lệ nếu có.<br>**Interaction rules:** Retry không được push duplicate destination hoặc tạo playback session mới. **Cần xác nhận:** copy và fallback cụ thể theo destination. |
| Loading / Resolving | Research §6.3, §9 | **Flow:** Parse route → resolve content → kiểm tra capability/login/entitlement/availability → dựng context.<br>**Structure:** Loading thuộc destination hoặc gate đang xử lý; không hiển thị màn rỗng.<br>**Behavior:** Chỉ hoàn tất navigation sau khi có kết quả cuối; telemetry không được chặn điều hướng.<br>**State:** Một route đang resolving phải có định danh để deduplicate.<br>**Interaction rules:** Chặn submit lặp gây push/phát trùng; cho phép hủy khi flow sở hữu quy định. **Cần xác nhận:** timeout và UI loading. |
| Lỗi route / API | Research §9 | **Flow:** Parse/resolve/API thất bại → phân loại lỗi → mở fallback hợp lệ hoặc giữ context hiện tại.<br>**Structure:** Thông báo phù hợp trong context còn hợp lệ.<br>**Behavior:** Invalid route không crash; API lỗi không tự pop; fallback phải deterministic.<br>**State:** Ghi nhận `rejected` hoặc `fallback`, không ghi `completed` cho destination gốc.<br>**Interaction rules:** Retry/dismiss không tạo màn hoặc analytics completion trùng. **Cần xác nhận:** route taxonomy, error copy và fallback matrix. |
| Yêu cầu đăng nhập | Research §6.3 | **Flow:** Route yêu cầu login + user là Guest → mở Login → thành công resume route đúng một lần; hủy về context trước/fallback.<br>**Structure:** Login là gate, không thay thế destination trong route contract.<br>**Behavior:** Không lặp Login sau cancel; không làm mất pending route hợp lệ.<br>**State:** Pending route chỉ chứa dữ liệu cần thiết, không chứa token/PII nhạy cảm.<br>**Interaction rules:** Resume phải revalidate eligibility trước khi mở destination. **Cần xác nhận:** TTL, persistence và điều kiện discard pending route. |
| Không đủ entitlement / availability | Research §6.3, §9 | **Flow:** User đã đăng nhập nhưng không đủ quyền/region/availability → mở flow do feature sở hữu → thành công resume; thất bại/hủy giữ fallback hợp lệ.<br>**Structure:** Entitlement flow tách khỏi Router; feature owner quyết định business rule.<br>**Behavior:** Không bypass quyền bằng external route; không tạo playback trước khi gate thành công.<br>**State:** Pending route được revalidate sau khi entitlement thay đổi.<br>**Interaction rules:** Chỉ resume một lần; không loop giữa gate và destination. **Cần xác nhận:** fallback theo từng content type. |
| Phiên hết hạn | Research §12.2 | **Flow:** Session hết hạn giữa route/navigation → chuyển sang Login theo auth policy → thành công revalidate và resume nếu pending route còn hiệu lực.<br>**Structure:** Giữ context nền an toàn trong khi Login hiển thị.<br>**Behavior:** Không lộ destination protected trước khi kiểm tra lại quyền.<br>**State:** Auth state bị invalid; navigation/playback state chỉ giữ phần không nhạy cảm và còn hợp lệ.<br>**Interaction rules:** Cancel không loop; route hết TTL phải discard. **Cần xác nhận:** auth policy và pending-route TTL. |
| Content không tồn tại / hết hạn | Research §6.3, §9 | **Flow:** Resolve không tìm thấy hoặc content hết hiệu lực → thông báo → mở ancestor/fallback hợp lệ.<br>**Structure:** Không giữ màn Detail rỗng hoặc Player không có content.<br>**Behavior:** Nếu xảy ra khi Back, chọn ancestor gần nhất còn hợp lệ.<br>**State:** Destination gốc là invalid/expired.<br>**Interaction rules:** Không retry vô hạn; fallback theo route taxonomy. **Cần xác nhận:** fallback cho VOD, Live Channel, Event, Sport Match, Playlist. |
| App version / capability không hỗ trợ | Research §6.3 | **Flow:** Router kiểm tra capability → mở fallback hoặc yêu cầu cập nhật theo release policy.<br>**Structure:** Thông báo/fallback không phá context hiện tại.<br>**Behavior:** Không cố mở destination không hỗ trợ.<br>**State:** Route rejected/unsupported.<br>**Interaction rules:** Không gửi dữ liệu nhạy cảm qua URL hoặc log. **Cần xác nhận:** minimum iOS, device matrix và update policy. |
| Trùng route / destination | Research §4.2, §6.3 | **Flow:** Nhận destination trùng màn/content hiện tại → foreground/update màn hiện tại thay vì push bản sao.<br>**Structure:** Giữ một destination và một playback session.<br>**Behavior:** Deduplicate các link/push nhận gần nhau.<br>**State:** Route duplicate không tạo navigation completion mới.<br>**Interaction rules:** **Cần xác nhận:** deduplication key và time window. |
| Background / Foreground / Process restoration | Research §8 | **Flow:** Foreground khi process còn sống → giữ context và refresh theo TTL; process bị iOS terminate → phục hồi route/context an toàn; cold start bằng external route → ưu tiên route mới.<br>**Structure:** Khôi phục primary, screen, playback và pending-route state độc lập theo policy.<br>**Behavior:** Không mặc định auto-resume playback sau force quit; không phục hồi state đã hết hạn.<br>**State:** Chỉ lưu state tối thiểu, hợp lệ và không nhạy cảm.<br>**Interaction rules:** Không tạo Player/audio session thứ hai. **Cần xác nhận:** restoration depth và auto-resume policy. |

## 5. Chi tiết từng section

**Skills:** `ba-component-spec` — Link: [Bổ sung sau]; `ba-user-flow` — Link: [Bổ sung sau]

### App Shell / Primary Navigation

Quản lý chuyển đổi giữa các khu vực cấp cao và state riêng của từng khu vực.

| Screen | Section | Feature / Thành phần | Mô tả chi tiết |
| --- | --- | --- | --- |
| App Shell | Primary Navigation | Chuyển khu vực | **Flow:** User chọn khu vực khác → mở khu vực đó tại navigation state gần nhất còn hợp lệ.<br>**Structure:** Mỗi khu vực có stack, selection và recoverable state riêng.<br>**Behavior:** Chuyển khu vực không mặc định reset stack; playback tiếp tục bằng Mini View nếu Player policy cho phép.<br>**State:** Active area + stack/state theo từng area.<br>**Interaction rules:** Entry là destination, không dùng để thực thi action. **Cần xác nhận:** danh sách/thứ tự area. |
| App Shell | Primary Navigation | Chọn lại khu vực active | **Flow:** Chọn lại area khi ở màn con → đề xuất về root area; khi đã ở root → chưa chốt.<br>**Structure:** Không tạo thêm stack entry.<br>**Behavior:** Không tự refresh/scroll-to-top nếu chưa có policy.<br>**State:** Giữ hoặc reset screen state theo quyết định Product.<br>**Interaction rules:** **Cần xác nhận:** Q-001/OQ-01 và OQ-06. |

**Tham chiếu:** Research §4.1; Research Intake BR-001, BR-003, BR-004

**Ngoại lệ so với trạng thái chung:** Không có dữ liệu đã chốt.

**Cần xác nhận:** **P0** — top-level area inventory, thứ tự và toàn bộ reselection behavior.

### Area Screen / Navigation Stack

Quản lý hành trình màn hình trong một khu vực và semantics của Back.

| Screen | Section | Feature / Thành phần | Mô tả chi tiết |
| --- | --- | --- | --- |
| Area Root / List / Detail | Navigation Stack | Push destination | **Flow:** Chọn card/item → push Detail đúng vào stack hiện tại; chọn item liên quan → push Detail mới nếu cần giữ history.<br>**Structure:** `Root/Landing → Collection/List → Content Detail → Child Detail`.<br>**Behavior:** Route trùng destination/content hiện tại không push bản sao.<br>**State:** Giữ selection, scroll và dữ liệu còn hiệu lực của màn trước.<br>**Interaction rules:** Push/replace phải do source context quy định; Router không tự xử lý khác nhau giữa entry point. |
| Area Child Screen | Navigation Stack | Back / edge-back | **Flow:** Back hoặc interactive edge-back → pop đúng một cấp → về context gần nhất còn hợp lệ.<br>**Structure:** Back áp dụng cho màn push; Close/Dismiss áp dụng presentation tạm thời.<br>**Behavior:** Không mặc định về Home; gesture bị hủy giữ nguyên route/state và không tracking completion.<br>**State:** Màn trước phục hồi state còn hợp lệ.<br>**Interaction rules:** Custom gesture không ghi đè system edge; Back từ root không tự thoát app hoặc đổi area. |

**Tham chiếu:** Research §4.2, §7; Mục 4 — Trùng route / Content không tồn tại

**Ngoại lệ so với trạng thái chung:** Nếu ancestor bị xóa/hết quyền, quay về ancestor gần nhất còn hợp lệ và áp dụng fallback đã định nghĩa.

**Cần xác nhận:** deduplication key/window; rule push hoặc replace theo từng source context.

### Presentation / Modal & Sheet

Dùng cho tác vụ ngắn cần giữ context nền.

| Screen | Section | Feature / Thành phần | Mô tả chi tiết |
| --- | --- | --- | --- |
| Current Context | Temporary Presentation | Modal / Sheet | **Flow:** Mở tác vụ ngắn → hoàn tất hoặc dismiss → quay về đúng context nền.<br>**Structure:** Presentation tạm thời, không chứa cây điều hướng dài.<br>**Behavior:** Có dữ liệu chưa lưu → yêu cầu xác nhận trước khi dismiss.<br>**State:** Context nền không bị pop/reset.<br>**Interaction rules:** Không chồng nhiều modal, trừ system alert bắt buộc; journey nhiều cấp phải dùng stack/full-screen flow. |

**Tham chiếu:** Research §4.3, §7

**Ngoại lệ so với trạng thái chung:** System alert có thể hiển thị trên presentation hiện tại khi nền tảng bắt buộc.

**Cần xác nhận:** feature contract cụ thể cho từng modal không thuộc tài liệu này.

### Content Detail & Full Player / Playback Presentation

Liên kết navigation context với playback state mà không gắn chặt vòng đời của hai phần.

| Screen | Section | Feature / Thành phần | Mô tả chi tiết |
| --- | --- | --- | --- |
| Content Detail | Playback Entry | Inline Player → Full Player | **Flow:** User mở Detail → inline Player theo feature rule → chủ động mở Full Player.<br>**Structure:** Detail giữ content context; Full Player là playback surface.<br>**Behavior:** Giữ content/item/kênh, progress, play/pause, subtitle/audio và entitlement state.<br>**State:** Navigation state và playback state tách riêng nhưng liên kết bằng content context.<br>**Interaction rules:** Lỗi Player giữ navigation context; không tự đóng Detail. |
| Full Player | Playback Presentation | Dismiss / Exit playback surface | **Flow:** User thoát Full Player → trở lại Detail/context nguồn; có thể chuyển Mini View theo Player contract.<br>**Structure:** Không tự tạo content journey tách khỏi Detail nguồn.<br>**Behavior:** Không mặc định về Home/root; giữ playback state theo contract.<br>**State:** Content context phải đồng bộ nếu user đổi nội dung trong Player.<br>**Interaction rules:** **Cần xác nhận:** Full Player là presentation trên Detail hay route độc lập. |
| Full Player | External Entry | Dựng context phía dưới | **Flow:** External route yêu cầu mở Player khi chưa có Detail trong stack → Router dựng context hợp lệ hoặc fallback đã chốt → present Player.<br>**Structure:** Context nền phải deterministic.<br>**Behavior:** Back/dismiss về đúng destination được dựng.<br>**State:** Không tạo playback session trùng.<br>**Interaction rules:** **Cần xác nhận:** context theo từng destination/action. |

**Tham chiếu:** Research §5.1; Gesture Video Player spec; Mục 4 — Lỗi route/API, Entitlement

**Ngoại lệ so với trạng thái chung:** Existing Gesture Video Player spec xác nhận baseline `Detail player → Full Player`, `Full Player → Mini View`, `Mini View → current Detail` và giữ playback; external-entry behavior chưa được xác nhận.

**Cần xác nhận:** **P0** — ownership Full Player và context bên dưới khi vào trực tiếp từ external route.

### App Shell / Mini View & Picture in Picture

Duy trì một playback session khi user rời playback surface hoặc ứng dụng.

| Screen | Section | Feature / Thành phần | Mô tả chi tiết |
| --- | --- | --- | --- |
| App Shell | Playback Accessory | Mini View | **Flow:** Rời Full Player/Detail khi được phép tiếp tục playback → chuyển Mini View; đóng Mini View → kết thúc playback theo Player contract.<br>**Structure:** Overlay/accessory cấp ứng dụng, không phải route trong stack; phải chừa safe area cho navigation/CTA.<br>**Behavior:** Chuyển area không làm dừng playback ngầm; đóng Mini View không đổi stack hiện tại.<br>**State:** Một playback session toàn cục.<br>**Interaction rules:** Tap phải mở một destination thống nhất. **Cần xác nhận:** Full Player hay current Detail. |
| System Surface | External Playback | Picture in Picture | **Flow:** Nội dung/device/iOS/entitlement hỗ trợ → vào PiP; quay lại app → phục hồi đúng content context.<br>**Structure:** PiP do system quản lý, liên kết session hiện tại.<br>**Behavior:** Không tạo Player/audio session thứ hai.<br>**State:** Giữ playback identity và context hợp lệ.<br>**Interaction rules:** External route mới vẫn tuân thủ single-session policy. **Cần xác nhận:** replace hay confirmation khi mở content mới. |

**Tham chiếu:** Research §5.2–5.3; Gesture Video Player spec

**Ngoại lệ so với trạng thái chung:** PiP không hỗ trợ → giữ navigation/playback hiện tại, không khởi tạo PiP.

**Cần xác nhận:** **P0** — Mini View tap destination; **P1** — hành vi khi mở content mới lúc Mini View/PiP đang phát.

### Router / Internal & External Entry

Một pipeline chung cho Universal Link, Push, Live Activity và CTA nội bộ.

| Screen | Section | Feature / Thành phần | Mô tả chi tiết |
| --- | --- | --- | --- |
| Router | Route Intake | Parse & Validate | **Flow:** Nhận route → parse → validate → resolve destination/content → kiểm tra capability.<br>**Structure:** Contract tối thiểu đề xuất gồm `destination_type`, `content_id`, `subcontent_id`, `source`, `action`, `campaign/context`, `fallback`.<br>**Behavior:** Route invalid/unsupported đi fallback; không crash.<br>**State:** Chuẩn hóa route trước deduplicate/tracking.<br>**Interaction rules:** Không đưa token, credential hoặc PII vào URL/log. |
| Router | Eligibility | Login / Entitlement / Availability | **Flow:** Kiểm tra login → entitlement/availability/region → thành công dựng context; chưa đủ điều kiện mở gate tương ứng.<br>**Structure:** Router điều phối, feature owner sở hữu business rule.<br>**Behavior:** Gate success resume đúng một lần; cancel/fail giữ context/fallback hợp lệ.<br>**State:** Pending route có TTL và chỉ lưu dữ liệu tối thiểu.<br>**Interaction rules:** **Cần xác nhận:** TTL/resume/discard/persistence policy. |
| Router | Navigation | Context Construction & Open | **Flow:** Dựng area/stack/Detail/Player context → mở destination hoặc fallback → tracking kết quả cuối.<br>**Structure:** Không bắt user đi vòng qua Home.<br>**Behavior:** Cùng route nhận nhiều lần phải deduplicate.<br>**State:** Kết quả `resolved`, `rejected` hoặc `fallback`.<br>**Interaction rules:** **Cần xác nhận:** route taxonomy và fallback matrix cho từng content type/action. |

**Tham chiếu:** Research §6, §9, §11; Live Activity spec; Mục 4 — toàn bộ route/gate states

**Ngoại lệ so với trạng thái chung:** Spotlight, Siri, widget và shortcut chưa thuộc release scope cho tới khi Product xác nhận.

**Cần xác nhận:** **P0** — taxonomy/fallback cho `VOD`, `Live Channel`, `Event`, `Sport Match`, `Playlist`; pending-route TTL và resume policy.

### App Lifecycle / State Preservation & Restoration

Phục hồi navigation/playback an toàn mà không khôi phục state hết hạn hoặc nhạy cảm.

| Screen | Section | Feature / Thành phần | Mô tả chi tiết |
| --- | --- | --- | --- |
| App Lifecycle | Foreground | Process còn sống | **Flow:** Background → foreground → giữ navigation/playback context → refresh dữ liệu theo TTL/policy.<br>**Structure:** Primary, screen, playback và pending-route state tách riêng.<br>**Behavior:** Không reset stack nếu context còn hợp lệ.<br>**State:** Dữ liệu hết hạn refresh tại chỗ.<br>**Interaction rules:** Không tạo navigation/playback completion trùng. |
| App Lifecycle | Cold Start / Restoration | Process bị terminate | **Flow:** Khôi phục route cấp cao và content context an toàn; external route mới ưu tiên hơn stack cũ.<br>**Structure:** Chỉ dựng state còn hiệu lực.<br>**Behavior:** Force quit không mặc định auto-resume playback.<br>**State:** State tạm/nhạy cảm/hết hạn bị discard.<br>**Interaction rules:** **Cần xác nhận:** restoration depth, playback auto-resume và pending-route persistence. |

**Tham chiếu:** Research §8; Mục 4 — Background / Foreground / Process restoration

**Ngoại lệ so với trạng thái chung:** External route mới khi cold start có độ ưu tiên cao hơn việc phục hồi stack cũ.

**Cần xác nhận:** P1 — restoration depth, cold-launch playback policy và minimum iOS/device matrix.

### Accessibility & System Interaction / Cross-cutting Rules

Các ràng buộc áp dụng xuyên suốt navigation và playback.

| Screen | Section | Feature / Thành phần | Mô tả chi tiết |
| --- | --- | --- | --- |
| All Navigation Surfaces | Accessibility | VoiceOver / Dynamic Type / Switch Control | **Flow:** Sau navigation, focus tới heading/nội dung chính hợp lý.<br>**Structure:** Back, Close, Player expansion và Mini View có label/action rõ ràng.<br>**Behavior:** Dynamic Type không làm mất action quan trọng; Reduce Motion không làm mất nghĩa destination/state.<br>**State:** Focus phản ánh màn đang active.<br>**Interaction rules:** Không chỉ dựa vào icon không label. |
| All Navigation Surfaces | System Gesture | Edge-back / Safe Area | **Flow:** Gesture từ system edge ưu tiên Back của iOS.<br>**Structure:** Reflow theo Dynamic Island, cuộc gọi, Home Indicator và Mini View.<br>**Behavior:** Custom gesture không lấn edge-back; safe-area change không reset stack.<br>**State:** Gesture bị hủy giữ nguyên route/state.<br>**Interaction rules:** Tracking theo intent/kết quả, không theo implementation gesture. |

**Tham chiếu:** Research §7, §10; Apple HIG references trong research

**Ngoại lệ so với trạng thái chung:** Không có.

**Cần xác nhận:** minimum iOS và device/accessibility test matrix chính thức.

### Điểm chặn handoff

| ID | Mức ưu tiên | Cần xác nhận | Phần bị chặn |
| --- | --- | --- | --- |
| Q-001 | **P0** | Danh sách/thứ tự top-level areas; reselection ở màn con và root. | Primary navigation, state per area, QA |
| Q-002 | **P0** | Chạm Mini View mở Full Player hay current Detail. | Playback navigation, acceptance criteria |
| Q-003 | **P0** | Full Player là presentation hay route độc lập; external entry dựng context nào phía dưới. | Back/dismiss, restoration, deep link |
| Q-004 | **P0** | Route taxonomy/fallback cho VOD, Live Channel, Event, Sport Match, Playlist và các action. | Router contract, error, analytics, QA |
| Q-005 | **P0** | Pending route TTL; resume/discard; có persist qua process termination hay không. | Login/entitlement, security, restoration |

> Chỉ sau khi Q-001 đến Q-005 được chốt, tài liệu mới có thể chuyển từ **Bị chặn** sang bản BA handoff đầy đủ để review implementation.
