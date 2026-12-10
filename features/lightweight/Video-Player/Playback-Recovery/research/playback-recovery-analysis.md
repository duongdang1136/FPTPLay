# Phân tích — Khôi phục Playback

- **Dự án:** FPT Play
- **Loại tài liệu:** Research / BA analysis draft
- **Ngày:** 06/12/2026
- **Chế độ:** No UI, no benchmark
- **Trạng thái:** Chờ xác nhận phạm vi

## 1. Mục tiêu

Phân tích cơ chế đưa Player về trạng thái phát hợp lệ sau khi playback bị gián đoạn, đồng thời tránh phát sai nội dung, sai vị trí, vượt quyền xem hoặc tạo vòng lặp retry.

> Thuật ngữ **khôi phục playback** trong tài liệu này được hiểu là phục hồi phiên phát sau gián đoạn/lỗi kỹ thuật. Logic **xem tiếp từ lịch sử (resume watching)** được xem là luồng liên quan nhưng chưa mặc định thuộc phạm vi cho tới khi Product xác nhận.

## 2. Nguồn và bằng chứng hiện có

### Nguồn nội bộ

1. `features/lightweight/VOD/Detail-VOD/product/Detail-VOD-Change-Handoff-v1.1.md`
   - Khi nội dung có `resume position`, Player áp dụng logic xem tiếp theo baseline.
   - Player, entitlement và business rule hiện hành được kế thừa nếu không có thay đổi rõ ràng.
2. `features/final-docs/Video-Player/Gesture-Video-Player/product/Gesture-Video-Player-Spec.md`
   - Có các hành vi Player hiện hành liên quan seek, app/player lifecycle và lỗi lưu local; không có contract hoàn chỉnh cho playback recovery.
3. Wiki `Global/Domain/MediaStreaming/OTT/FPTPlay/DOM-MEDIASTREAMING-FPTPLAY-001.md`
   - Playback flow đi qua auth/device, entitlement, playback service, DRM và CDN.
   - Playback reliability, multi-device consistency, resume watching, retry và QoE là các concern chính.

### Nguồn ngoài có tính định hướng

- Android Media3 mô tả playback resumption có thể khởi tạo lại service/session và tiếp tục nội dung sau khi service bị terminate hoặc thiết bị reboot. Đây là tham khảo kỹ thuật, không phải business rule đã duyệt của FPT Play: <https://developer.android.com/media/media3/session/background-playback>

## 3. Phạm vi đề xuất

### In scope

- Khôi phục sau app chuyển background/foreground hoặc Player bị recreate.
- Khôi phục sau gián đoạn mạng tạm thời.
- Khôi phục sau lỗi playback có khả năng retry: manifest, segment, CDN hoặc timeout tạm thời.
- Xin lại playback URL/token/DRM license khi credential phát đã hết hạn.
- Giữ đúng content/episode, vị trí phát, trạng thái pause/play và track hợp lệ.
- Re-check auth, entitlement, rights window và concurrent-device rule trước khi phát lại khi cần.
- Chống retry vô hạn, request trùng và ghi nhận watch progress sai.
- Tracking kết quả recovery và nguyên nhân thất bại.

### Out of scope đề xuất

- UI/visual design, popup, toast và copy lỗi.
- Benchmark so sánh OTT/player khác.
- Thay đổi thuật toán ABR, CDN routing hoặc DRM provider.
- Timeshift/live DVR recovery chi tiết.
- Cast/AirPlay/Picture-in-Picture nếu chưa được yêu cầu.
- Logic Continue Watching/xem tiếp xuyên thiết bị nếu “khôi phục” chỉ mang nghĩa phục hồi phiên đang phát.

## 4. Mô hình trạng thái đề xuất

```text
PLAYING / PAUSED
      |
      | interruption hoặc recoverable error
      v
RECOVERY_PENDING
      |
      +--> VALIDATING_SESSION
      |       - auth/device
      |       - entitlement/rights
      |
      +--> REFRESHING_PLAYBACK_CONTEXT
      |       - manifest/token
      |       - DRM license
      |
      +--> PREPARING_PLAYER
      |       - content/episode
      |       - position/tracks
      |
      +--> RECOVERED_PLAYING hoặc RECOVERED_PAUSED
      |
      +--> RECOVERY_FAILED
```

### Terminal/non-recoverable

- Nội dung hết rights window hoặc bị gỡ.
- User không còn entitlement.
- Concurrent-device policy từ chối.
- DRM không cấp license do policy.
- Content/episode identity không còn hợp lệ.
- Vượt retry budget hoặc lỗi được phân loại non-retryable.

## 5. Context cần lưu để khôi phục

| Nhóm | Dữ liệu tối thiểu | Quy tắc |
|---|---|---|
| Nội dung | `content_id`, `episode_id`/`item_id`, content type | Không khôi phục sang item khác nếu chưa có rule auto-next hợp lệ. |
| Vị trí | `position_ms`, `duration_ms`, thời điểm snapshot | Clamp vào khoảng seekable hợp lệ; không lấy position tương lai hoặc âm. |
| Ý định phát | playing/paused, autoplay intent | Trước gián đoạn đang pause → khôi phục ở pause; đang play → chỉ auto-play nếu policy cho phép. |
| Track | audio, subtitle, quality override nếu có | Track không còn tồn tại → fallback theo Player baseline. |
| Phiên phát | playback session/request ID, manifest expiry, DRM state | Không persist secret URL/token/license thô lâu hơn vòng đời cần thiết. |
| Nguồn mở | Detail, Continue Watching, deeplink, playlist… | Dùng cho analytics; không làm thay đổi quyền phát. |
| Tiến trình | last acknowledged progress/version | Dùng version/timestamp để giải quyết local–server conflict. |

## 6. Business rules đề xuất

### BR-01 — Chụp recovery context

- **Khi** Player có nội dung hợp lệ và app/player nhận lifecycle interruption, **thì** hệ thống lưu snapshot gần nhất gồm content identity, vị trí, play intent và track selection.
- **Khi** chỉ có progress event cũ hơn snapshot hiện tại, **thì** không ghi đè snapshot mới bằng dữ liệu cũ.

### BR-02 — Xác định vị trí khôi phục

- **Khi** khôi phục cùng một phiên phát, **thì** ưu tiên vị trí local/runtime mới nhất đã xác nhận.
- **Khi** app đã bị terminate và phải dựng phiên mới, **thì** so sánh local snapshot với server progress theo timestamp/version; chọn bản mới nhất hợp lệ.
- **Khi** vị trí nằm sát cuối nội dung theo completion threshold hiện hành, **thì** không tự khôi phục tại frame cuối; áp dụng rule completed/next-content của baseline.
- **Khi** vị trí không còn seekable, **thì** clamp về vị trí hợp lệ gần nhất hoặc bắt đầu lại theo loại nội dung.

### BR-03 — Xác thực trước khi phát lại

- **Khi** token/manifest/license còn hợp lệ và interruption ngắn, **thì** Player có thể prepare lại từ context hiện tại.
- **Khi** playback credential hết hạn hoặc server trả lỗi xác thực, **thì** xin playback context mới; không retry URL/token cũ vô hạn.
- **Khi** entitlement/rights/device policy không còn hợp lệ, **thì** dừng recovery và trả failure reason chuẩn hóa; không bypass kiểm tra quyền.

### BR-04 — Retry

- **Khi** lỗi được phân loại transient, **thì** retry có giới hạn với backoff và jitter.
- **Khi** đang có một recovery request cho cùng session, **thì** request mới phải join/cancel request cũ theo session version; không chạy song song gây double playback.
- **Khi** vượt retry budget, **thì** chuyển `RECOVERY_FAILED`; chỉ retry lại từ explicit user action hoặc lifecycle trigger mới theo policy.

> Số lần retry, backoff và timeout phải lấy từ Player/network policy hiện hành; chưa đủ nguồn để chốt con số.

### BR-05 — Play/pause intent

- **Khi** playback đang chạy trước gián đoạn và platform cho phép auto-resume, **thì** recovery thành công trả về playing.
- **Khi** playback đang pause, user đã pause chủ động, hoặc platform policy cấm autoplay, **thì** recovery thành công trả về paused tại vị trí đúng.
- **Khi** interruption do audio focus/call chưa kết thúc, **thì** không tự phát dù player đã prepare thành công.

### BR-06 — Ghi watch progress

- **Khi** Player chưa phát thực tế sau recovery, **thì** không tăng watch duration.
- **Khi** recovery seek tới vị trí đã lưu, **thì** không ghi nhận phần bị seek qua như thời lượng đã xem mới.
- **Khi** recovery thành công, **thì** tiếp tục heartbeat/progress với playback session/version phù hợp để tránh duplicate hoặc out-of-order update.

### BR-07 — Live và VOD

- **VOD:** có thể khôi phục tại `position_ms` hợp lệ.
- **Live không DVR:** khôi phục tại live edge; không dùng position tuyệt đối cũ.
- **Live DVR/Timeshift:** cần contract riêng theo DVR window; nếu position cũ ra ngoài window thì fallback live edge hoặc earliest available theo rule đã duyệt.

## 7. Luồng chức năng

### F-01 — Khôi phục sau lifecycle interruption

1. Player nhận background/foreground, process recreation hoặc surface recreation.
2. Hệ thống đọc snapshot mới nhất và kiểm tra content identity.
3. Kiểm tra session/entitlement khi context cũ không còn đủ tin cậy.
4. Prepare cùng content tại vị trí hợp lệ.
5. Restore track và play/pause intent theo platform policy.
6. Chỉ phát khi Player ready và mọi gate còn hợp lệ.

### F-02 — Khôi phục sau mất mạng

1. Player phát hiện network unavailable hoặc request timeout.
2. Đóng băng progress tại vị trí cuối đã xác nhận.
3. Khi mạng trở lại, phân loại credential còn hạn hay cần refresh.
4. Prepare lại; seek đúng vị trí; tiếp tục theo play intent.
5. Vượt retry budget → kết thúc recovery với reason chuẩn hóa.

### F-03 — Khôi phục sau manifest/token/DRM expiry

1. Nhận lỗi hết hạn/unauthorized đã được Player adapter chuẩn hóa.
2. Không retry tài nguyên cũ lặp lại.
3. Re-check session/entitlement và gọi playback service lấy context mới.
4. Cấp lại DRM license nếu cần.
5. Prepare cùng content tại vị trí hợp lệ.

### F-04 — Hủy recovery do context thay đổi

- **Khi** user chọn content khác, logout, đổi profile/account hoặc đóng Player, **thì** hủy recovery đang chạy và vô hiệu hóa callback cũ bằng session/version guard.

## 8. Failure taxonomy tối thiểu

| Nhóm | Ví dụ | Retry tự động |
|---|---|---|
| Network transient | offline ngắn, timeout, DNS/CDN tạm thời | Có, giới hạn |
| Playback credential expired | manifest/token hết hạn | Refresh context rồi retry |
| DRM transient | license timeout/service unavailable | Có, giới hạn |
| Auth invalid | access token hết hạn | Refresh/login theo auth flow |
| Entitlement/rights denied | hết gói, hết rights, geo/device denied | Không |
| Content invalid | episode bị gỡ, ID sai | Không |
| Decoder/device fatal | codec unsupported, decoder fatal lặp lại | Không hoặc fallback theo Player baseline |
| Unknown | chưa map được lỗi | Giới hạn chặt; log để phân loại |

## 9. Acceptance criteria mức phân tích

1. **Given** VOD đang phát và app bị recreate, **when** recovery context còn hợp lệ, **then** Player mở lại đúng item và vị trí hợp lệ, không phát item khác.
2. **Given** user đã pause trước gián đoạn, **when** recovery hoàn tất, **then** Player ở trạng thái paused tại vị trí khôi phục.
3. **Given** manifest/token đã hết hạn, **when** recovery chạy, **then** hệ thống lấy playback context mới trước khi retry và không lặp URL/token cũ vô hạn.
4. **Given** entitlement không còn hợp lệ, **when** recovery chạy, **then** playback không tiếp tục và trả đúng failure reason cho flow hiện hành xử lý.
5. **Given** nhiều trigger recovery đến gần nhau, **when** cùng thuộc một playback session, **then** chỉ một recovery hiệu lực được commit.
6. **Given** user chuyển sang content khác trong lúc recovery, **when** callback cũ trả về, **then** callback bị bỏ qua và không thay thế content mới.
7. **Given** live không DVR bị gián đoạn, **when** recovery thành công, **then** playback trở lại live edge thay vì seek vị trí tuyệt đối cũ.
8. **Given** recovery mới chỉ prepare/seek nhưng chưa phát media, **when** ghi analytics/progress, **then** watch duration không tăng sai.
9. **Given** retry đã vượt budget, **when** lỗi vẫn còn, **then** hệ thống dừng auto-retry và không tạo vòng lặp request.

## 10. Analytics và logging đề xuất

### Event lifecycle

- `playback_recovery_started`
- `playback_recovery_attempted`
- `playback_recovery_succeeded`
- `playback_recovery_failed`
- `playback_recovery_cancelled`

Tên event chỉ là đề xuất; Analytics cần duyệt trước khi dùng.

### Thuộc tính tối thiểu

- platform/app version/player version;
- content type và content/episode ID theo quy tắc dữ liệu hiện hành;
- recovery trigger;
- error category/code chuẩn hóa;
- attempt number và elapsed time;
- old/new playback session ID dạng an toàn;
- position before/after;
- credential refresh/DRM refresh có xảy ra hay không;
- result/final reason.

Không log manifest URL, access token, DRM license/challenge hoặc dữ liệu bí mật.

## 11. Rủi ro

1. **Khái niệm chưa rõ:** “khôi phục playback” có thể là phục hồi sau lỗi hoặc Continue Watching/xem tiếp.
2. **Sai progress:** local và server update lệch thứ tự có thể làm tua ngược hoặc nhảy tới vị trí cũ.
3. **Race condition:** callback retry cũ có thể ghi đè content/session mới.
4. **Vòng lặp refresh:** auth refresh, playback refresh và DRM refresh có thể gọi nhau nếu thiếu retry budget chung.
5. **Bypass entitlement:** khôi phục trực tiếp từ URL cũ có thể bỏ qua quyền xem đã thay đổi.
6. **Khác biệt platform:** lifecycle, autoplay, audio focus và background policy khác nhau giữa Mobile/Web/TV.
7. **Live semantics:** dùng cùng rule VOD cho Live/Timeshift sẽ khôi phục sai vị trí.

## 12. Blocker cần Product/Tech xác nhận

1. **Ý nghĩa phạm vi:** “khôi phục playback” là phục hồi sau interruption/error, hay gồm cả **Continue Watching/xem tiếp xuyên phiên, xuyên thiết bị**?
2. **Nền tảng và content type:** áp dụng Mobile/Tablet trước hay toàn bộ Mobile, Web, Smart TV/Box; gồm VOD, Live và Timeshift ở phase đầu không?
3. **Baseline kỹ thuật:** cần cung cấp contract hiện hành của watch progress, playback URL/token, DRM, error mapping và retry policy để chốt threshold, timeout, retry budget và conflict resolution.

## 13. Hướng chia phase đề xuất

- **Phase 1:** VOD Mobile/Tablet; lifecycle + network transient + credential refresh; cùng một account/profile; không UI mới.
- **Phase 2:** đồng bộ resume xuyên phiên/xuyên thiết bị, Web/TV/Box và conflict resolution hoàn chỉnh.
- **Phase 3:** Live/Timeshift, Cast/PiP và các trường hợp background/system media resumption đặc thù nền tảng.

## 14. Kết luận

Có thể triển khai an toàn nếu recovery được thiết kế như một state machine có `session/version guard`, retry budget chung và bắt buộc revalidate quyền phát khi playback context hết hạn. Hiện chưa đủ bằng chứng để chốt số retry, timeout, completion threshold, nguồn ưu tiên local/server và phạm vi nền tảng; ba nhóm này cần được xác nhận trước khi nâng thành implementation-ready spec.
