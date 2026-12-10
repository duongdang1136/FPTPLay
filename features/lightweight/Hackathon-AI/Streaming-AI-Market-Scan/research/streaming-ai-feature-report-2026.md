# AI Feature Market Scan for Streaming — FPT Play Hackathon 6H

- **Ngày lập:** 2026-11-22
- **Phạm vi:** OTT/VOD/Live TV/Sports; xu hướng và sản phẩm công khai gần đây (ưu tiên 2025–2026)
- **Mục tiêu:** Chọn ý tưởng AI có giá trị thị trường, liên quan trực tiếp tới FPT Play và có thể demo thuyết phục trong 6 giờ
- **Lưu ý:** Các mục “đã được thị trường xác nhận” có nguồn công khai. Điểm số và khuyến nghị cho FPT Play là đánh giá/inference phục vụ hackathon, chưa phải dữ liệu nội bộ hay business case đã kiểm chứng.

---

## 1. Executive summary

AI trong streaming đang dịch chuyển từ recommendation truyền thống sang 5 lớp trải nghiệm mới:

1. **Conversational discovery:** tìm nội dung bằng ngôn ngữ tự nhiên, hiểu mood, ngữ cảnh, nhóm người xem và thời lượng rảnh.
2. **Content understanding:** AI hiểu transcript, cảnh, nhân vật, sự kiện và timeline để recap, hỏi đáp, tạo chapter và highlight.
3. **Localization & accessibility:** subtitle/dubbing tự động, giữ biểu cảm, tách lời thoại khỏi âm nền, mô tả âm thanh.
4. **Live & sports intelligence:** tóm tắt trận, tạo highlight, giải thích tình huống và cá nhân hóa bản tin thể thao.
5. **Monetization & operations:** contextual commerce/ads, tự động gắn sản phẩm, phát hiện vi phạm và dự báo QoE/churn.

### Khuyến nghị chính cho hackathon

**Nên làm: `FPT Play AI Match Companion` — trợ lý đồng hành cho thể thao trực tiếp và replay.**

Nếu người dùng vào trận muộn → hệ thống tạo bản “catch-up” 30–60 giây, liệt kê tỷ số/sự kiện chính và cho phép hỏi bằng tiếng Việt như:

- “Tại sao có quả penalty?”
- “Ai đang chơi hay nhất?”
- “Cho tôi xem lại các cơ hội nguy hiểm.”
- “Tóm tắt hiệp một trong 3 ý.”

**Lý do chọn:**

- Khớp mạnh với lợi thế **live sports + VOD** của OTT.
- Có “wow moment” rõ trong demo: video chạy + timeline sự kiện + hỏi đáp có timestamp + nhảy tới clip.
- Giải quyết pain point thật: vào muộn, bỏ lỡ khoảnh khắc, không hiểu diễn biến.
- Có thể demo 6 giờ bằng video mẫu và dữ liệu precomputed; không cần can thiệp pipeline live production.
- Có đường mở rộng thành push highlight, sports brief, recap sau trận và recommendation.

**Phương án dự phòng dễ hoàn thành hơn:** `AI Scene Search & Instant Recap` cho VOD — tìm cảnh bằng câu tự nhiên và recap phần đã bỏ lỡ mà không spoil phần chưa xem.

---

## 2. Tín hiệu thị trường đã được xác nhận

### 2.1 AI trở thành lớp giao tiếp trên TV

Google đưa Gemini lên Google TV để tìm nội dung bằng hội thoại, hỏi đáp trên màn hình lớn và hỗ trợ khám phá chương trình. Tại CES 2026, Google tiếp tục giới thiệu truy vấn đa phương thức, real-time sports updates, “deep dives”, cùng điều chỉnh hình/âm bằng câu tự nhiên như “màn hình quá tối” hoặc “khó nghe lời thoại”. Tháng 3/2026, Google TV giới thiệu sports briefs dạng bản tin thể thao được tường thuật, gồm tin cầu thủ và tóm tắt trận.

**Hàm ý cho FPT Play:** search box theo keyword đang dần trở thành “entertainment assistant”; sports brief và điều khiển TV bằng ngôn ngữ tự nhiên là hướng đã có validation.

### 2.2 AI highlight biến live thành nội dung có vòng đời dài

YouTube công bố AI-powered highlights cho Live: tự tìm khoảnh khắc hấp dẫn và tạo Shorts sẵn để chia sẻ. YouTube cũng cho biết hơn 30% người xem đăng nhập hằng ngày đã xem nội dung live trong Q2/2025.

**Hàm ý:** AI không chỉ cải thiện playback mà còn tái đóng gói live thành clip, notification, social asset và recommendation inventory.

### 2.3 Auto-dubbing đang trở thành năng lực phổ thông

YouTube mở auto-dubbing cho mọi người vào 2026, hỗ trợ 27 ngôn ngữ; Expressive Speech ở 8 ngôn ngữ và thử nghiệm lip-sync. YouTube báo cáo trung bình hơn 6 triệu người xem/ngày đã xem ít nhất 10 phút nội dung auto-dub trong tháng 12 trước công bố.

**Hàm ý:** localization bằng AI có demand rõ; với FPT Play, hướng gần hơn trong ngắn hạn là subtitle/dubbing có human review cho trailer, recap, nội dung ngắn hoặc catalog ít rủi ro bản quyền.

### 2.4 AI hỗ trợ creator/editor và vận hành nội dung

Made on YouTube 2025 giới thiệu Veo 3 Fast cho tạo clip/background, Edit with AI để dựng bản nháp, Ask Studio để hỏi về analytics/community, ý tưởng nội dung dựa trên hành vi khán giả, A/B testing title/thumbnail và likeness detection.

**Hàm ý:** AI có giá trị ở cả front-office lẫn back-office: giảm thời gian biên tập metadata, trailer, thumbnail, highlight và kiểm soát hình ảnh giả mạo.

### 2.5 Contextual commerce và quảng cáo ít gián đoạn

YouTube công bố hệ thống AI nhận diện thời điểm sản phẩm được nhắc tới để hiện product tag đúng lúc, đồng thời thử nhận diện/gắn thẻ sản phẩm đủ điều kiện. YouTube Live cũng giới thiệu quảng cáo side-by-side để tránh cắt khỏi khoảnh khắc chính.

**Hàm ý:** contextual monetization có thể tăng doanh thu mà ít phá trải nghiệm hơn mid-roll cố định, nhưng cần consent, inventory và kiểm soát brand safety.

---

## 3. Danh mục tính năng AI đáng cân nhắc

Thang điểm: **Impact** và **Demo 6H** từ 1–5. “Demo 6H” đánh giá khả năng tạo prototype có luồng end-to-end bằng dữ liệu mẫu, không đồng nghĩa production-ready.

| # | Tính năng | User value / business value | AI chính | Impact | Demo 6H | Ghi chú |
|---|---|---|---|---:|---:|---|
| 1 | **Conversational discovery** | Tìm phim/trận bằng mood, thời lượng, người xem cùng, diễn viên hoặc ngữ cảnh | LLM + RAG + catalog metadata | 5 | 5 | Dễ demo, cần catalog sạch để tốt thật |
| 2 | **Semantic scene search** | Tìm đúng cảnh: “cảnh nhân vật chính gặp nhau ở quán cà phê” | Multimodal embeddings + vector search | 5 | 4 | Wow cao; cần index frame/transcript |
| 3 | **Spoiler-safe recap** | Tóm tắt đến đúng progress hiện tại, không tiết lộ phần sau | Transcript segmentation + LLM guardrail | 5 | 5 | Rất phù hợp VOD/series |
| 4 | **Live match catch-up** | Vào trận muộn vẫn nắm tỷ số và diễn biến quan trọng trong 30–60 giây | Event detection + summarization + TTS | 5 | 4 | Ý tưởng khuyến nghị |
| 5 | **Ask the match/show** | Hỏi đáp theo nội dung đang xem, trả lời kèm timestamp và nút “xem cảnh” | Time-coded RAG | 5 | 5 | Cần ép trả lời chỉ từ evidence |
| 6 | **Auto highlight & vertical clips** | Tự tạo highlight/Shorts từ live hoặc VOD | Event/saliency detection + auto edit | 5 | 4 | Thị trường đã validation |
| 7 | **Personal sports brief** | Bản tin đội/giải yêu thích theo ngày, dạng text/audio/video ngắn | Personalization + summarization + TTS | 4 | 5 | Google TV đã validation sports briefs |
| 8 | **AI subtitle translation** | Mở rộng catalog và accessibility nhanh hơn | ASR + translation + alignment | 4 | 5 | Demo dễ; production cần QC và rights |
| 9 | **Expressive dubbing / lip-sync** | Xem nội dung ngoại ngữ tự nhiên hơn | Speech translation + voice/TTS + lip-sync | 4 | 3 | Wow cao nhưng rủi ro chất lượng/quyền giọng |
| 10 | **Dialogue boost / smart audio** | Làm rõ lời thoại mà không tăng toàn bộ âm lượng | Source separation + audio enhancement | 4 | 3 | Hữu ích TV, người lớn tuổi, môi trường ồn |
| 11 | **Auto chapter & key moments** | Nhảy nhanh đến bàn thắng, phỏng vấn, cảnh quan trọng | Segmentation + event classification | 4 | 5 | Nền móng cho search/recap/highlight |
| 12 | **Adaptive thumbnail/trailer** | Chọn artwork/trailer phù hợp sở thích nhưng không gây hiểu lầm | CV + ranking + GenAI hỗ trợ | 4 | 4 | KPI rõ: CTR, play-start |
| 13 | **AI co-watching** | Companion giải thích luật, trivia, nhân vật; quiz trong lúc xem | RAG + realtime context | 3 | 5 | Dễ tạo trải nghiệm tương tác |
| 14 | **Contextual product/brand moments** | Hiện sản phẩm/CTA đúng lúc, ít gây phiền | Object/entity recognition + timing model | 4 | 4 | Cần inventory, policy và đo conversion |
| 15 | **Smart ad-break placement** | Chèn quảng cáo ở natural break, tránh cao trào | Scene/audio boundary + engagement prediction | 5 | 3 | Business value lớn, demo cần mô phỏng |
| 16 | **Natural-language TV control** | “Tăng lời thoại”, “tua đến bàn thắng”, “bật phụ đề Việt” | Intent extraction + tool calling | 4 | 5 | Google TV 2026 xác nhận hướng đi |
| 17 | **QoE anomaly copilot** | Phát hiện buffering/CDN/device issue và gợi ý nguyên nhân | Anomaly detection + log summarization | 4 | 3 | B2B/internal demo, ít wow với jury sản phẩm |
| 18 | **Churn & next-best-action** | Phát hiện nguy cơ rời bỏ, đề xuất nội dung/gói phù hợp | Propensity model + recommender | 5 | 2 | Cần dữ liệu lịch sử thật; khó trong 6h |
| 19 | **Safety/moderation for live chat** | Lọc spam, toxic, scam; tóm tắt sentiment fan | Classifier + LLM moderation | 4 | 5 | Hợp live community, policy-sensitive |
| 20 | **Rights/piracy intelligence** | Phát hiện restream, logo/face/clip vi phạm | Fingerprinting + CV + similarity search | 5 | 2 | Giá trị lớn nhưng khó demo production |

---

## 4. Shortlist cho hackathon 6 giờ

### Option A — FPT Play AI Match Companion (khuyến nghị)

**Pitch một câu:** *“Vào trận muộn không còn là bỏ lỡ: AI giúp khán giả bắt kịp, hỏi đáp và nhảy tới đúng khoảnh khắc trong vài giây.”*

#### Luồng demo

1. Người dùng mở một trận đang diễn ra ở phút 67.
2. Player hiện CTA **“Bắt kịp trận đấu trong 45 giây”**.
3. AI hiển thị/tường thuật: tỷ số, bàn thắng, thẻ, thay người, 3 khoảnh khắc đáng chú ý.
4. Timeline có marker; bấm marker → player seek tới clip.
5. Người dùng hỏi: “Vì sao đội A được hưởng penalty?”
6. AI trả lời ngắn, trích event/timestamp, có nút **“Xem tình huống”**.
7. Người dùng chọn **“Tạo highlight cho đội tôi”** → playlist 3 clip hoặc video recap dựng sẵn.

#### Điều kiện → kết quả

- Nếu người dùng vào sau phút N → hiển thị CTA catch-up.
- Nếu có event có độ tin cậy cao → đưa vào recap và timeline.
- Nếu câu hỏi có evidence trong transcript/event feed → trả lời kèm timestamp.
- Nếu không đủ evidence → nói chưa xác định, không tự bịa.
- Nếu nội dung nằm ngoài rights window → không phát clip; chỉ hiện mô tả được phép.
- Nếu live feed chưa cập nhật → hiển thị trạng thái “đang đồng bộ”, dùng event gần nhất.

#### MVP 6H

- 1 video trận đấu mẫu 8–15 phút hoặc highlight dài.
- 1 file JSON event feed có `type`, `team`, `player`, `timestamp`, `description`.
- 1 transcript time-coded hoặc mô tả sự kiện.
- Web UI: video player, event timeline, recap card, chat panel.
- RAG chỉ truy vấn event/transcript của trận đang mở.
- Seek player bằng timestamp; recap text hoặc TTS tùy thời gian.

#### Không làm trong 6H

- Computer vision realtime production-grade.
- Tích hợp live encoder/CDN/DRM thật.
- Tự cắt/transcode nhiều bitrate.
- Phân tích chiến thuật chính xác như chuyên gia.
- Dữ liệu odds/cá cược.

#### Kiến trúc demo

```text
Sample video + time-coded transcript + event JSON
                    │
                    ▼
          Event/Transcript Indexer
       (chunk + embedding + metadata)
                    │
          ┌─────────┴──────────┐
          ▼                    ▼
  Recap Generator       Match Q&A RAG
  (structured JSON)     (evidence + timestamp)
          │                    │
          └─────────┬──────────┘
                    ▼
     Web Player + Timeline + Chat + Seek
```

#### KPI nếu phát triển thật

- Catch-up CTA click-through rate.
- Tỷ lệ tiếp tục xem sau catch-up.
- Watch time/session length.
- Số câu hỏi/session và tỷ lệ bấm “xem tình huống”.
- Highlight completion/share rate.
- Hallucination/error rate qua human review.
- Latency: recap < 3 giây với dữ liệu precomputed; Q&A < 2–5 giây.

### Option B — AI Scene Search + Spoiler-safe Recap

**Pitch:** *“Nói cảnh bạn nhớ, FPT Play đưa bạn tới đúng giây; quay lại series sau nhiều ngày, AI chỉ recap đến nơi bạn đã xem.”*

**Ưu điểm:** ít phụ thuộc dữ liệu thể thao, dùng được cho phim/series/show, demo ổn định nhất.

**MVP:** transcript time-coded + 10–20 keyframes + vector search + progress-aware prompt + seek timestamp.

### Option C — Personal Sports Brief Generator

**Pitch:** *“Bản tin 60 giây mỗi sáng chỉ gồm đội và giải bạn quan tâm.”*

**Ưu điểm:** dễ demo nhất; input JSON/RSS giả lập → script → TTS → slideshow/video.

**Điểm yếu:** ít gắn với player và trải nghiệm streaming cốt lõi hơn Option A.

### Option D — Smart Subtitle & Dialogue Assistant

**Pitch:** tự tạo phụ đề Việt, dịch, căn thời gian, tóm tắt và tăng độ rõ lời thoại.

**Ưu điểm:** utility rõ, accessibility tốt. **Điểm yếu:** nếu chỉ gọi API ASR/translation thì khác biệt sản phẩm chưa mạnh; nên kết hợp “bấm câu subtitle để hỏi/nhảy cảnh”.

---

## 5. Chấm điểm shortlist

Trọng số đề xuất: Market relevance 25%, FPT Play fit 25%, Wow 20%, Feasibility 20%, KPI clarity 10%.

| Ý tưởng | Market | FPT fit | Wow | 6H | KPI | Điểm quy đổi / 5 |
|---|---:|---:|---:|---:|---:|---:|
| AI Match Companion | 5 | 5 | 5 | 4 | 5 | **4.8** |
| Scene Search + Recap | 5 | 5 | 4 | 5 | 5 | **4.8** |
| Personal Sports Brief | 4 | 5 | 4 | 5 | 4 | **4.45** |
| Smart Subtitle Assistant | 5 | 4 | 4 | 5 | 4 | **4.4** |
| Contextual Commerce | 4 | 3 | 5 | 4 | 5 | **4.05** |
| QoE Copilot | 4 | 5 | 3 | 3 | 5 | **4.0** |

**Quyết định:**

- Nếu jury ưu tiên **consumer wow + sports** → chọn **AI Match Companion**.
- Nếu jury ưu tiên **MVP chạy chắc + áp dụng rộng** → chọn **Scene Search + Spoiler-safe Recap**.
- Có thể dùng cùng một nền tảng time-coded RAG; UI đổi từ match sang phim.

---

## 6. Kế hoạch thi 6 giờ cho Option A

### 0:00–0:30 — Chốt scope và dữ liệu

- Chốt 1 video, 8–12 câu hỏi demo, 8–15 events.
- Chốt happy path; tuyệt đối không mở rộng realtime CV.
- Phân vai: UI/player, AI/data, integration/pitch.

### 0:30–1:30 — Chuẩn hóa knowledge package

- Tạo `events.json` và transcript time-coded.
- Chunk theo event/cửa sổ thời gian.
- Tạo embedding hoặc fallback keyword filter.

### 1:00–3:00 — Làm song song UI và AI service

- UI: player, marker, recap drawer, chat.
- AI: `/recap?until=...`, `/ask`, response có `answer`, `evidence`, `timestamp`, `confidence`.
- Luôn trả structured JSON để UI ổn định.

### 3:00–4:15 — Integration

- Click timestamp → seek video.
- CTA vào muộn → recap đến current position.
- 3 prompt chips để tránh demo nhập câu khó.

### 4:15–5:00 — Guardrail và polish

- Grounding: chỉ trả lời từ context.
- Fallback khi thiếu evidence.
- Loading/error state; cache 5 câu hỏi chính.
- Nếu TTS lỗi → giữ text recap, không để hỏng demo.

### 5:00–5:40 — Pitch deck/demo script

1. Pain: khán giả vào muộn hoặc bỏ lỡ khoảnh khắc.
2. Demo catch-up.
3. Demo Q&A + seek.
4. Demo highlight cá nhân.
5. Nêu KPI và roadmap production.

### 5:40–6:00 — Rehearsal

- Chạy offline/local hoàn chỉnh hai lần.
- Có video quay màn hình dự phòng.
- Khóa code; chỉ sửa lỗi blocker.

---

## 7. Guardrails và rủi ro

| Rủi ro | Cách xử lý trong demo | Yêu cầu nếu production |
|---|---|---|
| LLM bịa tình huống/tỷ số | RAG giới hạn theo event JSON; bắt buộc evidence | Evaluation set, confidence threshold, human review |
| Spoiler | Truyền `current_position`; lọc chunk sau mốc xem | Policy theo profile/progress đa thiết bị |
| Bản quyền clip | Dùng video được phép hoặc asset demo | Kiểm tra rights theo thời gian, vùng, nền tảng, package |
| Độ trễ | Precompute recap; cache câu hỏi | Streaming inference, cache theo event, SLA |
| Sai tên cầu thủ/đội | Dùng entity dictionary | Feed dữ liệu chuẩn + entity resolution |
| Dubbing/voice rights | Không clone giọng thật; dùng TTS trung tính | Consent, disclosure, watermark, audit |
| Privacy/personalization | Dùng profile giả | Consent, minimization, retention, opt-out |
| AI-generated content gây hiểu nhầm | Gắn nhãn “AI-generated summary” | Provenance, moderation, editorial policy |

---

## 8. Roadmap sau hackathon

### Phase 1 — 2–4 tuần

- Recap và Q&A từ sports event feed chính thức.
- Timeline marker + seek.
- A/B test CTA và recap length.

### Phase 2 — 1–2 tháng

- Auto-highlight từ event feed + video boundaries.
- Push “bàn thắng vừa xảy ra” và personalized sports brief.
- Hỗ trợ VOD/series với spoiler-safe recap.

### Phase 3 — 3–6 tháng

- Multimodal event verification.
- Voice assistant trên TV/box.
- Subtitle/dubbing có editorial review.
- Contextual ad/product placement và QoE copilot.

---

## 9. Demo contract tối thiểu

### Event schema

```json
{
  "match_id": "demo-001",
  "events": [
    {
      "id": "evt-07",
      "type": "penalty_goal",
      "timestamp_sec": 326,
      "team": "Orange FC",
      "player": "Nguyen A",
      "description": "Penalty awarded after a foul in the box; Nguyen A scored.",
      "confidence": 0.98
    }
  ]
}
```

### Q&A response

```json
{
  "answer": "Orange FC được hưởng phạt đền sau pha phạm lỗi trong vòng cấm.",
  "timestamp_sec": 318,
  "evidence_event_ids": ["evt-07"],
  "confidence": 0.96,
  "cta": "Xem tình huống"
}
```

### Acceptance criteria

- Nếu mở player sau mốc có ít nhất 3 events → CTA catch-up xuất hiện.
- Khi bấm catch-up → recap chỉ chứa event trước hoặc bằng current position.
- Khi hỏi câu có evidence → câu trả lời có timestamp và seek đúng sai số tối đa ±5 giây.
- Khi hỏi ngoài dữ liệu → hệ thống từ chối suy đoán và không tạo timestamp giả.
- Khi bấm marker → video seek và phát từ marker tương ứng.
- Nếu AI service lỗi → player vẫn hoạt động và UI hiển thị fallback rõ ràng.

---

## 10. Nguồn tham khảo

### Nguồn nội bộ/Wiki

- `Global/Domain/MediaStreaming/OTT/FPTPlay/DOM-MEDIASTREAMING-FPTPLAY-001.md` — mô hình domain OTT/IPTV, live sports, VOD, CDN/DRM, search/recommendation và QoE.
- `Global/Domain/Sports/LiveActivity/DOM-SPORTS-LIVEACTIVITY-UNISCORE-001.md` — UX theo dõi trận, live score, notification và deep link.

### Nguồn bên ngoài đã truy cập

1. Google, **Gemini comes to Google TV**: https://blog.google/products/google-tv/gemini-google-tv/
2. Google, **Google introduces new Gemini for Google TV features** (CES 2026): https://blog.google/products-and-platforms/platforms/google-tv/ces-2026/
3. Google, **3 new Gemini features are coming to Google TV** (sports briefs, 2026): https://blog.google/products-and-platforms/platforms/google-tv/new-gemini-features-march-2026/
4. YouTube, **Announcing our biggest updates to YouTube Live** (AI-powered highlights, 2025): https://blog.youtube/news-and-events/live-updates/
5. YouTube, **Unlocking a global audience with auto dubbing** (2026): https://blog.youtube/news-and-events/youtube-auto-dubbing-expressive-speech/
6. YouTube, **The next 20: Powering the future of entertainment together** (2025): https://blog.youtube/news-and-events/made-on-youtube-2025/
7. YouTube, **Transform your creative journey with the latest YouTube Studio updates** (2025): https://blog.youtube/news-and-events/youtube-studio-made-on-youtube-2025/
8. YouTube, **New ways for creators to earn more with brand partnerships** (AI product tagging, 2025): https://blog.youtube/news-and-events/earn-more-with-brand-partnerships/
9. YouTube, **From the CEO: What’s coming to YouTube in 2026**: https://blog.youtube/inside-youtube/the-future-of-youtube-2026/

### Giới hạn nghiên cứu

Công cụ web search tổng quát bị rate-limit trong phiên nghiên cứu; báo cáo vì vậy ưu tiên các trang sản phẩm chính thức truy cập trực tiếp và Wiki nội bộ. Danh sách không nên được xem là market census đầy đủ. Trước khi chuyển thành roadmap/đầu tư thật, cần bổ sung benchmark trực tiếp với Netflix, Prime Video, Disney+, TikTok, Spotify video/podcast và các OTT châu Á, đồng thời kiểm chứng dữ liệu người dùng FPT Play.
