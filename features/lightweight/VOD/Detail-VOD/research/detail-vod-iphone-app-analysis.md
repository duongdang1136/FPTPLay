# Detail VOD — Phân tích đặc thù ứng dụng iPhone

- **Dự án:** FPT Play
- **Nền tảng:** Ứng dụng iPhone
- **Loại tài liệu:** Research / phân tích hành vi nền tảng
- **Ngày cập nhật:** 06/12/2026
- **Trạng thái:** Draft for Review
- **Baseline đối chiếu:** `product/Detail-VOD-Change-Handoff-v1.1.md`, phiên bản nghiệp vụ V1.3 ngày 13/11/2026

## 1. Mục tiêu

Phân tích các điều kiện và hành vi riêng của iPhone khi triển khai Detail VOD V1.3, nhằm làm rõ yêu cầu cho Product, BA, iOS Dev và QC trước khi chuyển sang đặc tả triển khai.

Tài liệu này:

- Không thiết kế hoặc đề xuất UI.
- Không benchmark sản phẩm đối thủ.
- Không thay đổi business rule của baseline Detail VOD V1.3.
- Chỉ bổ sung các ràng buộc nền tảng iPhone liên quan tới safe area, Dynamic Island, Player, orientation, Picture in Picture (PiP), state restoration, gesture, accessibility và kiểm thử.

## 2. Baseline V1.3 được kế thừa

Các quy tắc sau tiếp tục áp dụng nếu không có quyết định thay đổi riêng cho iPhone:

- Player, Pin Subscription, Shoppertainment, Like, Share, Download/D2G, AI Comment và entitlement kế thừa baseline hiện hành.
- Bình luận tiếp tục dùng Floating Button; không chuyển vào Detail Flat.
- Danh sách Series tại Detail Flat hỗ trợ Number View và Thumbnail View khi cấu hình cho phép; mặc định Number View nếu chưa có state.
- Playlist luôn dùng Thumbnail View và không dùng Navigation Chip.
- VOD lẻ không có Trailer thì ẩn block Danh sách; có Trailer thì áp dụng layout danh sách tương ứng.
- View Style được lưu cho đúng Detail trong app session; Back rồi mở lại đúng Detail thì khôi phục lựa chọn.
- Bottom Sheet Danh sách và danh sách trong Fullscreen Player dùng presentation riêng, không kế thừa View Style của Detail Flat.
- Sprint 29 chưa áp dụng phân trang; client dùng dataset của response hiện tại.
- Một block con lỗi không được làm đóng toàn bộ Detail hoặc xóa dữ liệu hợp lệ ở block khác.
- Không có dữ liệu thì ẩn block, trừ trường hợp baseline quy định empty state.

## 3. Phân tích đặc thù iPhone

### 3.1. Safe area và Dynamic Island

**Điều kiện → Kết quả**

- iPhone có notch hoặc Dynamic Island → Nội dung tương tác, điều khiển Player và thông tin quan trọng phải nằm trong safe area do iOS cung cấp; không suy đoán inset theo model máy.
- Safe-area inset thay đổi khi xoay màn hình, mở/đóng system overlay hoặc chuyển trạng thái Player → Màn hình phải cập nhật layout theo inset mới mà không làm mất playing state, vị trí cuộn hoặc selection.
- Nội dung được phép hiển thị edge-to-edge → Chỉ vùng nền/hình ảnh không tương tác được mở rộng ra ngoài safe area; hit target và nội dung cần đọc vẫn tuân thủ safe area.
- Dynamic Island đang hiển thị hoạt động hệ thống → Không đặt giả định vùng phía trên luôn khả dụng; không để control quan trọng bị che hoặc khó thao tác.
- Home Indicator xuất hiện ở cạnh dưới → Bottom Sheet, CTA, danh sách và vùng cuộn phải tính bottom inset; item cuối phải có thể cuộn tới và thao tác đầy đủ.
- Có cuộc gọi, hotspot hoặc trạng thái hệ thống làm thay đổi inset → Detail và Player phải reflow ổn định, không reload dữ liệu chỉ vì safe area thay đổi.

### 3.2. Player inline, fullscreen và orientation

**Điều kiện → Kết quả**

- Mở Detail ở portrait → Player inline và các block Detail hoạt động theo baseline; không tự động ép landscape khi chưa có quyết định sản phẩm.
- User chủ động mở fullscreen → Player chuyển sang presentation fullscreen, giữ nguyên content ID, item/tập đang phát, progress, playback state, subtitle/audio selection và entitlement state.
- Thoát fullscreen → Quay lại đúng Detail, giữ View Style, season/item selection và vị trí cuộn hợp lý; không gọi lại toàn bộ màn nếu dữ liệu vẫn hợp lệ.
- Xoay thiết bị khi fullscreen → Chỉ thay đổi orientation nếu chính sách orientation của ứng dụng và Player cho phép; quá trình xoay không được restart video hoặc tạo phiên phát trùng.
- Xoay thiết bị khi Player inline → Hành vi phải theo một policy thống nhất: giữ portrait hoặc cho phép chuyển fullscreen landscape; chưa được tự suy diễn từ kích thước màn hình.
- Rotation diễn ra trong lúc Bottom Sheet/Dropdown đang mở → Cần quy định surface được giữ, đóng hay dựng lại; dù chọn phương án nào cũng phải giữ dữ liệu và item đang phát.
- Orientation lock của hệ thống đang bật → Ứng dụng tôn trọng trạng thái hệ thống, trừ khi sản phẩm đã phê duyệt behavior fullscreen riêng và kỹ thuật iOS hỗ trợ an toàn.
- Player gặp lỗi khi đổi orientation → Hiển thị/reuse error state của Player; phần Detail còn lại vẫn hoạt động.

### 3.3. Picture in Picture (PiP)

**Điều kiện → Kết quả**

- Thiết bị, phiên bản iOS, loại stream và entitlement hỗ trợ PiP → Có thể cho phép bắt đầu PiP theo policy sản phẩm.
- Nội dung hoặc quyền phát không hỗ trợ PiP → Không khởi tạo PiP; không làm dừng hoặc mất state Player hiện tại ngoài rule entitlement.
- PiP được bắt đầu khi rời app → Playback tiếp tục theo capability và policy đã chốt; app lưu đủ context để phục hồi đúng Detail khi quay lại.
- User chạm quay lại ứng dụng từ PiP → Mở/phục hồi đúng nội dung, item/tập, progress và trạng thái Player; tránh tạo hai Player hoặc hai audio session.
- User đóng cửa sổ PiP → Kết thúc/giữ playback theo policy sản phẩm; cập nhật state trong Detail nhất quán.
- Entitlement hết hạn hoặc stream lỗi trong PiP → Dừng hoặc chuyển lỗi theo contract hiện hành; khi quay lại app phải phản ánh đúng trạng thái, không tự bypass entitlement.
- App chuyển foreground/background liên tục trong lúc PiP → Không nhân đôi tracking playback, session hoặc heartbeat.
- PiP không nằm trong phạm vi release → Phải ghi rõ out of scope; background/foreground vẫn cần state restoration bình thường.

### 3.4. State restoration và lifecycle

Cần phân biệt hai lớp state:

1. **Playback state:** content/item ID, progress, playing/paused, fullscreen/PiP, audio/subtitle nếu được phép lưu.
2. **Detail presentation state:** season đang chọn, View Style, item đang focus/playing, vị trí cuộn, surface đang mở và dữ liệu block đã tải.

**Điều kiện → Kết quả**

- App vào background rồi quay lại khi process còn sống → Khôi phục tại chỗ, giữ playback và Detail state phù hợp; refresh entitlement/data chỉ khi policy yêu cầu.
- iOS giải phóng process trong background → Khi mở lại từ restoration/deeplink, ưu tiên phục hồi content và playback context an toàn; state tạm không còn hợp lệ thì dùng default của baseline.
- Back rồi mở lại đúng Detail trong cùng app session → Khôi phục View Style theo V1.3; các state khác chỉ khôi phục nếu được xác nhận rõ phạm vi.
- Mở một Detail khác → Không áp dụng nhầm View Style, season, scroll hoặc playing item của Detail trước.
- Dữ liệu đã thay đổi sau khi restore → Reconcile theo response mới; item không còn tồn tại thì bỏ selection cũ và dùng fallback hợp lệ, không giữ tham chiếu lỗi.
- Token/entitlement hết hạn trong lúc background → Kiểm tra lại theo cơ chế hiện hành trước khi tiếp tục phát; không hiển thị state được xem như còn quyền khi backend đã từ chối.
- Memory warning → Có thể giải phóng cache không thiết yếu nhưng phải giữ định danh tối thiểu để phục hồi đúng content và tránh reload không kiểm soát.

### 3.5. Gesture và xung đột gesture

Các vùng có nguy cơ xung đột gồm Player, horizontal slider, vertical scroll của Detail, Bottom Sheet, Season Dropdown, Navigation Chip/Scroll Spy và system edge gesture.

**Điều kiện → Kết quả**

- Swipe ngang trong slider → Ưu tiên cuộn slider khi gesture bắt đầu trong vùng slider; không kích hoạt thao tác Player ngoài ý muốn.
- Swipe dọc trên Detail → Cuộn Detail; Player không chiếm gesture nếu gesture không bắt đầu trên control Player được hỗ trợ.
- Pan trên Bottom Sheet → Điều khiển sheet hoặc nội dung bên trong theo trạng thái sheet; tránh đồng thời cuộn Detail phía sau.
- Swipe từ mép trái → Không chặn system back gesture bằng vùng tương tác tùy biến, trừ nơi framework iOS xử lý hợp lệ.
- Tap/drag trên Player control → Player xử lý gesture; không truyền xuyên xuống Detail.
- Double tap hoặc gesture đặc thù Player → Chỉ áp dụng nếu đã có trong baseline Player; tài liệu này không bổ sung gesture mới.
- VoiceOver đang bật → Custom gesture không được là cách duy nhất để thực hiện action; mọi action phải truy cập được qua accessibility action/control tương ứng.
- Gesture bị hủy do notification, Control Center hoặc app background → UI trở về state ổn định, không để sheet/card ở trạng thái trung gian.

### 3.6. Accessibility

**Điều kiện → Kết quả**

- VoiceOver bật → Thứ tự focus phải theo thứ tự nội dung và action hợp lý: Player, Card Info/Đọc thêm, action, Danh sách và các block tiếp theo; không focus vào phần tử ẩn.
- Đổi Number View/Thumbnail View → Giữ hoặc chuyển focus tới điểm hợp lý đã thống nhất; không đưa focus về đầu màn hình ngoài ý muốn.
- Mở Bottom Sheet, Season Dropdown hoặc Đọc thêm → Focus chuyển vào surface mới; khi đóng, focus quay về entry point đã mở surface.
- Dynamic Type tăng → Nội dung và control phải hỗ trợ text scaling theo component hệ thống/design token hiện hành; không cắt mất thông tin hoặc action thiết yếu.
- Reduce Motion bật → Giảm hoặc bỏ animation không thiết yếu; thay đổi state vẫn phải nhận biết được.
- Differentiate Without Color / Increase Contrast bật → Trạng thái playing, selected, disabled và error không được truyền đạt chỉ bằng màu sắc.
- Caption/subtitle được sử dụng → Player tôn trọng cài đặt và capability hiện hành; nội dung subtitle không bị Dynamic Island, Home Indicator hoặc control che.
- Control có icon → Có accessibility label/value/trait phù hợp; label mô tả action thay vì chỉ đọc tên icon.
- Loading/Error/Empty state thay đổi → Thông báo accessibility phù hợp, tránh lặp announcement do re-render.
- Hardware keyboard hoặc Switch Control được dùng → Các action chính phải truy cập được theo focus order hợp lý nếu ứng dụng hỗ trợ input tương ứng.

## 4. Hành vi cần bảo toàn theo luồng chính

### 4.1. Chọn tập hoặc item

- Chọn item hợp lệ → Player phát đúng item và cập nhật playing state trong surface hiện tại.
- Sau khi vào/thoát fullscreen hoặc PiP → Playing indicator phải đồng bộ với Player.
- Item không còn hợp lệ hoặc không đủ entitlement → Không phát; hiển thị state theo baseline và giữ Detail có thể thao tác.

### 4.2. Đổi Number View và Thumbnail View

- Chỉ một mode được backend/config cho phép → Hiển thị mode đó và không cung cấp thao tác đổi mode.
- Cả hai mode được phép → User có thể đổi mode; state được lưu theo đúng Detail trong app session.
- Đổi mode → Không làm đổi season, playing item hoặc playback progress.
- Sau đổi mode → Cần quyết định rõ vị trí cuộn và accessibility focus; không tự mặc định cuộn về đầu nếu chưa được chốt.

### 4.3. Đọc thêm và Danh sách

- Mở surface → Không dừng Player trừ khi baseline có quy định rõ.
- Surface che một phần/toàn màn hình → Phải tuân thủ safe area, accessibility focus containment và hành vi đóng thống nhất.
- Đổi orientation hoặc app lifecycle thay đổi khi surface đang mở → Restore/close theo policy đã chốt, không làm mất playback context.

## 5. Rủi ro và phụ thuộc

| Nhóm | Rủi ro/phụ thuộc | Tác động nếu chưa chốt |
| --- | --- | --- |
| iOS support | Chưa có iOS tối thiểu | Không xác định chính xác API lifecycle, PiP và test coverage |
| Orientation | Chưa có policy inline/fullscreen | Dễ phát sinh hành vi xoay không nhất quán và lỗi restore |
| PiP | Chưa chốt phạm vi nội dung và lifecycle | Không thể hoàn thiện acceptance criteria hoặc tracking |
| State | Chưa chốt state bền vững ngoài app session | Dev/QC có thể hiểu khác nhau về restore |
| Surface | Chưa xác định presentation của Đọc thêm/Danh sách trên iPhone | Không chốt được focus, dismissal, rotation và restoration |
| Focus | Chưa chốt focus sau đổi View | Rủi ro accessibility và UX không nhất quán |
| Player contract | Phụ thuộc Player hiện hành | Cần xác nhận audio session, subtitle, tracking và entitlement behavior |
| Analytics | Chưa có rule chống duplicate khi PiP/restore | Có thể ghi nhận trùng play/session/heartbeat |

## 6. Test matrix đề xuất

### 6.1. Thiết bị và hình thái màn hình

| Nhóm thiết bị | Mục tiêu kiểm thử |
| --- | --- |
| iPhone màn hình nhỏ còn được hỗ trợ | Text scaling, item cuối, Bottom Sheet, Player control và vùng chạm |
| iPhone có notch | Top safe area, fullscreen và orientation |
| iPhone có Dynamic Island | Vùng Player/control, system overlay và thay đổi inset |
| iPhone màn hình lớn/Pro Max | Responsive behavior, slider, khoảng cuộn và fullscreen |

Không khóa model cụ thể cho đến khi chốt iOS tối thiểu và device support matrix của ứng dụng.

### 6.2. Phiên bản iOS

- Phiên bản iOS tối thiểu được hỗ trợ.
- Một phiên bản trung gian còn tỷ lệ người dùng đáng kể.
- Phiên bản iOS production mới nhất.
- Phiên bản iOS mới nhất đang được ứng dụng chính thức hỗ trợ nếu khác production latest.

### 6.3. Trạng thái ứng dụng và Player

| Chiều kiểm thử | Giá trị tối thiểu |
| --- | --- |
| App lifecycle | Cold launch, foreground, background, process terminated, memory pressure |
| Player | Idle, loading, playing, paused, ended, error |
| Presentation | Inline, fullscreen portrait nếu hỗ trợ, fullscreen landscape, PiP nếu hỗ trợ |
| Orientation | Portrait, landscape left/right, orientation lock bật |
| Network | Wi-Fi ổn định, cellular, chậm, mất mạng, phục hồi mạng |
| Account/entitlement | Guest, logged-in có quyền, không có quyền, quyền hết hạn khi background |
| Content | VOD lẻ có/không Trailer, Series một/nhiều season, Playlist, D2G/Airline theo baseline |
| List mode | Number View, Thumbnail View, chỉ một mode được config, đổi mode khi đang phát |
| Accessibility | VoiceOver, Dynamic Type lớn, Reduce Motion, Increase Contrast |
| Entry point | Highlight/block, Inbox/Noti, social deeplink, Banner Ads |

### 6.4. Ca kiểm thử trọng yếu

1. Mở Detail từ từng entry point trên iPhone có Dynamic Island; xác nhận safe area và đúng content.
2. Phát một tập, vào fullscreen, xoay thiết bị, thoát fullscreen; xác nhận không restart và giữ progress.
3. Đổi View khi một item đang phát; xác nhận playing state, season và progress không đổi.
4. Background/foreground ở các trạng thái inline, fullscreen và PiP; xác nhận không tạo session phát trùng.
5. Đóng app do hệ thống rồi mở lại qua deeplink/restoration; xác nhận fallback an toàn nếu state cũ không còn hợp lệ.
6. Mở/đóng Đọc thêm, Danh sách, Season Dropdown bằng VoiceOver; xác nhận focus vào/ra đúng entry point.
7. Kiểm tra swipe slider, vertical scroll, Bottom Sheet và edge-back để phát hiện xung đột gesture.
8. Tăng Dynamic Type và bật VoiceOver trên màn hình nhỏ; xác nhận action chính vẫn truy cập được.
9. Hết entitlement hoặc mất mạng trong PiP/background; xác nhận trạng thái đồng bộ khi quay lại app.
10. Thay đổi safe area/orientation khi surface đang mở; xác nhận không mất Player hoặc dữ liệu hợp lệ.

## 7. Open questions cần chốt

| # | Mức ưu tiên | Câu hỏi | Ảnh hưởng |
| --- | --- | --- | --- |
| OQ-01 | **P0** | Phiên bản iOS tối thiểu và danh sách nhóm thiết bị iPhone được hỗ trợ là gì? | Chốt API khả dụng, device matrix và phạm vi regression |
| OQ-02 | **P0** | Chính sách orientation cho Detail inline và Player fullscreen là gì? Có tự vào fullscreen khi xoay landscape không? | Chốt navigation/presentation và acceptance criteria |
| OQ-03 | **P0** | PiP có nằm trong scope không; áp dụng cho loại nội dung, entitlement và entry/exit nào? | Chốt lifecycle, audio session, tracking và error handling |
| OQ-04 | **P0** | Trên iPhone, Đọc thêm và Danh sách dùng surface nào (push, modal, Bottom Sheet hay fullscreen) và quy tắc đóng là gì? | Chốt safe area, orientation, focus và restoration |
| OQ-05 | **P0** | Sau khi đổi Number View/Thumbnail View, scroll position và accessibility focus phải tới đâu: item đang phát, item vừa focus hay đầu danh sách? | Chốt UX, accessibility và test expectation |
| OQ-06 | P1 | Khi rotation/lifecycle xảy ra lúc Bottom Sheet, Dropdown hoặc Đọc thêm đang mở, surface được giữ, dựng lại hay đóng? | Chốt state restoration của surface |
| OQ-07 | P1 | Ngoài View Style trong app session, season, scroll position và surface state có cần lưu khi Back, background hoặc process bị terminate không? | Chốt ranh giới state bền vững |
| OQ-08 | P1 | Khi user đóng PiP hoặc quay lại app từ PiP, playback tiếp tục, pause hay dừng; màn hình đích là Detail hay Player fullscreen? | Chốt hành vi Player và navigation |
| OQ-09 | P1 | Player hiện hành đã có contract nào cho audio session interruption, subtitle/caption, route change và duplicate analytics khi PiP/restore? | Xác định phần kế thừa và khoảng trống kỹ thuật |
| OQ-10 | P2 | Có yêu cầu hỗ trợ hardware keyboard/Switch Control và mức Dynamic Type tối đa cụ thể cho release này không? | Chốt phạm vi accessibility QA |

## 8. Đề xuất thứ tự quyết định

1. Chốt **iOS tối thiểu** và device support matrix.
2. Chốt **orientation policy** cho inline/fullscreen.
3. Chốt **PiP scope và lifecycle**.
4. Chốt **surface Đọc thêm/Danh sách** trên iPhone.
5. Chốt **focus/scroll sau đổi View**.
6. Chốt state restoration chi tiết, Player contract và analytics.
7. Dựa trên các quyết định trên để chuyển open questions thành acceptance criteria triển khai và test case chính thức.

## 9. Kết luận

Baseline Detail VOD V1.3 đã mô tả phần lớn business rule dùng chung cho Mobile/Tablet, nhưng chưa đủ để triển khai và nghiệm thu nhất quán trên iPhone ở các tình huống safe area, Dynamic Island, fullscreen/orientation, PiP, lifecycle, gesture và accessibility. Năm quyết định P0 trong mục 7 cần được xác nhận trước khi hoàn thiện tài liệu handoff; các nội dung còn lại có thể tiếp tục kế thừa baseline và Player contract hiện hành.