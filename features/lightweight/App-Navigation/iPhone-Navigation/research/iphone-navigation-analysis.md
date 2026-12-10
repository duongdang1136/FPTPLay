# Phân tích điều hướng iPhone cho ứng dụng FPT Play

- **Dự án:** FPT Play
- **Nền tảng:** Ứng dụng iPhone
- **Loại tài liệu:** Research / phân tích điều hướng nền tảng
- **Ngày cập nhật:** 10/12/2026
- **Trạng thái:** Draft for Review
- **Giới hạn yêu cầu:** Không thiết kế UI, không benchmark đối thủ

## 1. Mục tiêu

Phân tích mô hình điều hướng phù hợp cho FPT Play trên iPhone, tập trung vào hành vi, trạng thái và quy tắc chuyển màn hình để Product, BA, iOS Dev và QA có cùng baseline.

Tài liệu này:

- Không đề xuất giao diện, style hoặc wireframe.
- Không so sánh FPT Play với ứng dụng khác.
- Không thay thế đặc tả của từng feature.
- Tập trung vào điều hướng cấp ứng dụng, điều hướng trong từng khu vực, Player, Mini View, deep link, lifecycle và phục hồi trạng thái.

> **Giả định ngôn ngữ:** Cụm “dou ứng dụng” trong yêu cầu được hiểu là “cho ứng dụng”.

## 2. Kết luận đề xuất

FPT Play nên dùng một mô hình điều hướng thống nhất gồm 4 lớp:

1. **Primary navigation:** chuyển giữa các khu vực cấp cao của ứng dụng.
2. **Stack navigation:** đi từ danh sách/landing tới Detail và các màn con trong cùng khu vực.
3. **Playback presentation:** quản lý Player inline, Full Player và Mini View độc lập nhưng đồng bộ với navigation context.
4. **External routing:** đưa deep link, Universal Link, notification và Live Activity vào đúng destination bằng một router chung.

Nguyên tắc cốt lõi:

- Mỗi khu vực cấp cao giữ navigation stack riêng.
- Back luôn quay lại context gần nhất, không mặc định đưa về Home.
- Full Player là playback surface; không được tự tạo một content journey mới tách khỏi Detail nguồn.
- Mini View là playback state toàn cục, không phải một màn hình trong stack.
- Mọi external entry phải đi qua cùng route contract, eligibility check và fallback rule.
- Điều hướng không được làm mất playback, selection hoặc dữ liệu hợp lệ nếu destination/context vẫn còn hiệu lực.

## 3. Phạm vi

### 3.1. In scope

- Chuyển giữa các khu vực cấp cao.
- Điều hướng Landing/List → Detail → màn con.
- Back, close, dismiss và chọn lại khu vực hiện tại.
- Player inline, Full Player, Mini View và Picture in Picture (PiP).
- Deep link, Universal Link, push notification, Live Activity và shortcut bên ngoài ứng dụng.
- Login/entitlement gate trong quá trình routing.
- Cold start, warm start, background/foreground và process restoration.
- Trạng thái loading, invalid route, content unavailable và mất mạng.
- Accessibility và xung đột gesture hệ thống liên quan tới navigation.
- Yêu cầu tracking và QA ở mức hành vi.

### 3.2. Out of scope

- Số lượng, tên, thứ tự và icon cụ thể của các khu vực cấp cao.
- Thiết kế Tab Bar, Navigation Bar, transition animation hoặc visual style.
- Benchmark ứng dụng streaming khác.
- API schema chi tiết hoặc implementation Swift/UIKit/SwiftUI.
- Business rule riêng của từng loại nội dung nếu đã có tài liệu feature sở hữu.
- Navigation trên iPad, Android, Web, Smart TV và Box.

## 4. Mô hình điều hướng đề xuất

### 4.1. Primary navigation

Primary navigation chỉ dùng để chuyển giữa các khu vực cấp cao, không dùng để thực thi action.

**Điều kiện → Kết quả**

- User chọn một khu vực khác → Hệ thống mở khu vực đó tại navigation state gần nhất còn hợp lệ.
- User chọn lại khu vực đang active khi đang ở màn con → Hệ thống quay về root của khu vực đó; hành vi scroll-to-top nếu đã ở root cần Product chốt riêng.
- Một khu vực tạm thời không có dữ liệu → Giữ entry ổn định và hiển thị trạng thái tương ứng; không tự ẩn entry làm thay đổi cấu trúc điều hướng.
- User chuyển khu vực khi đang phát nội dung → Playback tiếp tục bằng Mini View nếu loại nội dung/policy cho phép; nếu không cho phép thì xử lý theo playback contract, không dừng ngầm.
- User quay lại khu vực trước → Khôi phục stack, selection và vị trí cuộn còn hợp lệ; dữ liệu hết hạn thì refresh tại chỗ.

### 4.2. Stack navigation trong từng khu vực

Mỗi khu vực cấp cao có stack độc lập, ví dụ theo logic khái niệm:

`Root/Landing → Collection/List → Content Detail → Child Detail`

**Điều kiện → Kết quả**

- User chọn một content card → Push đúng Detail vào stack hiện tại.
- User chọn item liên quan từ Detail → Push Detail mới, không ghi đè history khi user vẫn cần quay lại Detail nguồn.
- User nhấn Back hoặc dùng interactive edge-back → Pop đúng một cấp và giữ state của màn trước.
- Route tới destination trùng với màn đang hiển thị cùng content ID → Không push bản sao; cập nhật/foreground màn hiện tại nếu cần.
- Route tới content khác cùng loại → Push hoặc replace theo source context đã định nghĩa; không để router tự quyết khác nhau giữa các entry point.
- Content bị xóa/hết quyền khi Back → Quay tới ancestor gần nhất còn hợp lệ và thông báo ngắn gọn nếu cần.

### 4.3. Modal/sheet navigation

Modal chỉ nên dùng cho tác vụ ngắn, tách biệt và có cách đóng rõ ràng; không dùng modal để chứa một cây điều hướng dài như “ứng dụng trong ứng dụng”.

**Điều kiện → Kết quả**

- Tác vụ ngắn cần giữ context nền, ví dụ chọn option hoặc xác nhận → Có thể trình bày dạng modal/sheet theo feature contract.
- Tác vụ trở thành journey nhiều cấp → Chuyển sang stack/full-screen flow có đường quay lại rõ ràng.
- User dismiss modal không có dữ liệu chưa lưu → Quay lại đúng context nền.
- User dismiss khi có dữ liệu chưa lưu → Yêu cầu xác nhận trước khi mất dữ liệu.
- Một modal đang mở và phát sinh modal khác → Đóng/hoàn tất modal hiện tại trước; không chồng nhiều modal trừ system alert bắt buộc.

## 5. Điều hướng liên quan Player

### 5.1. Player inline và Full Player

Playback state và navigation state cần được tách riêng nhưng liên kết bằng content context.

**Điều kiện → Kết quả**

- User mở Content Detail → Player inline hiển thị/phát theo business rule của loại nội dung.
- User chủ động mở Full Player → Giữ nguyên content ID, item/tập/kênh, progress, play/pause, subtitle, audio và entitlement state.
- User thoát Full Player → Trở lại đúng Detail/context nguồn; không mặc định về Home hoặc root.
- Full Player được mở từ external route mà chưa có Detail trong stack → Router dựng destination hợp lệ phía dưới hoặc định nghĩa một fallback context rõ ràng trước khi present Player.
- User chuyển nội dung trong Full Player → Navigation context phải cập nhật đủ để khi thoát Player hiển thị đúng Detail của nội dung hiện tại, trừ khi feature contract quy định khác.
- Lỗi Player → Giữ navigation context; lỗi phát không được tự đóng Detail.

### 5.2. Mini View

Mini View là playback overlay/accessory cấp ứng dụng, không phải một route trong stack.

**Điều kiện → Kết quả**

- User rời Full Player/Detail trong khi playback được phép tiếp tục → Chuyển sang Mini View và giữ playback state.
- User chạm Mini View → Mở lại Full Player hoặc Detail theo một policy duy nhất; không thay đổi tùy khu vực nếu không có lý do nghiệp vụ.
- User đóng Mini View → Kết thúc playback session theo Player contract; không thay đổi navigation stack hiện tại.
- User mở nội dung mới khi Mini View đang phát → Áp dụng replace/confirmation rule của Player; không tạo hai playback session.
- Mini View che khu vực điều hướng hoặc CTA → Layout owner phải dành safe area/accessory space; navigation vẫn thao tác được.

### 5.3. Picture in Picture

**Điều kiện → Kết quả**

- Nội dung, thiết bị, iOS và entitlement hỗ trợ PiP → Playback có thể tiếp tục ngoài ứng dụng theo policy đã chốt.
- User quay lại ứng dụng từ PiP → Phục hồi đúng content context, không tạo Player hoặc audio session thứ hai.
- User mở một external route khác khi PiP đang chạy → Router xử lý destination mới nhưng vẫn tuân thủ chính sách một playback session.
- PiP không được hỗ trợ → Không khởi tạo PiP; giữ nguyên navigation/playback hiện tại.

## 6. External routing

### 6.1. Nguồn route

Router chung cần nhận route từ:

- Universal Link từ website hoặc ứng dụng khác.
- Custom URL scheme nếu còn yêu cầu tương thích legacy.
- Push notification.
- Live Activity / Dynamic Island / Lock Screen.
- Spotlight, Siri, widget hoặc shortcut nếu được hỗ trợ.
- Banner/CTA nội bộ trong ứng dụng.

Universal Link nên là lựa chọn mặc định cho public content route vì cùng một HTTPS URL có thể mở ứng dụng khi đã cài hoặc fallback về web khi chưa cài; domain-app association giúp hạn chế app không được phép nhận route.

### 6.2. Route contract tối thiểu

Mỗi route cần xác định được:

- `destination_type`: loại màn đích.
- `content_id`: định danh nội dung chính.
- `subcontent_id`: tập, trận, kênh hoặc item con nếu có.
- `source`: nguồn phát sinh route.
- `action`: view, play, resume hoặc action hợp lệ khác.
- `campaign/context`: chỉ dùng khi cần tracking, không quyết định quyền truy cập.
- `fallback`: destination an toàn khi route không còn hợp lệ.

Không đưa token, thông tin đăng nhập hoặc dữ liệu nhạy cảm vào URL.

### 6.3. Routing pipeline

Mọi route nên đi qua cùng thứ tự:

1. Parse và validate cấu trúc route.
2. Resolve destination và content hiện hành.
3. Kiểm tra phiên bản ứng dụng/capability.
4. Kiểm tra login nếu destination yêu cầu.
5. Kiểm tra entitlement/availability/region nếu cần.
6. Dựng navigation context.
7. Mở destination hoặc fallback.
8. Ghi tracking kết quả cuối cùng.

**Điều kiện → Kết quả**

- Route hợp lệ, user đủ điều kiện → Mở đúng destination, không đi vòng qua Home.
- Route cần login, user chưa đăng nhập → Mở Login; đăng nhập thành công thì resume route ban đầu đúng một lần.
- User hủy Login → Trở lại context trước hoặc fallback an toàn; không lặp lại Login.
- Route cần gói/quyền xem → Mở đúng entitlement flow; thành công thì resume destination, thất bại/hủy thì giữ context hợp lệ.
- Content không tồn tại/hết hạn → Hiển thị thông báo phù hợp và mở fallback đã định nghĩa.
- Route không được app version hỗ trợ → Mở fallback hoặc yêu cầu cập nhật theo release policy.
- Cùng route được nhận nhiều lần gần nhau → Deduplicate để không push nhiều màn hoặc phát sinh nhiều playback session.

## 7. Back, close và gesture hệ thống

Ba action cần có nghĩa khác nhau:

- **Back:** quay lại một cấp trong stack.
- **Close/Dismiss:** đóng presentation tạm thời và trở về context nền.
- **Exit playback surface:** thoát Full Player nhưng không nhất thiết dừng playback.

**Điều kiện → Kết quả**

- User edge-swipe Back trên màn push → Hành vi tương đương nút Back và giữ màn trước.
- Gesture bắt đầu tại vùng system edge → Không để custom gesture Player/navigation ghi đè hành vi hệ thống.
- User Back từ root khu vực → Không tự thoát ứng dụng và không nhảy sang khu vực khác.
- User dismiss Full Player → Trở về Detail/context nguồn theo Player rule.
- User dismiss modal → Đóng modal, không pop stack phía dưới.
- Gesture bị hủy giữa chừng → Giữ nguyên route và state, không tracking như navigation thành công.

## 8. State preservation và restoration

Cần tách các nhóm state:

1. **Primary state:** khu vực đang active và stack của từng khu vực.
2. **Screen state:** content ID, filter/selection, vị trí cuộn và dữ liệu đã tải còn hiệu lực.
3. **Playback state:** content/item ID, progress, play/pause, Player surface, subtitle/audio và PiP.
4. **Pending route state:** route đang chờ Login/entitlement/resolve.

**Điều kiện → Kết quả**

- App vào background rồi foreground khi process còn sống → Giữ nguyên navigation và playback context; chỉ refresh dữ liệu theo TTL/policy.
- iOS terminate process trong background → Khôi phục route cấp cao và content context an toàn; state tạm không còn hợp lệ thì dùng default.
- User force quit → Không mặc định auto-resume playback; áp dụng policy sản phẩm riêng cho cold launch.
- App được cold-start bằng external route → Ưu tiên xử lý route mới thay vì restore stack cũ, nhưng vẫn phục hồi dữ liệu cần thiết để dựng destination.
- App warm-start bằng external route → Route mới được xử lý trên context hiện tại, không reset toàn bộ app.
- Pending route đang chờ Login nhưng app bị background/terminate → Chỉ resume nếu route còn hợp lệ và không chứa dữ liệu nhạy cảm.

Không dùng state restoration để lưu secret hoặc coi UI state là nguồn dữ liệu nghiệp vụ.

## 9. Error và fallback

| Tình huống | Hành vi đề xuất |
| --- | --- |
| Route sai format | Không mở destination; dùng fallback an toàn và ghi nhận `invalid_route`. |
| Content không tồn tại | Thông báo nội dung không còn khả dụng; quay về collection/root liên quan nếu xác định được. |
| Mất mạng trước khi resolve | Giữ context, hiển thị retry; không push màn rỗng lặp lại. |
| API Detail lỗi | Hiển thị error/retry tại destination; Back vẫn hoạt động. |
| Entitlement hết hạn | Dừng/chặn playback theo contract và mở flow phù hợp; không bypass route check. |
| Destination không hỗ trợ trên iPhone/app version | Dùng fallback đã khai báo; không crash hoặc đứng loading vô hạn. |
| Route trùng destination hiện tại | Foreground/refresh có kiểm soát; không push duplicate. |
| Login thành công nhưng route đã hết hạn | Không mở nội dung cũ; thông báo và dùng fallback. |

## 10. Accessibility và ràng buộc iPhone

**Điều kiện → Kết quả**

- Màn mới được push/present → VoiceOver focus chuyển tới tiêu đề hoặc phần tử đầu tiên có ý nghĩa.
- Back/dismiss hoàn tất → Focus quay về entry point đã mở màn nếu entry point còn tồn tại.
- Dynamic Type lớn → Navigation action quan trọng vẫn đọc và thao tác được; không chỉ dựa vào icon không có label.
- Reduce Motion được bật → Transition không phụ thuộc animation để truyền đạt destination/state.
- Switch Control/Voice Control được dùng → Back, close, Player expansion và Mini View đều có action/label rõ ràng.
- Safe area thay đổi do Dynamic Island, cuộc gọi hoặc Home Indicator → Navigation và Player reflow, không reset stack.

## 11. Tracking tối thiểu

Không gắn tracking vào implementation gesture riêng; ghi nhận theo intent và kết quả điều hướng.

Sự kiện tối thiểu nên phân biệt:

- Route received: source, destination type, content ID đã chuẩn hóa.
- Route resolved / rejected / fallback.
- Navigation started / completed / cancelled.
- Login gate và entitlement gate: shown, success, cancel, fail.
- Full Player open/close, Mini View open/close/restore, PiP return.
- Restoration success/fallback.

Nguyên tắc:

- Không ghi token, URL chứa dữ liệu nhạy cảm hoặc PII thô.
- Một user action chỉ tạo một navigation completion.
- Telemetry lỗi không được chặn điều hướng.

## 12. QA matrix bắt buộc

### 12.1. Entry source

- Internal card/CTA.
- Universal Link.
- Push notification.
- Live Activity/Dynamic Island/Lock Screen.
- Cold start và warm start.

### 12.2. User state

- Guest.
- Logged-in, không entitlement.
- Logged-in, có entitlement.
- Session hết hạn giữa flow.

### 12.3. App/playback state

- Không playback.
- Player inline.
- Full Player.
- Mini View.
- PiP.
- Background/foreground.
- Process bị iOS terminate.

### 12.4. Destination state

- Hợp lệ.
- Không tồn tại/hết hạn.
- Mất mạng.
- API lỗi.
- Trùng destination hiện tại.
- App version không hỗ trợ.

### 12.5. Kiểm thử trọng điểm

1. Chuyển khu vực rồi quay lại: stack và scroll còn đúng.
2. Back từ Detail con: về đúng Detail nguồn, không về Home.
3. Mở/thoát Full Player: giữ content, progress và context.
4. Chuyển Full Player → Mini View → Detail/Full Player: không tạo session trùng.
5. Universal Link khi app đóng/mở nền: cùng destination và business rule.
6. Route cần Login: success resume một lần; cancel không loop.
7. Route cần entitlement: success resume; fail giữ fallback hợp lệ.
8. Nhận cùng push/link nhiều lần: không push duplicate.
9. iOS terminate app rồi restore: không crash, không phục hồi state hết hạn.
10. VoiceOver và edge-back: focus đúng, không xung đột gesture Player.

## 13. Rủi ro

- **Nhiều router riêng theo nguồn:** push, link và CTA nội bộ có thể mở destination khác nhau.
- **Playback gắn chặt vào stack:** đổi khu vực hoặc Back có thể dừng video ngoài ý muốn.
- **Không có duplicate policy:** tạo nhiều Detail, Player hoặc analytics event.
- **Login/entitlement không giữ pending route:** user hoàn tất gate nhưng bị đưa về Home.
- **Restore quá nhiều state:** mở lại surface cũ đã hết hạn hoặc chứa dữ liệu không còn hợp lệ.
- **Custom gesture lấn system edge:** làm Back không ổn định và giảm accessibility.
- **Không định nghĩa fallback:** route lỗi dẫn tới loading vô hạn hoặc màn rỗng.

## 14. Open questions cần chốt

| # | Mức ưu tiên | Câu hỏi | Ảnh hưởng |
| --- | --- | --- | --- |
| OQ-01 | **P0** | Danh sách khu vực cấp cao, thứ tự và hành vi khi chọn lại khu vực active là gì? | Chốt primary navigation và state per khu vực |
| OQ-02 | **P0** | Khi chạm Mini View, destination chuẩn là Full Player hay Content Detail? | Chốt playback navigation và acceptance criteria |
| OQ-03 | **P0** | Full Player được quản lý như presentation trên Detail hay route độc lập; khi mở từ external link cần dựng context nào phía dưới? | Chốt Back/dismiss/deep-link behavior |
| OQ-04 | **P0** | Route taxonomy và fallback chính thức cho VOD, Live Channel, Event, Sport Match, Playlist là gì? | Chốt router contract và QA |
| OQ-05 | **P0** | Sau Login/entitlement, pending route tồn tại bao lâu và trường hợp nào được resume? | Tránh loop, route stale và sai quyền |
| OQ-06 | P1 | Khi chọn lại khu vực active ở root, hệ thống giữ vị trí hay scroll-to-top/refresh? | Chốt consistency primary navigation |
| OQ-07 | P1 | Cold launch bình thường khôi phục stack cũ tới mức nào; có auto-resume playback không? | Chốt restoration và privacy/product expectation |
| OQ-08 | P1 | Khi user mở content mới trong lúc Mini View/PiP đang phát, hệ thống replace ngay hay xác nhận? | Chốt single playback session |
| OQ-09 | P1 | Phiên bản iOS tối thiểu và device matrix chính thức là gì? | Chốt API/capability và regression scope |
| OQ-10 | P2 | Spotlight, Siri, widget và shortcut có thuộc routing scope release đầu không? | Chốt external entry inventory |

## 15. Thứ tự triển khai tài liệu tiếp theo

1. Product chốt 5 câu P0.
2. Lập route inventory cho toàn bộ destination FPT Play.
3. Chuẩn hóa route contract và fallback matrix.
4. Chuẩn hóa playback-navigation state machine.
5. Viết acceptance criteria cho primary navigation, external routing và restoration.
6. QA lập test matrix theo mục 12.
7. Chỉ sau khi behavior ổn định mới viết final implementation handoff.

## 16. Nguồn tham chiếu

### Nguồn nội bộ

- `features/lightweight/VOD/Detail-VOD/research/detail-vod-iphone-app-analysis.md` — baseline đặc thù iPhone, Player, lifecycle và state restoration.
- `features/final-docs/Video-Player/Gesture-Video-Player/product/Gesture-Video-Player-Spec.md` — baseline Full Player, Mini View, Detail và xung đột gesture.
- `features/final-docs/Sport-Zone/Live-Activity/product/Live-Activity.md` — external entry từ Live Activity và deeplink về Match Detail.

### Nguồn Apple chính thức

- Apple Human Interface Guidelines — Navigation and search: <https://developer.apple.com/design/human-interface-guidelines/navigation-and-search>
- Apple Human Interface Guidelines — Tab bars: <https://developer.apple.com/design/human-interface-guidelines/tab-bars>
- Apple Human Interface Guidelines — Modality: <https://developer.apple.com/design/human-interface-guidelines/modality>
- Apple Human Interface Guidelines — Going full screen: <https://developer.apple.com/design/human-interface-guidelines/going-full-screen>
- Apple Developer — Allowing apps and websites to link to your content: <https://developer.apple.com/documentation/xcode/allowing-apps-and-websites-to-link-to-your-content>
- Apple Developer — Restoring your app’s state with SwiftUI: <https://developer.apple.com/documentation/swiftui/restoring-your-app-s-state-with-swiftui>

## 17. Kết luận

Điểm cần chuẩn hóa trước tiên không phải hiệu ứng chuyển màn hình mà là **navigation ownership**: khu vực cấp cao sở hữu stack, Player sở hữu playback state, router sở hữu external entry và feature sở hữu eligibility. Khi bốn trách nhiệm này được tách rõ, FPT Play có thể giữ đúng context khi Back, chuyển khu vực, mở deep link, qua Login/entitlement và phục hồi sau lifecycle iOS mà không tạo màn hình hoặc playback session trùng.