# Gesture Video Player — Functional Requirements

> Project: FPTPlay
> Epic: Video Player
> Feature: Gesture Video Player
> Audience: Product, BA, Designer, FE, QA
> Status: Review draft — có các mục cần Product xác nhận
> Source: `Gesture_Video_Player.pdf`, bản đặc tả v0.2, các quyết định trao đổi sau v0.2 và Q&A QC ngày 06–13/11
> Writing style: Caveman Vietnam — ít chữ, dễ đọc, đúng ý, không low-level
> Last updated: 2026-12-11

---

## 1. Description

Gesture Video Player bổ sung thao tác chạm, vuốt, giữ và pinch trên **Full Player** để user điều khiển video nhanh hơn.

- Áp dụng chung cho: **VOD, Live Channel, Event, Timeshift (TS), Playlist**.
- Tua và tăng tốc chỉ hoạt động với loại nội dung được hỗ trợ; **Live Channel và Event không hỗ trợ tua hoặc tăng tốc**.
- Không ghi đè gesture hệ thống.
- Không làm custom volume hoặc brightness; dùng điều khiển hệ thống.
- Lần đầu mở Full Player đủ điều kiện, hệ thống hiển thị onboarding 4 bước để giới thiệu Zoom, di chuyển phụ đề, phát nhanh 2x và tua bằng double-tap.
- Bộ gesture playback chính áp dụng trên Full Player. Riêng gesture chuyển surface được mở rộng cho luồng Full Player → Mini View → Detail và Detail → Full Player.

---

## 2. Document History

| Version | Date | Updated By | Notes | Approved By |
|---|---|---|---|---|
| v0.2 | 2026-10-02 | Product / Dylan | Bản gần nhất trước các trao đổi về double-tap, khóa 2x và Fit / Fill / Zoom. | Pending |
| v0.3 | 2026-10-05 | Dylan | Bỏ cộng dồn double-tap; bổ sung long-press 2x, khóa tốc độ, Fit / Fill / Zoom; phân biệt rõ requirement đã chốt và đề xuất cần xác nhận. | Pending |
| v0.4 | 2026-10-05 | Dylan | Chốt release đồng thời iOS/Android; Live Channel không tua/tăng tốc; 2x chỉ hoạt động trong lúc long-press và thả về 1x; chốt zoom tối đa 8x. | Pending |
| v0.5 | 2026-10-05 | Dylan | Chốt Fit/Fill toggle, Custom Zoom, feedback zoom, điểm neo/phụ đề/reset, thứ tự ưu tiên gesture và nguyên tắc nhận diện swipe. | Pending |
| v0.6 | 2026-10-14 | Product / Dylan | Bổ sung onboarding cử chỉ lần đầu gồm 4 bước, trạng thái đã xem lưu theo lần cài đặt ứng dụng, use case/surface/analytics/QA; bổ sung vuốt lên để đưa phụ đề rời tới vị trí an toàn cao hơn. | Dang Duong |
| v0.7 | 2026-10-14 | Product / Dylan | Viết lại Business Rule và Use Case onboarding bằng ngôn ngữ dễ hiểu; dùng key cố định và bỏ cơ chế tự hiển thị lại theo version. | Dang Duong |
| v0.8 | 2026-11-13 | Product / BA | Bỏ control căn chỉnh Fit/Fill; bổ sung gesture Mini View vuốt xuống về Detail và Detail vuốt lên mở Full Player; sắp xếp lại nhóm UC chuyển surface. Không cập nhật logic danh sách kênh. | Dang Duong |
| v0.9 | 2026-12-11 | Product / BA | Đồng bộ Q&A QC: khóa toàn bộ gesture khi Lock Screen; Event không tua/2x; long-press 450 ms; onboarding chỉ cho VOD/TS/Playlist; bổ sung các Open Decision còn mâu thuẫn hoặc chưa có phản hồi chính thức. | Pending |

---

## 3. Overview

### 3.1 Goal

- User điều khiển Full Player nhanh bằng gesture quen thuộc.
- Giảm phụ thuộc vào control overlay cho các thao tác thường dùng.
- Giữ hành vi nhất quán giữa các loại nội dung, nhưng vẫn tuân theo quyền và khả năng phát của từng nội dung.
- Tránh xung đột giữa gesture video, gesture chuyển Mini View, đổi kênh và gesture hệ thống.

### 3.2 Platform scope

| Platform | Scope | Notes |
|---|---|---|
| iOS | In scope | Áp dụng trên Full Player cảm ứng; không ghi đè gesture hệ thống. |
| Android | In scope | Áp dụng trên Full Player cảm ứng; không ghi đè gesture hệ thống. |
| Web | Out of scope | Không thuộc bộ mobile touch gesture trong tài liệu này. |
| SmartTV / Box | Out of scope | Tiếp tục dùng remote/D-pad và control hiện tại. |

> **Đã chốt:** triển khai đồng thời trên iOS và Android.

### 3.3 Content scope

| Loại nội dung | Scope | Rule chính |
|---|---|---|
| VOD | In scope | Cho tua và long-press 2x nếu nội dung/player cho phép. |
| Live Channel | In scope | Cho vuốt ngang đổi kênh; **không hỗ trợ tua hoặc long-press 2x**. |
| Event | In scope | Không vuốt ngang đổi nội dung; **không hỗ trợ tua hoặc long-press 2x**, kể cả Event có setup timeshift. |
| Timeshift (TS) | In scope | Tua/2x trong vùng TS hợp lệ; biên tiến tới Live đang chờ Product chốt tại OD-002. |
| Playlist | In scope | Có control chuyển mục/tập tiếp theo; tua/2x phụ thuộc nội dung hiện tại. |

### 3.4 User scope

| User type | Scope | Notes |
|---|---|---|
| User đang xem Full Player | In scope | Actor chính. |
| User đang xem player trong Detail | In scope giới hạn | Chỉ áp dụng vuốt lên từ vùng Player để mở Full Player; các gesture playback khác không chạy tại Detail. |
| User đang ở Mini View | In scope giới hạn | Vuốt xuống để quay về màn hình Detail của nội dung hiện tại; các thao tác Mini View khác giữ theo hiện trạng. |

### 3.5 In scope

- Tap video để hiện/ẩn control.
- Double-tap trái/phải để tua độc lập 10 giây.
- Kéo progress bar để seek.
- Long-press để phát 2x tạm thời.
- Pinch để zoom tự do.
- Kéo một ngón để di chuyển vùng hình khi video lớn hơn Fit.
- Vuốt xuống từ Full Player sang Mini View.
- Vuốt xuống từ Mini View để quay về màn hình Detail của nội dung hiện tại.
- Vuốt lên từ vùng Player tại Detail để mở Full Player.
- Vuốt ngang đổi kênh chỉ trên Live Channel.
- Control chuyển tập/mục tiếp theo.
- Pinch để Zoom tùy chỉnh; không hiển thị control căn chỉnh Fit/Fill hoặc action “Về vừa khung”.
- Onboarding cử chỉ 4 bước trong lần đầu mở Full Player đủ điều kiện của VOD, Timeshift hoặc Playlist.
- Vuốt lên trên vùng video/player khi có phụ đề rời để đưa phụ đề tới vị trí an toàn cao hơn khi bị che khuất.

### 3.6 Out of scope

- Các gesture playback trên player trong Detail, ngoại trừ vuốt lên để mở Full Player.
- Custom volume gesture.
- Custom brightness gesture.
- Ghi đè gesture hệ thống.
- Vuốt ngang đổi Event.
- Tạo gesture riêng cho chuyển tập/mục tiếp theo.

---

## 4. Entry Points

| # | Entry Point | User action / System trigger | Surface | Expected result |
|---:|---|---|---|---|
| 1 | Full Player | User mở nội dung ở Full Player | Video area | Bộ gesture được bật theo loại nội dung và trạng thái player. |
| 2 | Video area | User tap, double-tap, long-press, pinch hoặc swipe | Full Player | Hệ thống thực hiện gesture hợp lệ có độ ưu tiên cao nhất. |
| 3 | Progress bar | User kéo thumb/progress bar | Full Player controls | Hệ thống seek tới mốc hợp lệ và hiện preview nếu có. |
| 4 | Mini View | User vuốt xuống | Mini View | Hệ thống quay về màn hình Detail của nội dung hiện tại, giữ playback state. |
| 5 | Player tại Detail | User vuốt lên | Detail | Hệ thống mở Full Player, giữ nội dung và playback state. |
| 6 | Next item control | User bấm tập/mục tiếp theo | Full Player controls | Hệ thống chuyển mục theo logic playlist hiện tại. |
| 7 | Full Player đủ điều kiện lần đầu | Người dùng mở Full Player khi chưa xem onboarding | Onboarding overlay | Hiển thị lần lượt 4 bước; chạm để chuyển bước; hoàn tất bước 4 thì đóng và lưu trạng thái đã xem trên thiết bị. |

---

## 5. Use Case Summary

| Use Case ID | Use Case | Primary Actor | Trigger | Outcome |
|---|---|---|---|---|
| GVP-UC-001 | Hiện hoặc ẩn player controls | User | Tap video | Control đổi trạng thái visible/hidden. |
| GVP-UC-002 | Tua bằng double-tap | User | Double-tap nửa trái/phải video | Nội dung lùi/tiến tối đa 10 giây trong vùng được phép. |
| GVP-UC-003 | Seek bằng progress bar | User | Kéo progress bar | Player phát từ mốc hợp lệ đã chọn. |
| GVP-UC-004 | Phát 2x tạm thời | User | Long-press video | Player phát 2x trong lúc giữ; thả tay trở về 1x. |
| GVP-UC-005 | Pinch để Zoom video | User | Pinch vùng video | Video zoom theo điểm tương tác trong giới hạn hợp lệ; không có control Fit/Fill. |
| GVP-UC-006 | Di chuyển vùng hình hoặc đưa phụ đề lên trên | User | Kéo một ngón khi video đang zoom hoặc vuốt lên khi có phụ đề rời | Hệ thống pan video hoặc đưa phụ đề tới vị trí an toàn cao hơn. |
| GVP-UC-007 | Chuyển Full Player sang Mini View | User | Vuốt xuống tại Full Player | Player chuyển Mini View, giữ nội dung, vị trí xem và play/pause. |
| GVP-UC-008 | Chuyển Mini View về Detail | User | Vuốt xuống tại Mini View | Hệ thống mở lại Detail của nội dung hiện tại và giữ playback state. |
| GVP-UC-009 | Mở Full Player từ Detail | User | Vuốt lên tại vùng Player trên Detail | Hệ thống mở Full Player và giữ nội dung/playback state. |
| GVP-UC-010 | Đổi Live Channel | User | Vuốt ngang tại Full Player | Player chuyển kênh theo logic danh sách kênh hiện hành. |
| GVP-UC-011 | Chuyển tập/mục tiếp theo | User | Bấm control next item | Playlist chuyển sang mục tiếp theo theo logic hiện tại. |
| GVP-UC-012 | Xem onboarding cử chỉ lần đầu | User | Lần đầu mở Full Player đủ điều kiện | User xem 4 bước; hệ thống lưu trạng thái đã xem trên thiết bị. |

---

## 6. Business Rules

### 6.1 Global gesture rules — Đã chốt

1. Gesture playback chỉ áp dụng trên **Full Player**. Gesture chuyển surface áp dụng thêm tại Mini View và Player trong Detail theo mục 6.7.
2. Tua và tăng tốc chỉ chạy với loại nội dung được hỗ trợ; **Live Channel và Event không hỗ trợ tua hoặc tăng tốc**.
3. Khi **Lock Screen** đang bật, chặn toàn bộ thao tác `SURF-01` đến `SURF-08`: tap control, double-tap tua, seek progress bar, long-press 2x, zoom, pan, chuyển Mini View và đổi Live Channel. Chỉ flow mở khóa hiện hành được nhận.
4. Không ghi đè gesture điều hướng hoặc gesture hệ thống.
5. Vùng Dynamic Island, status bar, system navigation và các vùng do OS sở hữu được OS xử lý; không thuộc gesture layer của Player.
6. Vùng control, progress bar và vùng gesture hệ thống không được coi là vùng gesture video tương ứng. Nếu thao tác bắt đầu trên button/control, ưu tiên flow của control đó.
7. Không custom volume và brightness; user dùng điều khiển hệ thống.
8. Khi một gesture đã được nhận, hệ thống không đồng thời thực hiện gesture có ý nghĩa khác trong cùng chuỗi chạm.
9. Tap video chỉ hiện/ẩn control khi chuỗi chạm không được nhận là double-tap, long-press, pinch hoặc swipe hợp lệ.
10. Nút tập/mục tiếp theo là control, không phải gesture mới.

### 6.2 Tap video — Đã chốt

1. Tap vào vùng video để hiện hoặc ẩn control.
2. Tap trên control, progress bar hoặc vùng hệ thống không làm toggle control video.
3. Khi hệ thống nhận double-tap, không đồng thời xử lý tap để hiện/ẩn control.

### 6.3 Double-tap tua 10 giây — Đã chốt

1. Chỉ áp dụng trên Full Player, với nội dung cho phép tua; **không áp dụng cho Live Channel hoặc Event**, kể cả Event có setup timeshift.
2. Nửa trái video dùng để tua lùi; nửa phải dùng để tua tiến.
3. Double-tap trái: lùi tối đa 10 giây.
4. Double-tap phải: tiến tối đa 10 giây.
5. Mỗi double-tap là một thao tác độc lập.
6. Muốn tua tiếp, user phải thực hiện double-tap mới.
7. Không có tap đơn nối chuỗi, không cộng dồn và không dùng ngưỡng 0,5 giây để nối chuỗi.
8. Hệ thống hiển thị hướng và số giây thực tế đã tua cho từng lần.
9. Nếu đích tua vượt vùng được phép, hệ thống dừng tại mốc đầu/cuối hợp lệ.
10. Nếu player đã ở giới hạn, hệ thống không tua thêm và không hiển thị như đã tua thành công.
11. Tua giữ nguyên trạng thái play/pause trước thao tác.
12. Double-tap tua chỉ được nhận khi user chạm trực tiếp vào vùng hình video. Nếu user chạm vào nút điều khiển, progress bar hoặc vùng điều hướng hệ thống, hệ thống xử lý theo chức năng của vùng đó và không thực hiện tua.

### 6.4 Seek bằng progress bar — Đã chốt một phần

1. User có thể **kéo thumb** trên progress bar để seek khi nội dung cho phép; **Live Channel và Event không hỗ trợ seek**.
2. Trong lúc kéo, hệ thống hiển thị thời gian đích.
3. Hiển thị thumbnail nếu nguồn/player hiện tại có thumbnail.
4. Mốc đích phải được giới hạn trong vùng seek hợp lệ.
5. Seek không tự thay đổi trạng thái play/pause nếu không có rule riêng của player.
6. Tap trực tiếp vào một vị trí trên progress bar để nhảy tới mốc đó đang mâu thuẫn giữa PTSP, iOS và Figma; không coi là requirement đã chốt, xem `OD-001`.

### 6.5 Long-press phát 2x tạm thời — Đã chốt

1. Long-press trực tiếp trên vùng hình video để phát 2x tạm thời.
2. Ngưỡng nhận diện long-press là **450 ms**.
3. Chỉ áp dụng với nội dung hỗ trợ tăng tốc; **không áp dụng cho Live Channel hoặc Event**, kể cả Event có setup timeshift.
4. Trong lúc user còn giữ tay, player tiếp tục phát 2x.
5. Khi user thả tay, player trở về tốc độ phát bình thường **1x**.
6. 2x chỉ duy trì trong lúc user giữ tay; không tiếp tục duy trì sau khi thả.
7. Khi player đang pause, long-press không kích hoạt 2x.
8. Nếu hệ thống ngắt chuỗi chạm, player dừng 2x và trở về 1x.
9. Nếu buffering xảy ra trong lúc user đang giữ, khi playback tiếp tục thì tốc độ tuân theo trạng thái giữ tay hiện tại; khi user đã thả tay thì phát 1x.
10. Feedback trong lúc giữ dùng nhãn **“Tốc độ 2x”** và tránh che phụ đề.
11. Phạm vi cụ thể và phân vùng trái/phải nhận long-press phải theo Figma; Q&A chưa cung cấp mô tả đủ để triển khai, xem `OD-003`.
12. Hành vi long-press khi đang Custom Zoom chưa được Product chốt rõ, xem `OD-004`.

### 6.6 Pinch Zoom và Pan — Đã chốt

1. Bỏ control căn chỉnh màn hình **Fit/Fill** và action **“Về vừa khung”** khỏi phạm vi triển khai.
2. Trạng thái mặc định khi mở nội dung là tỷ lệ hiển thị mặc định của Player.
3. User pinch trực tiếp trên vùng video để phóng to/thu nhỏ; không tạo nút Zoom riêng.
4. Zoom quanh điểm giữa hai ngón tay, giữ tỷ lệ gốc và không làm thay đổi thời điểm xem, tốc độ hoặc play/pause.
5. Mức zoom tối đa là **8x so với trạng thái mặc định**; khi đạt biên thì không scale thêm.
6. Khi video lớn hơn trạng thái mặc định, user kéo một ngón để pan; không để lộ vùng trống phía sau video.
7. Trong lúc pinch, hiển thị tạm `Zoom {n}x`; feedback biến mất sau khi kết thúc thao tác.
8. Khi video đang zoom, pan được ưu tiên hơn swipe đổi kênh hoặc chuyển Full Player sang Mini View.
9. Reset zoom về trạng thái mặc định khi đổi video/tập/kênh, chuyển surface giữa Full Player/Mini View/Detail hoặc xoay màn hình.
10. Player controls và phụ đề rời giữ trong safe area, không zoom/pan cùng vùng hình; phụ đề burn-in zoom/pan/crop cùng hình.

### 6.7 Gesture chuyển surface — Đã chốt

#### 6.7.1 Full Player → Mini View

1. Vuốt xuống từ Full Player để chuyển sang Mini View.
2. Giữ nội dung, vị trí xem và trạng thái play/pause.
3. Khi video đang zoom lớn hơn trạng thái mặc định, một ngón ưu tiên pan; không chuyển Mini View.
4. Không ghi đè gesture hệ thống.

#### 6.7.2 Mini View → Detail

1. Vuốt xuống trên Mini View để quay về màn hình Detail của nội dung hiện tại.
2. Detail hiển thị đúng nội dung đang phát; giữ vị trí xem và trạng thái play/pause.
3. Không yêu cầu căn chỉnh lại Player hoặc màn hình sau khi về Detail.
4. Nếu Detail không còn khả dụng, giữ Mini View và xử lý theo navigation/error flow hiện hành.

#### 6.7.3 Detail → Full Player

1. Vuốt lên bắt đầu trong vùng Player tại Detail để mở Full Player.
2. Giữ nội dung, vị trí xem và trạng thái play/pause.
3. Gesture không kích hoạt khi bắt đầu trên control, vùng scroll nội dung hoặc vùng gesture hệ thống.
4. Các gesture playback khác vẫn không áp dụng tại Detail.

### 6.8 Vuốt ngang đổi Live Channel — Đã chốt

1. Chỉ áp dụng cho **Live Channel**.
2. Không áp dụng cho Event.
3. Khi video lớn hơn Fit, kéo một ngón ưu tiên pan; không đổi kênh.
4. Khi trở về Fit, vuốt ngang đổi kênh hoạt động lại.
5. Việc xác định kênh trước/sau đi theo danh sách Live Channel hiện tại của player; không đi vào block Event/Chương trình nổi bật.
6. Nếu hướng vuốt không có kênh trước/sau hợp lệ, giữ kênh hiện tại và không hiển thị như đã đổi kênh. Rule wrap-around tại kênh đầu/cuối vẫn cần Product xác nhận tại `OD-006`.
7. Khi quay lại màn hình danh sách, rule chọn group nếu một kênh thuộc nhiều group chưa được chốt, xem `OD-007`.

### 6.9 Thứ tự ưu tiên gesture — Đã chốt

1. Vùng gesture hệ thống do OS sở hữu luôn xử lý theo nền tảng; ứng dụng không ghi đè.
2. Khi onboarding đang hiển thị, lớp hướng dẫn nằm trên control và progress bar. Chỉ chạm một lần mới chuyển bước; các thao tác khác không tác động đến video.
3. Khi onboarding không hiển thị, control và progress bar xử lý theo chức năng sở hữu; gesture video không được nhận tại các vùng này.
4. Pinch hai ngón → Zoom.
5. Vuốt dọc lên khi có phụ đề rời đang hiển thị → Đưa phụ đề tới vị trí an toàn cao hơn.
6. Một ngón khi video lớn hơn Fit và thao tác không được nhận là vuốt phụ đề → Pan vùng hình.
7. Long-press đã được nhận → Phát 2x tạm thời trong lúc giữ.
8. Double-tap trái/phải → Tua nếu nội dung không phải Live Channel hoặc Event và cho phép tua.
9. Swipe ngang/dọc tại trạng thái zoom mặc định trên Full Player → Đổi Live Channel hoặc chuyển Mini View.
10. Vuốt xuống tại Mini View → Về Detail; vuốt lên trong vùng Player tại Detail → Mở Full Player.
11. Tap → Hiện/ẩn control khi chuỗi chạm không được nhận là gesture khác.
12. Khi một gesture được nhận, khóa gesture đó đến hết chuỗi chạm; không đồng thời xử lý gesture khác.

### 6.10 Nhận diện swipe ngang/dọc — Đã chốt

1. Chỉ xét swipe khi thao tác bắt đầu trực tiếp trên vùng hình video, ngoài control, progress bar và vùng gesture hệ thống.
2. Trên Full Player, chỉ xét swipe đổi kênh hoặc chuyển Mini View khi video ở trạng thái zoom mặc định. Khi video đang zoom, một ngón được xử lý là pan, ngoại trừ vuốt dọc lên để đưa phụ đề rời tới vị trí an toàn cao hơn.
3. Trong lúc hướng thao tác chưa rõ, hệ thống tiếp tục theo dõi và chưa kích hoạt tap, đổi kênh hoặc chuyển Mini View.
4. Khi độ dịch chuyển ngang là hướng chủ đạo, hệ thống nhận swipe ngang:
   - Chỉ đổi kênh nếu nội dung là Live Channel.
   - Không đổi nội dung đối với Event, VOD, TS hoặc Playlist.
5. Khi độ dịch chuyển dọc xuống là hướng chủ đạo trên Full Player, hệ thống chuyển Mini View; trên Mini View, hệ thống quay về Detail.
6. Khi độ dịch chuyển dọc lên là hướng chủ đạo và có phụ đề rời đang hiển thị, hệ thống đưa phụ đề tới vị trí an toàn cao hơn; không chuyển Mini View và không pan video trong cùng chuỗi chạm.
7. Nếu không có phụ đề rời: vuốt lên trong vùng Player tại Detail mở Full Player; vuốt lên trên Full Player không kích hoạt hành vi playback khác.
8. Với thao tác chéo chưa thể hiện rõ hướng chủ đạo, hệ thống tiếp tục theo dõi; nếu kết thúc mà không đủ điều kiện nhận swipe thì không đổi kênh, chuyển Mini View hoặc di chuyển phụ đề.
9. Sau khi một hướng swipe được nhận, khóa trục đó đến hết chuỗi chạm để tránh đổi hành vi giữa chừng.
10. Ngưỡng bắt đầu di chuyển và vận tốc dùng gesture recognizer/touch slop phù hợp của từng nền tảng; không hard-code một giá trị pixel hoặc thời gian chung cho iOS và Android.
11. Dev có thể tinh chỉnh ngưỡng theo nền tảng nhưng không được làm thay đổi các rule về vùng bắt đầu, hướng chủ đạo, trạng thái zoom và thứ tự ưu tiên tại mục 6.9.

### 6.11 Onboarding hướng dẫn cử chỉ lần đầu — Đã chốt

1. Onboarding chỉ hiển thị trên **Full Player của iOS và Android** cho **VOD, Timeshift hoặc Playlist**; không hiển thị trên Live Channel hoặc Event.
2. Onboarding xuất hiện ở lần đầu người dùng mở VOD, Timeshift hoặc Playlist có hỗ trợ đầy đủ các cử chỉ được hướng dẫn. Nếu nội dung hiện tại không hỗ trợ, hệ thống chờ đến lần mở nội dung phù hợp tiếp theo.
3. Onboarding gồm **4 bước** theo đúng thứ tự tại `SURF-002`.
4. Người dùng **chạm một lần** để chuyển sang bước tiếp theo. Chạm ở bước cuối sẽ đóng onboarding.
5. Trong lúc onboarding hiển thị, double-tap, chạm giữ, thu phóng hoặc vuốt sẽ không tác động đến video và không làm chuyển bước.
6. Sau khi hoàn tất bước cuối, hệ thống lưu `gesture_player_onboarding_seen = true` trên thiết bị.
7. Nếu người dùng thoát Player, ứng dụng bị đóng hoặc video gặp lỗi trước khi hoàn tất, hệ thống không lưu trạng thái. Lần sau onboarding bắt đầu lại từ bước đầu.
8. Trạng thái đã xem được lưu theo lần cài đặt ứng dụng. Đổi profile hoặc đăng xuất không làm onboarding hiển thị lại; cài lại ứng dụng hoặc xóa dữ liệu ứng dụng sẽ hiển thị lại.
9. Nếu không lưu được trạng thái, người dùng vẫn xem video bình thường và onboarding không được hiển thị lặp trong cùng phiên xem.
10. Không giới hạn số lần onboarding hiển thị lại nếu các lần trước chưa hoàn tất.
11. Nếu app chuyển background hoặc thiết bị tắt màn hình nhưng Full Player chưa bị đóng, khi quay lại giữ onboarding ở bước đang hiển thị.
12. Nếu xoay thiết bị làm thoát Full Player, coi là gián đoạn: không lưu completed; lần đủ điều kiện sau bắt đầu lại từ bước 1.
13. Text onboarding được hard-code phía client theo nội dung tại `SURF-002`.
14. Mỗi bước hiển thị tiến trình từ `1/4` đến `4/4`, hỗ trợ trình đọc màn hình và sử dụng đúng nội dung Product đã chốt tại `SURF-002`.
15. Cách hiển thị lỗi luồng/mất mạng trong lúc onboarding đang mở chưa được chốt, xem `OD-008`.

---

## 7. Functional Requirements

### GVP-US-001 — User điều khiển playback bằng tap và double-tap

- User muốn hiện/ẩn control mà không rời màn hình xem.
- User muốn tua nhanh 10 giây bằng double-tap.
- Mỗi double-tap phải độc lập và phản ánh đúng số giây thực tế.

#### GVP-UC-001 — Tap để hiện/ẩn control

**Activity Flows:**

```mermaid
flowchart LR
 Start([" "]) --> A["User tap vùng video"]
 A --> B{"Chuỗi chạm có trở thành gesture khác?"}
 B -- Không --> C["Toggle player controls"]
 C --> End1([" "])
 B -- Có --> D["Không toggle controls"]
 D --> End2([" "])
```

| Field | Details |
|---|---|
| Actor | User, hệ thống |
| Triggers | User tap vùng video trên Full Player. |
| Pre-condition | Tap không nằm trên control, progress bar hoặc vùng gesture hệ thống. |
| Basic Path | 1. User tap video.<br>2. Hệ thống xác định đây là tap đơn.<br>3. Hệ thống hiện hoặc ẩn control. |
| Post-condition | Playback không đổi vị trí, tốc độ hoặc play/pause. |
| Alternative Path | Nếu chuỗi chạm trở thành double-tap, long-press, pinch hoặc swipe, hệ thống xử lý gesture tương ứng. |
| Exception Handling | Nếu thao tác nằm trong vùng hệ thống/control, hệ thống không toggle control video. |

#### GVP-UC-002 — Double-tap để tua 10 giây

**Activity Flows:**

```mermaid
flowchart LR
 Start([" "]) --> A["User double-tap nửa trái/phải"]
 A --> B{"Nội dung cho phép tua?"}
 B -- Không --> C["Giữ playback hiện tại"]
 B -- Có --> D["Tính mốc tua tối đa 10 giây"]
 D --> E{"Đã ở giới hạn?"}
 E -- Có --> F["Không báo tua thành công"]
 E -- Không --> G["Seek và hiện hướng + số giây thực tế"]
 C --> End1([" "])
 F --> End2([" "])
 G --> End3([" "])
```

| Field | Details |
|---|---|
| Actor | User, hệ thống |
| Triggers | User double-tap nửa trái hoặc nửa phải video. |
| Pre-condition | Full Player; nội dung cho phép tua; không phải Live Channel hoặc Event; user double-tap trực tiếp vào vùng hình video. |
| Basic Path | 1. Hệ thống nhận một double-tap độc lập.<br>2. Xác định hướng tua.<br>3. Tính mốc hợp lệ tối đa 10 giây.<br>4. Seek và hiện feedback của lần đó. |
| Post-condition | Player giữ play/pause trước thao tác; vị trí xem thay đổi trong vùng hợp lệ. |
| Alternative Path | Nếu còn ít hơn 10 giây tới biên, chỉ tua số giây thực tế còn lại. |
| Exception Handling | Nếu đã ở biên hoặc không được tua, không hiển thị như đã tua thành công. |

### GVP-US-002 — User seek bằng progress bar

#### GVP-UC-003 — Kéo progress bar tới mốc xem mới

**Activity Flows:**

```mermaid
flowchart LR
 Start([" "]) --> A["User kéo progress bar"]
 A --> B["Hiện thời gian đích và thumbnail nếu có"]
 B --> C["Giới hạn mốc trong vùng seek hợp lệ"]
 C --> D["User thả tay"]
 D --> E["Phát từ mốc đã chọn"]
 E --> End([" "])
```

| Field | Details |
|---|---|
| Actor | User, hệ thống |
| Triggers | User kéo progress bar. |
| Pre-condition | Nội dung/player cho phép seek; không phải Live Channel hoặc Event. |
| Basic Path | 1. User kéo thumb.<br>2. Hệ thống hiện thời gian đích và thumbnail nếu có.<br>3. Hệ thống giới hạn mốc hợp lệ.<br>4. User thả tay.<br>5. Player seek. |
| Open Decision | Tap-jump trên progress bar chưa được coi là luồng chính cho tới khi `OD-001` được chốt. |
| Post-condition | Player ở mốc mới; play/pause giữ theo trạng thái trước thao tác. |
| Alternative Path | Nếu không có thumbnail, chỉ hiện thời gian đích. |
| Exception Handling | Nếu mốc nằm ngoài vùng cho phép, hệ thống chặn tại biên hợp lệ. |

### GVP-US-003 — User phát nhanh 2x

#### GVP-UC-004 — Long-press để phát 2x tạm thời

**Activity Flows:**

```mermaid
flowchart LR
 Start([" "]) --> A["User long-press video"]
 A --> B{"Nội dung hỗ trợ 2x?"}
 B -- Không --> C["Giữ tốc độ hiện tại"]
 B -- Có --> D["Phát 2x trong lúc giữ"]
 D --> E["User thả tay"]
 E --> F["Trở về 1x"]
 C --> End1([" "])
 F --> End2([" "])
```

| Field | Details |
|---|---|
| Actor | User, hệ thống |
| Triggers | User long-press vùng video. |
| Pre-condition | Full Player; player đang phát; nội dung hỗ trợ 2x; không phải Live Channel hoặc Event. |
| Basic Path | 1. User giữ tại vùng long-press hợp lệ đủ 450 ms.<br>2. Hệ thống phát 2x trong lúc user giữ tay.<br>3. User thả tay.<br>4. Hệ thống trở về 1x. |
| Post-condition | Playback tiếp tục ở tốc độ bình thường 1x. |
| Alternative Path | Nếu nội dung không hỗ trợ 2x hoặc là Live Channel/Event, hệ thống giữ tốc độ hiện tại và không hiện feedback 2x. |
| Exception Handling | Nếu chuỗi chạm bị hệ thống ngắt, hủy 2x và trở về 1x. |

### GVP-US-004 — User thay đổi vùng hiển thị video

#### GVP-UC-005 — Pinch để Zoom video

**Activity Flows:**

```mermaid
flowchart LR
 Start([" "]) --> A["User pinch vùng video"]
 A --> B["Zoom quanh điểm tương tác"]
 B --> C{"Đạt biên zoom?"}
 C -- Chưa --> D["Giữ mức zoom khi thả"]
 C -- Rồi --> E["Giữ tại biên hợp lệ"]
 D --> End1([" "])
 E --> End2([" "])
```

| Field | Details |
|---|---|
| Actor | User, hệ thống |
| Triggers | User pinch trực tiếp trên vùng video Full Player. |
| Pre-condition | Full Player; thao tác không thuộc vùng gesture hệ thống. |
| Basic Path | 1. User pinch.<br>2. Hệ thống zoom quanh điểm tương tác và giữ tỷ lệ gốc.<br>3. Giới hạn zoom từ trạng thái mặc định đến 8x.<br>4. Hiển thị tạm `Zoom {n}x`.<br>5. Thả tay và giữ mức zoom hợp lệ. |
| Post-condition | Video giữ mức zoom đã chọn; playback không đổi. |
| Alternative Path | Không có control Fit/Fill hoặc “Về vừa khung”. |
| Exception Handling | Tại biên zoom, giữ mức hợp lệ và không scale thêm. |

#### GVP-UC-006 — Pan vùng hình hoặc đưa phụ đề lên trên

**Activity Flows:**

```mermaid
flowchart LR
 Start([" "]) --> A["User kéo/vuốt một ngón"]
 A --> B{"Vuốt lên và có phụ đề rời?"}
 B -- Có --> C["Đưa phụ đề tới vị trí an toàn cao hơn"]
 B -- Không --> D{"Video lớn hơn Fit?"}
 D -- Có --> E["Pan vùng hình trong biên hợp lệ"]
 D -- Không --> F["Xử lý swipe/tap theo rule khác"]
 C --> End1([" "])
 E --> End2([" "])
 F --> End3([" "])
```

| Field | Details |
|---|---|
| Actor | User, hệ thống |
| Triggers | User kéo một ngón khi video lớn hơn Fit; hoặc vuốt lên khi có phụ đề rời đang hiển thị. |
| Pre-condition | Full Player; thao tác bắt đầu ngoài control/progress bar/vùng gesture hệ thống. Pan yêu cầu video lớn hơn Fit; di chuyển phụ đề yêu cầu phụ đề rời đang hiển thị. |
| Basic Path | 1. Hệ thống xác định hướng và ngữ cảnh thao tác.<br>2. Nếu là vuốt lên và có phụ đề rời, đưa phụ đề tới vị trí an toàn cao hơn; không pan video.<br>3. Nếu không phải thao tác phụ đề và video lớn hơn Fit, pan vùng hình.<br>4. Chặn video/phụ đề tại biên an toàn tương ứng. |
| Post-condition | Chỉ một đối tượng thay đổi trong chuỗi chạm: vùng nhìn video hoặc vị trí phụ đề; playback không đổi. |
| Alternative Path | Khi video ở Fit và không có phụ đề rời, hệ thống xét swipe/tap theo các rule khác; không tự di chuyển phụ đề burn-in. |
| Exception Handling | Không để lộ vùng trống phía sau video; phụ đề không vượt safe area hoặc che control quan trọng. |

### GVP-US-005 — User chuyển surface hoặc nội dung

#### GVP-UC-007 — Vuốt xuống chuyển Full Player sang Mini View

```mermaid
flowchart LR
 Start([" "]) --> A["Vuốt xuống tại Full Player"]
 A --> B{"Video đang zoom?"}
 B -- Có --> C["Pan, không chuyển surface"]
 B -- Không --> D["Chuyển Mini View"]
 D --> E["Giữ nội dung và playback state"]
```

| Field | Details |
|---|---|
| Actor | User, hệ thống |
| Triggers | Vuốt xuống trên Full Player. |
| Pre-condition | Không bị gesture hệ thống chiếm; video ở trạng thái zoom mặc định. |
| Basic Path | Chuyển sang Mini View và giữ nội dung, vị trí xem, play/pause. |
| Post-condition | Player ở Mini View. |
| Exception Handling | Khi video đang zoom, xử lý thành pan. |

#### GVP-UC-008 — Vuốt xuống từ Mini View về Detail

```mermaid
flowchart LR
 Start([" "]) --> A["Vuốt xuống tại Mini View"]
 A --> B["Mở Detail nội dung hiện tại"]
 B --> C["Giữ playback state"]
```

| Field | Details |
|---|---|
| Actor | User, hệ thống |
| Triggers | Vuốt xuống trên Mini View. |
| Pre-condition | Mini View đang phát nội dung có Detail hợp lệ. |
| Basic Path | Hệ thống đóng Mini View overlay và hiển thị Detail của nội dung hiện tại; giữ vị trí xem và play/pause. |
| Post-condition | User ở Detail, Player tiếp tục nội dung hiện tại. |
| Alternative Path | Không thực hiện căn chỉnh màn hình/Player bổ sung. |
| Exception Handling | Detail không khả dụng thì giữ Mini View và dùng error/navigation flow hiện hành. |

#### GVP-UC-009 — Vuốt lên từ Detail mở Full Player

```mermaid
flowchart LR
 Start([" "]) --> A["Vuốt lên trong vùng Player tại Detail"]
 A --> B{"Bắt đầu trên vùng hợp lệ?"}
 B -- Không --> C["Giữ Detail"]
 B -- Có --> D["Mở Full Player"]
 D --> E["Giữ nội dung và playback state"]
```

| Field | Details |
|---|---|
| Actor | User, hệ thống |
| Triggers | Vuốt lên trong vùng Player tại Detail. |
| Pre-condition | Detail có Player; thao tác không bắt đầu trên control, vùng scroll nội dung hoặc gesture hệ thống. |
| Basic Path | Mở Full Player và giữ nội dung, vị trí xem, play/pause. |
| Post-condition | User ở Full Player. |
| Alternative Path | Vuốt lên ngoài vùng Player tiếp tục xử lý scroll Detail. |
| Exception Handling | Full Player không mở được thì giữ Detail và xử lý lỗi hiện hành. |

#### GVP-UC-010 — Vuốt ngang đổi Live Channel

**Activity Flows:**

```mermaid
flowchart LR
 Start([" "]) --> A["User vuốt ngang tại Fit"]
 A --> B{"Nội dung là Live Channel?"}
 B -- Không --> C["Không đổi nội dung"]
 B -- Có --> D["Xác định kênh theo hướng vuốt"]
 D --> E["Chuyển Live Channel"]
 C --> End1([" "])
 E --> End2([" "])
```

| Field | Details |
|---|---|
| Actor | User, hệ thống |
| Triggers | User vuốt ngang trên Full Player. |
| Pre-condition | Nội dung là Live Channel; video đang ở Fit; không xung đột gesture hệ thống. |
| Basic Path | 1. User vuốt ngang.<br>2. Hệ thống xác định hướng.<br>3. Chuyển kênh trước/sau theo danh sách hiện tại. |
| Post-condition | Player phát Live Channel mới. |
| Alternative Path | Event và loại nội dung khác không đổi nội dung bằng gesture này. |
| Exception Handling | Khi video lớn hơn Fit, thao tác được dùng để pan và không đổi kênh. |

#### GVP-UC-011 — Bấm control chuyển tập/mục tiếp theo

**Activity Flows:**

```mermaid
flowchart LR
 Start([" "]) --> A["User bấm Next item"]
 A --> B{"Có mục tiếp theo hợp lệ?"}
 B -- Có --> C["Chuyển mục theo playlist hiện tại"]
 B -- Không --> D["Giữ nội dung hiện tại / ẩn control"]
 C --> End1([" "])
 D --> End2([" "])
```

| Field | Details |
|---|---|
| Actor | User, hệ thống |
| Triggers | User bấm nút tập/mục tiếp theo. |
| Pre-condition | Playlist/nội dung có mục tiếp theo hợp lệ. |
| Basic Path | 1. User bấm control.<br>2. Hệ thống chuyển mục theo logic hiện tại. |
| Post-condition | Player phát mục mới. |
| Alternative Path | Nếu không có mục tiếp theo, không tạo gesture thay thế. |
| Exception Handling | Hành vi unavailable/disabled đi theo control hiện tại. |

### GVP-US-006 — User làm quen với bộ cử chỉ lần đầu

- Người dùng được hướng dẫn các cử chỉ chính khi lần đầu sử dụng Full Player.
- Onboarding chỉ hiển thị một lần sau khi cài ứng dụng và không làm ảnh hưởng đến video đang phát.

#### GVP-UC-012 — Xem onboarding cử chỉ lần đầu

**Activity Flows:**

```mermaid
flowchart LR
 Start([" "]) --> A["Người dùng mở Full Player"]
 A --> B{"Đã xem onboarding?"}
 B -- "Đã xem" --> C["Mở Player bình thường"]
 B -- "Chưa xem" --> D["Hiển thị bước 1/4"]
 D --> E["Người dùng chạm để chuyển bước"]
 E --> F{"Đã tới bước 4/4?"}
 F -- Chưa --> E
 F -- Rồi --> G["Người dùng chạm để hoàn tất"]
 G --> H["Đóng onboarding và lưu trạng thái đã xem"]
 C --> End1([" "])
 H --> End2([" "])
```

| Trường | Nội dung |
|---|---|
| Người thực hiện | Người dùng, hệ thống |
| Kích hoạt | Người dùng mở Full Player khi chưa xem onboarding. |
| Điều kiện trước | Thiết bị là iOS hoặc Android; nội dung đang mở hỗ trợ các cử chỉ được hướng dẫn. |
| Luồng chính | 1. Hệ thống hiển thị bước `1/4`.<br>2. Người dùng chạm một lần để lần lượt chuyển qua các bước `2/4`, `3/4` và `4/4`.<br>3. Trong lúc onboarding hiển thị, các thao tác khác không tác động đến video và không làm chuyển bước.<br>4. Người dùng chạm tại bước cuối.<br>5. Hệ thống đóng onboarding và lưu trạng thái đã xem. |
| Kết quả | Onboarding không hiển thị lại sau khi đã hoàn tất, kể cả khi người dùng đổi profile hoặc đăng xuất. |
| Trường hợp khác | Nếu nội dung hiện tại không hỗ trợ đầy đủ các cử chỉ, hệ thống chưa hiển thị onboarding và chờ lần mở nội dung phù hợp tiếp theo. |
| Gián đoạn | Nếu người dùng thoát Player, đóng ứng dụng hoặc video gặp lỗi trước khi hoàn tất, hệ thống không lưu trạng thái. Lần sau onboarding bắt đầu lại từ bước đầu. |
| Lỗi lưu trạng thái | Không làm gián đoạn việc xem video và không hiển thị lại onboarding trong cùng phiên xem. |

---

## 8. Screen Element Specification

### 8.1 Figma / Design Reference

| Item | Link / Note |
|---|---|
| Final Figma | TBD — Designer cập nhật sau khi chốt interaction. |
| Source document | `Gesture_Video_Player.pdf` — Library ID `libfile_aa2d4615b4188191b2ddcdfeb830ccf7`. |
| Previous spec | `Gesture-Video-Player-Spec.md` v0.2 — Library ID `libfile_5acb673767ac81918a65bcea69db54c1`. |
| Wireframe | Chưa dựng trong repo; Designer dựng từ SURF-001 và các interaction đã chốt. |

### 8.2 Information Architecture

```text
Full Player
├── First-time gesture onboarding overlay
│   ├── Step 1/4 — Zoom + subtitle position
│   ├── Step 2/4 — Long-press 2x
│   ├── Step 3/4 — Double-tap forward
│   └── Step 4/4 — Double-tap backward
├── Video viewport
│   ├── Tap / Double-tap zones
│   ├── Long-press 2x feedback
│   ├── Pinch Zoom / Pan
│   └── Swipe Full → Mini / Live Channel switch
├── Player controls overlay
│   ├── Progress bar
│   └── Next item control
└── System-owned areas
    ├── System navigation gestures
    ├── System volume
    └── System brightness
```

### 8.3 Surface Details by Surface

#### SURF-001 — Full Player Gesture Layer

**Surface details:**

| Field | Details |
|---|---|
| Surface / Location | Full Player — video viewport và controls overlay. |
| Platform | iOS, Android. |
| When shown | Khi user mở VOD, Live Channel, Event, TS hoặc Playlist ở Full Player. |
| Related UC / Flow | GVP-UC-001 đến GVP-UC-011. Onboarding được đặc tả riêng tại SURF-002 / GVP-UC-012. |
| Placement notes | Gesture video không chiếm control, progress bar hoặc vùng gesture hệ thống. |

**Sketching wireframe / Text-Based Wireframing:**

```text
Full Player
┌──────────────────────────────────────────────────┐
│         [Long-press / Zoom feedback]             │
│                                                  │
│   Double-tap ←        VIDEO        → Double-tap  │
│                                                  │
│        Pinch Zoom / one-finger Pan               │
│        Swipe up → subtitle safe position         │
│                                                  │
│                  [↙ Vuốt xuống]                  │
│                                                  │
│                    [Next item]                   │
│ ───────────── Progress bar ─────────────         │
└──────────────────────────────────────────────────┘

System gesture areas nằm ngoài vùng gesture video ưu tiên.
```

**Surface elements:**

| # | Element | States | Format / Copy | Rules / Notes |
|---:|---|---|---|---|
| 1 | Tap gesture layer | enabled, blocked | Không có copy | Toggle control khi không bị gesture khác nhận. |
| 2 | Double-tap feedback | backward, forward, boundary, unavailable | Hướng + số giây thực tế | Mỗi lần độc lập; không cộng dồn; không áp dụng Live Channel/Event. |
| 3 | Progress preview | dragging, unavailable | Thời gian đích; thumbnail nếu có | Không áp dụng seek trên Live Channel/Event; tap-jump chờ `OD-001`; không bịa thumbnail khi nguồn không hỗ trợ. |
| 4 | Long-press 2x label | visible while pressing, hidden | `Tốc độ 2x` | Kích hoạt sau 450 ms tại vùng hợp lệ; chỉ hiện trong lúc giữ; không che phụ đề; không áp dụng Live Channel/Event. |
| 5 | Zoom feedback | pinching, hidden | `Zoom {n}x` | Hiện tạm trong lúc pinch; ẩn sau khi kết thúc thao tác. Không có control Fit/Fill hoặc reset riêng. |
| 8 | Next item control | visible, disabled, hidden | Theo control hiện tại | Không tạo gesture mới. |
| 9 | Subtitle position gesture | available, unavailable, at_top_boundary | Không có copy bắt buộc | Vuốt lên đưa phụ đề rời tới vị trí an toàn cao hơn; không áp dụng cho phụ đề burn-in. |

**Surface behavior notes:**

- **Zoom mặc định:** có thể đổi Live Channel và chuyển Mini View.
- **Custom Zoom:** một ngón pan; chặn swipe đổi kênh và Mini View.
- **Pinching:** ưu tiên scale; không xử lý gesture khác trong cùng chuỗi chạm.
- **Subtitle swipe active:** chỉ di chuyển phụ đề rời; không pan video hoặc chuyển Mini View trong cùng chuỗi chạm.
- **Long-press active:** player phát 2x trong lúc user giữ tay; thả tay trở về 1x.

**Surface-specific notes:**

- Không thêm custom volume/brightness layer.
- Không ghi đè vùng điều hướng hệ thống.
- Phụ đề rời giữ nguyên kích thước trong safe area và có thể được vuốt lên tới vị trí an toàn cao hơn; phụ đề burn-in zoom/pan/crop cùng hình như mục 6.6.4.

#### SURF-002 — Onboarding cử chỉ lần đầu

**Surface details:**

| Field | Details |
|---|---|
| Surface / Location | Overlay phía trên Full Player. |
| Platform | iOS, Android. |
| When shown | Lần đầu mở Full Player đủ điều kiện khi chưa lưu trạng thái đã xem onboarding. |
| Related UC / Flow | GVP-UC-012. |
| Placement notes | Mỗi bước làm nổi bật đúng vùng/cử chỉ cần giới thiệu. Lớp hướng dẫn nằm trên control và progress bar; thao tác trên hướng dẫn không truyền xuống Player. Nội dung không được che phần mô tả hoặc chỉ báo bước. |

**Sketching wireframe / Text-Based Wireframing:**

```text
Gesture Onboarding — Step {n}/4
┌──────────────────────────────────────────────────┐
│                   Video Surface                  │
│                                                  │
│             [Minh họa cử chỉ hiện tại]           │
│                                                  │
│  [Tiêu đề bước]                                  │
│  [Nội dung Product chốt]                         │
│                                                  │
│                         Chạm để tiếp tục   {n}/4 │
└──────────────────────────────────────────────────┘
```

**Onboarding steps and exact copy:**

| Bước | Tiêu đề | Nội dung hiển thị | Chuyển bước |
|---:|---|---|---|
| 1/4 | **Thu phóng và di chuyển vùng hình** | `Chụm/mở 2 ngón tay để phóng to/thu nhỏ video`<br><br>`Nếu phụ đề bị che khuất, dùng một ngón tay để vuốt màn hình lên trên` | Tap overlay → bước 2/4. |
| 2/4 | **Phát nhanh 2x** | `Chạm giữ ở bất kỳ vị trí nào để xem ở tốc độ 2x` | Tap overlay → bước 3/4. Minh họa vùng hợp lệ nằm trong vùng hình video, ngoài control/progress bar/vùng hệ thống. |
| 3/4 | **Tua tiến** | `Nhấp đúp vào vị trí này để tua tới 10 giây` | Tap overlay → bước 4/4. |
| 4/4 | **Tua lùi** | `Nhấp đúp vào vị trí này để tua ngược 10 giây` | Chạm vào lớp hướng dẫn → đóng và lưu trạng thái đã xem. |

**Surface elements:**

| # | Element | States | Format / Copy | Rules / Notes |
|---:|---|---|---|---|
| 1 | Onboarding overlay | step_1, step_2, step_3, step_4, hidden | Theo bảng nội dung đã chốt | Nằm trên control/progress bar. Chỉ chạm một lần để chuyển bước; các thao tác khác không làm chuyển bước hoặc tác động đến video. |
| 2 | Gesture illustration | zoom/subtitle, long-press, forward, backward | Animation hoặc hình tĩnh | Chỉ minh họa; text luôn phải có. Tuân theo Reduce Motion của hệ thống. |
| 3 | Step indicator | 1/4–4/4 | `{n}/4` | Screen reader đọc được bước hiện tại và tổng số bước. |
| 4 | Continue interaction | enabled | `Chạm để tiếp tục` | Tap ở bước 1–3 chuyển bước; bước 4 hoàn tất onboarding. |

**Surface behavior notes:**

- Onboarding không pause hoặc thay đổi vị trí/tốc độ playback chỉ vì được hiển thị.
- Chỉ tap đơn trên overlay mới chuyển bước; double-tap, long-press, pinch và swipe không chuyển bước, không toggle controls và không chạy gesture thật.
- Đóng Player trước khi hoàn tất: không lưu completed; lần đủ điều kiện tiếp theo bắt đầu lại từ bước 1.
- Hoàn tất bước 4: đóng lớp hướng dẫn rồi lưu `gesture_player_onboarding_seen = true`; những lần mở sau không hiển thị lại.
- Đổi profile hoặc đăng xuất không làm onboarding hiển thị lại. Cài lại ứng dụng hoặc xóa dữ liệu ứng dụng sẽ hiển thị lại.

**Surface-specific notes:**

- VoiceOver/TalkBack phải đọc tiêu đề, nội dung và chỉ báo bước; focus không thoát xuống player khi overlay đang hiển thị.
- Không chỉ dùng vị trí trái/phải hoặc animation để truyền đạt hướng tua; luôn giữ exact text tương ứng.

---

## 9. Error Handling & User-Facing Messages

| Case | User-facing message / Feedback | Behavior |
|---|---|---|
| Double-tap khi đã ở biên seek | Không hiển thị như tua thành công | Giữ vị trí hiện tại. |
| Double-tap vượt biên | Hiện số giây thực tế đã tua | Dừng ở mốc đầu/cuối hợp lệ. |
| Live Channel, Event hoặc nội dung không cho tua | Không hiện feedback thành công | Giữ playback hiện tại; không thực hiện double-tap seek hoặc progress-bar seek. |
| Long-press trên Live Channel, Event hoặc nội dung không hỗ trợ 2x | Không hiển thị `Tốc độ 2x` | Giữ tốc độ hiện tại. |
| Thao tác gesture khi Lock Screen đang bật | Không hiện feedback gesture thành công | Chặn `SURF-01` đến `SURF-08`; chỉ nhận flow mở khóa hiện hành. |
| Long-press bị hệ thống ngắt | Không cần báo lỗi | Hủy 2x và trở về 1x. |
| Zoom đạt mức tối đa | Feedback trực quan tại biên; copy không bắt buộc | Giữ mức 8x, không scale thêm. |
| Pan tới biên | Không cần báo lỗi | Chặn tại biên; không để lộ vùng trống. |
| Vuốt phụ đề đã tới biên an toàn trên | Không cần báo lỗi | Giữ phụ đề tại biên; không pan video hoặc kích hoạt hành vi khác. |
| Vuốt lên khi chỉ có phụ đề burn-in hoặc không có phụ đề | Không hiện feedback di chuyển phụ đề | Không di chuyển phụ đề; xử lý thao tác theo gesture rule hợp lệ khác nếu có. |
| Swipe ngang trên Event | Không báo đổi kênh | Không đổi nội dung. |
| Swipe khi video lớn hơn Fit | Không báo đổi kênh/Mini View | Xử lý thành pan nếu hợp lệ. |
| Next item không khả dụng | Theo control hiện tại | Ẩn hoặc disable control; không tạo gesture thay thế. |
| Mở Full Player không đủ điều kiện onboarding | Không hiển thị onboarding | Trì hoãn đến lần mở Full Player hỗ trợ đủ Zoom, 2x và tua hai hướng. |
| Rời Player hoặc app bị đóng giữa onboarding | Không báo lỗi | Không lưu completed; lần đủ điều kiện sau bắt đầu lại từ bước 1. |
| Lưu onboarding flag thất bại | Không chặn playback | Không hiển thị lặp trong cùng session; log lỗi và thử lại ở phiên đủ điều kiện sau. |
| Tap đơn trên onboarding overlay | Hiện bước kế tiếp hoặc đóng ở bước 4 | Chỉ tap đơn chuyển bước; không truyền thao tác xuống player. |
| Double-tap/chạm giữ/thu phóng/vuốt trên onboarding | Không có phản hồi playback | Không chuyển bước và không tác động đến Player. |

---

## 10. Analytics & Logging

| Event | Trigger | Thuộc tính tối thiểu |
|---|---|---|
| `gesture_onboarding_impression` | Hiển thị bước 1/4 | `platform`, `content_type` |
| `gesture_onboarding_step_view` | Mỗi bước được hiển thị | `step`, `platform`, `content_type` |
| `gesture_onboarding_completed` | Người dùng chạm hoàn tất bước 4 | `platform`, `content_type` |
| `gesture_onboarding_interrupted` | Người dùng rời Player, ứng dụng đóng hoặc video lỗi trước khi hoàn tất | `step`, `reason`, `platform`, `content_type` |
| `gesture_subtitle_position` | User vuốt lên để điều chỉnh phụ đề rời | `content_type`, `subtitle_type`, `display_mode`, `outcome` (`moved`, `top_boundary`, `unavailable`) |

- Analytics không gửi giá trị lưu local hoặc dữ liệu nhạy cảm chỉ để quản lý onboarding.
- Impression của cùng bước không được ghi lặp do render lại trong cùng lần hiển thị.
- Lỗi lưu trạng thái đã xem được ghi log phục vụ chẩn đoán nhưng không làm gián đoạn playback.
- Không ghi `gesture_subtitle_position` thành công cho phụ đề burn-in hoặc khi không có phụ đề; dùng outcome `unavailable` nếu Product cần đo thao tác không khả dụng.

---

## 11. References

| Item | Link / Note |
|---|---|
| Apple — Create a great video playback experience | <https://developer.apple.com/videos/play/wwdc2022/10147/> — tham khảo Fit/Fill và pinch phủ kín màn hình; không dùng làm nguồn cho giới hạn 8x. |
| Apple — Gestures | <https://developer.apple.com/design/human-interface-guidelines/gestures> — custom gesture cần dễ khám phá và có cách thao tác thay thế. |
| Android — Drag and scale | <https://developer.android.com/develop/ui/views/touch-and-input/gestures/scale> — hướng dẫn triển khai pinch/scale; thông số code mẫu không phải chuẩn UX video. |
| Android — Media3 1.11 | <https://developer.android.com/blog/posts/media3-1-11-whats-new> — tham khảo long-press phát nhanh; sản phẩm chỉ giữ hành vi 2x tạm thời. |
| Android — Audio output | <https://developer.android.com/media/platform/output> — media volume dùng điều khiển hệ thống. |

### 11.1 Source interpretation rules

- Mức zoom tối đa `8x` là quyết định sản phẩm để align trải nghiệm tham chiếu YouTube; không gọi là chuẩn Apple hoặc Android.
- Không dùng code sample của nền tảng làm quyết định UX mặc định.
- Các nguồn Apple/Android được dùng để tham khảo gesture và playback behavior, không phải để chứng minh giới hạn 8x.

---

## 12. Open Decisions & Handoff Checklist

### 12.1 Open Decisions từ Q&A QC

Các mục dưới đây **chưa phải requirement cuối** cho tới khi owner tương ứng xác nhận:

| ID | Chủ đề | Hiện trạng / mâu thuẫn | Cần chốt bởi |
|---|---|---|---|
| OD-001 | Tap-jump progress bar | PTSP trả lời cho phép; iOS chưa hỗ trợ và Figma ghi “Không tap-jump”. Luồng đã chốt hiện chỉ gồm kéo thumb. | Product + Design + iOS/Android |
| OD-002 | Timeshift long-press tới Live | Q&A ghi theo build hiện tại, mong muốn không tới Live; chưa có quyết định cuối. | Product + Client |
| OD-003 | Vùng long-press trái/phải | PTSP xác nhận chỉ một số vùng và có phân biệt trái/phải nhưng chưa mô tả; tham chiếu Figma chưa có link/version trong spec. | Product + Design |
| OD-004 | Long-press khi Custom Zoom | Chưa rõ giữ yên một ngón sẽ kích hoạt 2x hay mọi thao tác một ngón bị Pan ưu tiên. | Product + Client |
| OD-005 | Zoom bắt đầu từ Fill | PTSP muốn feedback bắt đầu `1x`; Client yêu cầu tách Fill và Custom Zoom để tránh nhập nhằng. Spec v0.8 đã bỏ control Fit/Fill nên cần xác nhận lại scope. | Product + Design + Client |
| OD-006 | Biên danh sách Live Channel | Chưa chốt có wrap-around hay giữ nguyên tại kênh đầu/cuối. | Product |
| OD-007 | Selected group sau đổi kênh | Một kênh có thể thuộc nhiều group; chưa chốt group nào được focus khi quay lại danh sách. | Product + Design |
| OD-008 | Lỗi/mất mạng trong onboarding | Chưa chốt lớp lỗi nằm trên/dưới onboarding và trạng thái hiển thị lại. | Product + Design |
| OD-009 | Panel trên Full Player | Chưa chốt gesture nào còn hoạt động khi Livechat/Danh sách kênh/Lịch phát sóng đang mở. | Product + Client |
| OD-010 | Gesture ở player không Fullscreen | Chưa có phản hồi chính thức về việc giữ nguyên các gesture hiện tại ngoài Full Player. | Product + Client |
| OD-011 | iPad/Tablet orientation | Chưa chốt Detail mở ở portrait hay landscape sau gesture chuyển surface. | Product + Design + Client |
| OD-012 | Pan direction/touch area | Chưa có mô tả chính thức về hướng pan và vùng bắt đầu ngoài rule không để lộ khoảng trống. | Product + Design |
| OD-013 | Haptic Fit/Fill | Chưa chốt phản hồi rung trên iOS/Android; spec hiện không coi haptic là requirement. | Product + Design + Client |
| OD-014 | Event kết thúc khi xem TS | Mong muốn Q&A là hiện backdrop Live khi long-press tới end-time, nhưng chưa chốt chính thức. | Product + Client |
| OD-015 | Phụ đề Android khi zoom | iOS giữ kích thước; Android hiện zoom theo video; cần align với rule phụ đề rời giữ trong safe area. | Product + Android |
| OD-016 | Double-tap khi video đang zoom | Figma có minh họa “Cho phép double tap > Fit”, nhưng Q&A chưa có phản hồi chính thức. Cần chốt double-tap tua có hoạt động tại mọi mức Custom Zoom hay chỉ ở trạng thái mặc định. | Product + Design + Client |

Các quyết định đã có phản hồi rõ trong Q&A đã được đồng bộ vào mục 3, 6, 7, 8 và 9: Lock Screen; Event không tua/2x; long-press 450 ms; vùng OS/control được ưu tiên; onboarding VOD/TS/Playlist và các trạng thái gián đoạn đã xác định.

### 12.2 Traceability Q&A QC

| Q&A | Kết quả trong spec v0.9 |
|---|---|
| 1, 3, 9 | Content matrix tại 3.3; Event/Live không tua, seek hoặc 2x tại 6.3–6.5. |
| 2 | Lock Screen chặn `SURF-01`–`SURF-08` tại 6.1 và mục 9. |
| 4, 43 | Double-tap theo 6.3; phạm vi khi Custom Zoom chờ `OD-016`. |
| 5, 7, 8, 10, 11 | Các điểm chưa chốt được theo dõi tại `OD-002`–`OD-005` và `OD-014`. |
| 12–16 | Ngưỡng 450 ms, control/OS priority, danh sách Live Channel và không custom volume/brightness tại 6.1, 6.5, 6.8. |
| 17–20 | Chuyển surface, nhận diện tap và pan tại 6.6–6.10; chi tiết pan còn tại `OD-012`. |
| 21–27 | Onboarding VOD/TS/Playlist, hard-coded text, overlay priority và trạng thái gián đoạn tại 6.11, GVP-UC-012, SURF-002; lỗi luồng/mạng tại `OD-008`. |
| 28–33 | Swipe recognizer, progress bar, feedback/biên zoom và reset khi đổi nội dung tại 6.4, 6.6, 6.10; tap-jump tại `OD-001`. |
| 34–40 | Các câu hỏi chưa có quyết định được theo dõi tại `OD-007`, `OD-009`–`OD-013`, `OD-015`. |
| 42 | Icon/control Fit/Fill đã bị loại khỏi scope tại 3.5, 6.6 và SURF-001. |
| 44–47 | Hướng chuyển surface, biên danh sách kênh, reset zoom và double-tap độc lập tại 6.3, 6.6–6.8; biên kênh tại `OD-006`. |

### 12.3 Handoff checklist

- [x] Gesture playback chỉ áp dụng trên Full Player; Mini View/Detail chỉ nhận gesture chuyển surface đã chốt.
- [x] Content scope gồm VOD, Live Channel, Event, TS và Playlist.
- [x] Double-tap không còn logic cộng dồn.
- [x] Long-press chỉ phát 2x tạm thời; thả tay trở về 1x; không duy trì 2x sau khi thả.
- [x] Vuốt ngang chỉ đổi Live Channel, không đổi Event.
- [x] Full → Mini giữ vị trí xem và play/pause.
- [x] Pan khi zoom chặn đổi kênh và chuyển Mini View.
- [x] Bỏ custom volume/brightness.
- [x] Không ghi đè gesture hệ thống.
- [x] Live Channel và Event không hỗ trợ tua hoặc tăng tốc; Event có setup timeshift cũng không áp dụng tua/2x.
- [x] Lock Screen chặn toàn bộ thao tác SURF-01 đến SURF-08.
- [x] Long-press 2x dùng ngưỡng nhận diện 450 ms; vùng trái/phải cụ thể còn chờ OD-003.
- [x] Zoom tối đa 8x so với Fit; đây là quyết định sản phẩm, không phải chuẩn Apple/Android.
- [x] Bỏ control căn chỉnh Fit/Fill và action “Về vừa khung”; chỉ dùng pinch zoom và feedback `Zoom {n}x`.
- [x] Reset zoom về trạng thái mặc định khi đổi nội dung/kênh, chuyển surface hoặc xoay màn hình.
- [x] Đã chốt điểm neo zoom, behavior phụ đề rời/burn-in, gesture priority và nguyên tắc nhận diện swipe.
- [x] Onboarding lần đầu gồm 4 bước, chỉ áp dụng VOD/Timeshift/Playlist, nội dung Product đã chốt và key cố định theo lần cài đặt ứng dụng.
- [x] Vuốt lên đưa phụ đề rời tới vị trí an toàn cao hơn; phụ đề burn-in không di chuyển độc lập.
- [x] iOS và Android triển khai đồng thời.
- [ ] Designer dựng wireframe/prototype cho Full Player.
- [x] Product đã chốt pinch zoom, bỏ Fit/Fill, chuyển surface, phụ đề, gesture priority và swipe recognition.
- [x] Mini View vuốt xuống về Detail; Detail vuốt lên mở Full Player.
- [ ] Dev xác nhận khả năng theo content/player/platform.
- [ ] QA lập test matrix theo content type, player state và gesture priority.
- [ ] QA kiểm tra onboarding khi cài mới, hoàn tất, gián đoạn, đổi profile/đăng xuất, cài lại/xóa dữ liệu và chặn thao tác xuống Player.
- [ ] QA kiểm tra vuốt phụ đề với phụ đề rời/burn-in/không có phụ đề, Fit/Fill/Custom Zoom, biên trên, safe area, playback invariance và xung đột với pan/Mini View/control/vùng gesture hệ thống.
- [ ] Approved By được cập nhật trước implementation handoff cuối.
