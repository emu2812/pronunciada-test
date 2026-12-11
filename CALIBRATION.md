# Hiệu chỉnh ngưỡng "đạt" — Trang thử chấm phát âm Pronunciada

Ngày: 11/12/2026. Lệnh: Linh 07:01 11/12/2026 — "Bạn tự căn tự hiểu
chỉnh cho đúng với quốc tế". Linh giao toàn quyền quyết, KHÔNG chờ
bản ghi học viên nữa.

## VERDICT: ĐÃ CHỐT + ĐÃ KIỂM CHỨNG 11/11 CA

Mốc cũ `PASS_TOTAL = 0,75` (một số duy nhất cho cả 3 thứ tiếng, chưa
hiệu chỉnh) đã thay bằng quy tắc 4 cổng (xem §3). Trang thử đã sửa
(chỉ `test.html`, 40.547 → 52.025 byte) và kiểm bằng harness CDP:
3 câu mẫu đúng ĐẠT, 3 ca lỗi thật TRƯỢT đúng cổng, ca nội dung sai
hẳn TRƯỢT ở cổng điểm tổng, ca sai thanh điệu ZH ĐẠT kèm gợi ý,
4 ca tổng hợp đúng số liệu đo được qua đúng hàm của trang. Hồi quy:
autotest 3 thứ tiếng điểm y hệt, racetest 4/4, mictest + metertest
đạt, 0 lỗi console, 0 fetch lỗi mọi đợt.

## 1. Nguồn đã đọc (đọc ngày 11/12/2026)

| Nguồn | Địa chỉ | Dùng cho quyết định nào | Kết quả chính |
|---|---|---|---|
| Pronunciada — README (Hugging Face, repo `kimitonatsu/pronunciada`, GitHub `moglearn/pronunciada`) | https://huggingface.co/kimitonatsu/pronunciada | Ý nghĩa `prob`; có ngưỡng khuyến nghị không | `prob` là xác suất chấp nhận từ calibrator fit trên speech chấm bởi chuyên gia; 0,5 = biên chấp/đánh trượt theo chuẩn chuyên gia. **Không có ngưỡng đạt khuyến nghị.** Hạn chế ghi trong README: "A native English speaker's words are marked down a little more often than by Azure. 2.7% of them score below 0.6" — tức 2,7% từ của người bản ngữ EN chấm dưới 0,6. Bằng chứng người học thật chỉ có ở 6/10 thứ tiếng (EN, ZH, ES, DE, FR, IT); KO chỉ có native + Common Voice do tình nguyện viên chấm (yếu hơn). Benchmark so với Azure: Pronunciada 0,788 vs Azure 0,681 (đồng thuận với chuyên gia). |
| Pronunciada — `docs/DESIGN.md` | GitHub `moglearn/pronunciada` | Cách điểm được tính | Đã đọc để hiểu `prob`/`score`/`llr_sub`. |
| Microsoft Learn — Azure Pronunciation Assessment | https://learn.microsoft.com/en-us/azure/ai-services/speech-service/how-to-pronunciation-assessment | Thang điểm 0–100 có mốc đạt chính thức không | **Không công bố ngưỡng đạt.** Số 0,75 duy nhất trong tài liệu là ngưỡng tin cậy phát hiện ngắt câu (`UnexpectedBreak`/`MissingBreak` confidence > 0,75 = một lần ngắt) — KHÔNG phải mốc đạt phát âm. Tài liệu chỉ định nghĩa Accuracy, Fluency, Completeness, PronScore, thang FivePoint 0–5 / HundredMark 0–100, độ chi tiết Phoneme/Word/FullText, `EnableMiscue`. |
| CEFR — Phonological Control (Council of Europe, Companion Volume 2020) | https://rm.coe.int/the-new-scalefor-phonological-control-piccardo-/1680788b29 và https://rm.coe.int/completing-the-cefr-descriptivescheme-north/16808ae70c | Neo định tính cho "đạt" | B1: "Pronunciation is generally intelligible. Can approximate intonation and stress at both utterance and word levels. Accent is usually influenced by other language(s) he/she speaks." B2: "Can generally use appropriate intonation, place stress correctly. Can articulate individual sounds clearly. Accent tends to be influenced by other language(s) but has little or no effect on intelligibility." → Neo đạt = **B1 "nghe hiểu được"** (hiểu được dù còn giọng nước ngoài, thỉnh thoảng phát âm sai), KHÔNG phải nói như bản ngữ. |
| British Council — IELTS accent | https://takeielts.britishcouncil.org/blog/british-or-american-english-ielts | IELTS có yêu cầu giọng Anh-Anh không | "IELTS is an international English test, not exclusively British or American." "In the Speaking test, you are free to speak in any standard English accent; examiners score intelligibility and pronunciation features, not your accent." → **IELTS không yêu cầu Anh-Anh.** |
| IDP — IELTS Speaking accent | https://ielts.idp.com/prepare/article-does-ielts-speaking-assess-your-accent | Đối chiếu | "You don't need to hide or change your natural accent... What matters more is clarity." |
| ETS — TOEIC Setting Global Communication Standards | https://www.ets.org/pdfs/toeic/toeic-setting-global-communication-standards.pdf | TOEIC có yêu cầu giọng Anh-Mỹ không | TOEIC "do[es] not assess how closely test takers approximate 'native-speaker' abilities... nor do they emphasize particular varieties of English, such as 'American English' or 'British English' only." Phần Nghe dùng giọng Mỹ, Anh, Canada, Úc (từ đợt đổi mới 2006; TOEIC cổ điển chỉ có giọng Mỹ). → **TOEIC không yêu cầu Anh-Mỹ.** |

### Quy ước bên thứ ba (KHÔNG phải tài liệu chính thức — ghi rõ khi dùng)

| Nguồn | Nói gì | Dùng ở đâu |
|---|---|---|
| Taalhammer — How Pronunciation Assessment Works | "A sound below 80 on Azure's 0–100 scale counts as wrong; Azure itself flags a word as mispronounced below 60, and recommends setting thresholds to fit the learner, more leniently for children." | Hỗ trợ neo dải 60–80 cho điểm tổng. |
| SpeakSmart | "Above 80 is generally intelligible. 60–80 means the listener can mostly understand but might notice something. Below 60 means specific phonemes are pulling your overall score down." | Hỗ trợ neo dải 60–80 cho điểm tổng. |
| Skill mapping IELTS (bên thứ ba) | PronScore ≥ 0,90 → band 8–9 gần bản ngữ; 0,80–0,89 → 7–7,5; 0,65–0,79 → 6–6,5 "Generally intelligible, some errors"; 0,50–0,64 → 5–5,5; 0,35–0,49 → 4–4,5; < 0,35 → < 4; gắn cờ từ có accuracy < 0,70. | Hỗ trợ neo total 0,70 ≈ band 6 "generally intelligible". |
| Blog app ngôn ngữ | Màu xanh ≥ 80, vàng 60–79, đỏ < 60. | Giữ nguyên màu hiển thị từng âm vị của trang (xanh ≥ 80%, vàng 50–79%, đỏ < 50%) — khớp ngữ nghĩa `prob` (0,5 = biên chấp). |

## 2. Số liệu đo thật

Nguồn: `~/workspace/ielts-rebuild/scratch-pronunciada/results_*.json`
và `results_*_wasm.json` (mẫu FLEURS, 1 giọng bản ngữ mỗi thứ tiếng,
chấm bằng Python + WASM). Số thập phân dùng dấu phẩy theo quy ước
của Linh; trong code vẫn là dấu chấm.

### 2.1 Nói đúng (mẫu bản ngữ)

| | EN | ZH | KO |
|---|---|---|---|
| prob câu | 0,9926 | 0,9706 | 0,9729 (WASM 0,9700) |
| total | 0,8681 (WASM 0,8673) | 0,8084 (WASM 0,8072) | 0,8128 (WASM 0,8111) |
| accuracy / fluency | 0,9039 / 0,9296 | 0,9166 / 0,8065 | 0,8655 / 0,8339 |
| Từ đúng có prob thấp nhất | 0,9476 | **0,4816** ("在", âm ts 0,967 / aɪ 0,997) | 0,9615 |
| Âm vị đúng có prob thấp nhất | 0,9746 (WASM 0,9665) | 0,7800 (WASM 0,8047, âm k trong 图书馆) | **0,4239** (WASM 0,4214, âm k trong 똑같은, score 0,9146) |
| Âm vị đúng có phone score thấp nhất (thang Python 0–1) | 0,8220 | 0,7319 | 0,7969 |
| Thanh điệu ZH | — | 32 âm tiết, 7 âm tiết tone_prob < 0,5, thấp nhất 0,1476 (Python) / 0,1554 (WASM), **0 âm tiết < 0,10** | — |

### 2.2 Ca lỗi (cùng audio bản ngữ, đổi 1 chỗ trong target)

| Ca lỗi | Tín hiệu bắt được | Tín hiệu KHÔNG bắt được |
|---|---|---|
| EN river → Liver | Từ "Liver" prob **0,0276** (WASM 0,0282) | Âm l prob 0,8764 (đánh lừa); total 0,8511, prob câu 0,9797 (điểm cấp câu không bắt được) |
| ZH 孩 thanh 2 → 海 thanh 3 | tone_prob **0,0556**, nghe thanh 2 cần thanh 3 | Từ prob vẫn 0,900; total y hệt 0,8084 |
| KO 군대 → 군태 (ㄷ → ㅌ bật hơi) | Âm vị tʰ prob **0,0848** (Python; WASM 0,0887 — xem §7) | Từ prob vẫn 0,9604; total y hệt 0,8128; phone score (Python) 1,0000 |
| Nội dung sai hẳn (giọng EN chấm vào câu EN khác) | total **0,4898** / prob 0,0783 | — |

### 2.3 Phát hiện về thang điểm WASM (quan trọng — quyết định cổng nào dùng được)

- Per-phone `score` trong kết quả **WASM KHÔNG cùng thang Python 0–1**:
  WASM chạy ~1,0–2,0 (vd ð score 1,964; từ "Liver" score 8,0191).
  Thang này không có tài liệu công bố → **không dùng `score` làm cổng
  trong trình duyệt**. Cổng phone-score < 0,60 (thang Python) trong
  thiết kế ban đầu đã BỎ.
- `llr_sub` cũng không dùng được làm cổng: lỗi âm l là −9,84, nhưng âm
  ts đúng trong từ "在" của ZH là −12,59 (cực đoan hơn cả ca lỗi).
- Chỉ `prob`, `total`, `tone_prob` là tín hiệu cổng an toàn trong trình
  duyệt — đúng các trường trang đã đọc.

## 3. Quy tắc đạt đã chốt (áp cho cả 3 thứ tiếng)

**TRƯỢT (phải đọc lại) nếu bất kỳ điều nào sau đây:**

| # | Cổng | Ngưỡng | Lý do + nguồn |
|---|---|---|---|
| (a) | Từ — xác suất chấp nhận của từ | word prob **< 0,20** | Bắt được Liver 0,028; cho qua mọi từ đúng (thấp nhất 0,4816 ZH). Khoảng quan sát: lỗi 0,028 → đúng thấp nhất 0,482; 0,20 nằm trong khoảng, ~7× trên lỗi, ~2,4× dưới từ đúng thấp nhất. Xa dưới 0,5 (biên chấp chuyên gia theo Pronunciada README) vì bài luyện chỉ nên trượt lỗi rõ, không trượt giọng: B1 cho phép thỉnh thoảng phát âm sai + giọng nước ngoài rõ; chính Pronunciada ghi 2,7% từ bản ngữ < 0,6. |
| (b) | Âm vị — xác suất chấp nhận của âm | phone prob **< 0,20** | Bắt được KO tʰ 0,085; cho qua mọi âm đúng (thấp nhất 0,4214 KO). Trung điểm hình học của khoảng quan sát (0,085 → 0,424) ≈ 0,19, làm tròn 0,20. |
| (c) | Điểm tổng | total **< 0,70** | Cho qua mọi câu đúng (thấp nhất 0,8072 ZH); chặn nội dung sai hẳn (0,490). 0,70 nằm giữa dải 60–80 "đa số hiểu được" của quy ước Azure (bên thứ ba) và ≈ band 6 IELTS "generally intelligible" theo mapping bên thứ ba. Cổng (a)(b) mới là bộ phát hiện lỗi thật, nên điểm tổng cố tình thấp hơn mốc cũ 0,75 để cho người học có giọng chỗ thở. |

**Thanh điệu ZH — chỉ gợi ý, không bao giờ chặn:**
tone_prob < **0,10** → hiện "Thanh điệu có thể chưa đúng — nghe lại
mẫu" (kèm âm tiết, thanh nghe được, thanh cần). Lý do: nói đúng có
0 âm tiết < 0,10 (thấp nhất 0,1476/0,1554) trong khi âm tiết lỗi là
0,0556 — nhưng tone_prob không ổn định: cùng một audio, âm tiết 子
chấm 0,4318 với target đúng và 0,0904 với target đã đổi. Vì vậy thanh
điệu không bao giờ được làm cổng chặn.

**Fluency: chỉ hiển thị, không làm cổng** (đọc ngắt quãng là kỹ năng
khác với phát âm đúng âm).

**Màu từng âm vị giữ nguyên:** xanh ≥ 80%, vàng 50–79%, đỏ < 50% —
khớp ngữ nghĩa `prob` (0,5 = biên chấp).

**Luồng giữ nguyên:** đọc lại thoải mái cho tới khi đúng mới qua;
nút "Bỏ qua" luôn mở, bỏ qua không ✓, không XP, không mở khóa âm sau.

### Mốc cũ 0,75 sai ở đâu

- Cho cả 3 ca lỗi qua: Liver total 0,8511; ZH 0,8084; KO 0,8128 —
  đều ≥ 0,75.
- Không có cơ sở trong tài liệu Microsoft: số 0,75 trong docs là
  ngưỡng tin cậy phát hiện ngắt câu, không phải mốc đạt phát âm.
- Một số duy nhất không phân biệt được lỗi âm cụ thể và lỗi nội dung.

## 4. Target giọng — sửa tiền đề sai của brief

Brief ban đầu ghi "IELTS dùng tiếng Anh Anh; TOEIC dùng tiếng Anh Mỹ"
như cơ sở chuẩn quốc tế. **Sai.** IELTS không yêu cầu Anh-Anh
(British Council, IDP — xem §1) và TOEIC không yêu cầu Anh-Mỹ
(ETS — xem §1); cả hai chỉ chấm độ hiểu được, chấp nhận mọi giọng
chuẩn.

Quyết định giữ nguyên trên trang thử:

- Track IELTS/EN dùng target **Anh-Anh (không -r)**; TOEIC dùng
  target **Anh-Mỹ** — vì đó là **chuẩn dạy đã chốt của web** (EN
  en-GB; TOEIC IPA Mỹ), KHÔNG phải yêu cầu của kỳ thi.
- Footer trang ghi rõ điều này (xem §5) để không ai hiểu lầm là
  yêu cầu của IELTS/TOEIC.
- Linh chưa xác nhận trực tiếp GB vs US; quyết định này đứng trên
  chuẩn dạy đã có của web.

## 5. Thay đổi code (chỉ `test-page-hf/test.html`, KHÔNG sửa test-page/ gốc, KHÔNG động web live)

- `const PASS_TOTAL = 0.75;` → 4 hằng:
  `GATE_WORD_PROB = 0.20`, `GATE_PHONE_PROB = 0.20`,
  `GATE_TOTAL = 0.70`, `GATE_TONE_HINT = 0.10` (kèm chú thích giải
  thích ngữ nghĩa `prob`, vì sao bỏ mốc 0,75, neo CEFR B1, cảnh báo
  thang `score` WASM không dùng được).
- `passProvisional` → `checkPass(result)` trả
  `{ passed, reasons[], toneHints[] }` (tối đa 2 lý do; gợi ý thanh
  điệu khi tone_prob < 0,10 và thanh nghe ≠ thanh cần). `passProvisional`
  giữ lại làm wrapper trả `checkPass(result).passed` (nút qua câu vẫn
  dùng nó, không đổi logic luồng).
- `showResult`: đạt → "✔ Đạt: nghe hiểu được — các từ đều đúng, không
  có âm sai rõ. (Mốc hiệu chỉnh theo chuẩn quốc tế 11/12/2026, xem cuối
  trang.)" + dòng gợi ý thanh điệu nếu có; chưa đạt → "Chưa đạt:
  <lý do> — đọc lại thoải mái, không bị trừ gì."
- Footer mới: ghi quy tắc 4 cổng, neo CEFR B1 "generally intelligible",
  target giọng Anh-Anh (IELTS) / Anh-Mỹ (TOEIC) là chuẩn dạy của web
  chứ không phải yêu cầu kỳ thi, bỏ qua không ✓/XP/mở khóa.
- Thêm `runCalibtest()` + cờ `?calibtest=1` (chỉ chạy khi có tham số,
  không ảnh hưởng đường dùng thật).

## 6. Kiểm chứng `?calibtest=1` (11/12/2026, headless Chrome 156 qua CDP, serve HTTP cục bộ 8901, zip HF serve cục bộ qua `?zipUrl=`)

| # | Ca | Kỳ vọng | Kết quả đo | Kết luận |
|---|---|---|---|---|
| 1 | EN câu mẫu đúng (file) | Đạt | total 0,8984; min word prob 0,9816; min phone prob 0,9863; 0 gợi ý | OK |
| 2 | ZH câu mẫu đúng (file) | Đạt | total 0,8072; min word prob 0,4816 ("在"); min phone prob 0,8047; 0 gợi ý | OK |
| 3 | KO câu mẫu đúng (file) | Đạt | total 0,8111; min word prob 0,9615; min phone prob 0,4214; 0 gợi ý | OK |
| 4 | Nội dung sai hẳn (giọng EN chấm câu EN khác) | Trượt | total 0,4898; lý do "điểm tổng 49% (cần ≥ 70%)" + "từ “how” chưa đúng (0%)"; nút qua câu tắt | OK |
| 5 | EN Liver thật (audio FLEURS + target đổi river → Liver) | Trượt | total 0,8477; Liver word prob 0,0282; lý do "từ “Liver” chưa đúng (3%)"; nút tắt | OK |
| 6 | ZH sai thanh điệu thật (target đổi 孩 thanh 2 → 海 thanh 3) | Đạt + gợi ý | total 0,8072; tone_prob 0,0553, nghe thanh 2 cần thanh 3; gợi ý hiện trong DOM; nút mở | OK |
| 7 | KO sai bật hơi thật (target tái tạo bằng phones_for, đổi 군대 → 군태) | Trượt | total 0,8095; tʰ phone prob 0,0887; lý do "âm /tʰ/ trong “군태” chưa đúng (9%)"; nút tắt | OK |
| 8 | Tổng hợp Liver (word prob 0,0276) qua đúng `checkPass`/`showResult` | Trượt | Trượt, lý do "từ “Liver” chưa đúng (3%)" | OK |
| 9 | Tổng hợp ZH "在" (word prob 0,4816) | Đạt | Đạt, 0 gợi ý | OK |
| 10 | Tổng hợp KO k (phone prob 0,4239) | Đạt | Đạt, 0 gợi ý | OK |
| 11 | Tổng hợp gợi ý thanh điệu (tone_prob 0,0556) | Đạt + gợi ý | Đạt, gợi ý hiện trong DOM | OK |

**11/11 ca OK. 0 lỗi console, 0 fetch lỗi.**

### Bài học trong lúc kiểm — sửa tay target KO làm sai hẳn kết quả

Lần chạy đầu ca KO (số 7) TRƯỢT kiểm: tʰ prob ra **0,2776** (qua cổng
0,20) thay vì ~0,08 như Python đo. Nguyên nhân là cách dựng target:
sửa tay phone `t` → `tʰ` trong target có sẵn giữ lại `alts: [["d",
-0.3]]` và `tense: false` của phone cũ — audio thật chứa /t/ (ㄷ
lenis, gần [d]) nên model giải thích được qua alt "d" rẻ, điểm tʰ
tăng. Target tái tạo đúng bằng `phones_for` trên câu đã đổi cho phone
ㅌ là `alts: [["t", -1.0]]`, `tense: null` → tʰ prob 0,0848 (Python)
và 0,0887 (WASM). Đã sửa harness dùng target tái tạo đúng
(file tạm `samples/ko_aspiration.target.json`, đã xóa sau kiểm).
Bài học: **target lỗi phải tái tạo bằng đúng `phones_for`, không sửa
tay từng phone** — alts/tense của phone ảnh hưởng trực tiếp tới điểm.
(Ca EN Liver và ZH thanh điệu sửa tay vẫn khớp Python vì phone liên
quan không có alt/tense khác biệt.)

### File tạm dùng cho kiểm (đã xóa sau kiểm, KHÔNG có trong bộ đẩy)

- `samples/en_fleurs.wav` (359.084 byte, md5
  `e9b5a223c7dd6e445f810e9c00c83319`) + `samples/en_fleurs.target.json`
  (14.960 byte) — lấy từ gói `pronunciada-browser.zip`.
- `samples/ko_aspiration.target.json` (15.333 byte) — tái tạo bằng
  `phones_for` trên câu KO đã đổi 군대 → 군태; đã đối chiếu: ngoài từ
  군태, 16 từ còn lại giống hệt target gốc.

### Hồi quy sau sửa (cùng đợt, CDP)

- **Autotest** `?autotest=1`: EN 0,9926 / 0,8984 / 0,9197; ZH 0,9706 /
  0,8072 / 0,9166; KO 0,9700 / 0,8111 / 0,8655 — y hệt bản trước sửa
  tới 4 chữ số; cổng âm chặn đúng (total 0,4898); bỏ qua + đọc lại đúng;
  0 lỗi console, 0 fetch lỗi.
- **Racetest** `?racetest=1`: 4/4 chuỗi hai chiều (en→zh→en, zh→en→zh,
  en→ko→en, ko→en→ko) ổn định đúng ngôn ngữ cuối; cổng tải lại đúng gói
  chấm được (prob 0,9926 / total 0,8984); 0 lỗi console, 0 fetch lỗi.
- **Mictest** `?mictest=1` (mic giả): chấm prob 0,8111 / total 0,7911,
  7 từ, cổng qua câu MỞ; 0 lỗi console, 0 fetch lỗi. (Điểm qua mic giả
  dao động giữa các lần chạy 0,70–0,81 — hiện tượng đã biết: MediaRecorder
  mã hóa lại + file fake-audio bị lặp; điểm chấm file trực tiếp mới là
  mốc ổn định.)
- **Metertest** `?metertest=1` (mic giả, mẫu có khoảng lặng): 0 lần hiện
  "quá nhỏ" sai trong 45 mẫu; 2 mẫu đầu hiện "đang nghe…" (chặn cảnh báo
  sớm hoạt động); sau dừng ghi "Đã dừng ghi.", kết luận đỉnh −4,2 dBFS ·
  RMS −20,8 dBFS · cắt đỉnh 0,0% "✓ Mức thu ổn"; 0 lỗi console, 0 fetch lỗi.
- Lưu ý harness: lần chạy metertest đầu qua `cdp-run.js` (không có cờ
  mic giả) cho kết quả giả — nút Chấm điểm không bật, diag rỗng — vì
  Chrome không có mic. Đã chạy lại đúng bằng `cdp-mic.js` (cờ fake-audio)
  mới kết luận. Output `cdp-run.js` có dòng `TITLE:` ở đầu; phải tách
  JSON từ đúng vị trí mới đọc được.

## 7. Chưa có chuẩn quốc tế / chưa kiểm được

- **Không có ngưỡng đạt khuyến nghị chính thức** từ Pronunciada hay
  Microsoft. Các số 0,20 / 0,70 / 0,10 là suy ra từ dữ liệu đo thật +
  neo CEFR B1 + quy ước bên thứ ba (ghi rõ nguồn từng số ở §3). Đây là
  **mốc hiệu chỉnh lần 1** — có thể phải chỉnh sau khi có bản ghi người
  học thật.
- Chỉ 1 giọng bản ngữ mỗi thứ tiếng + 3 ca lỗi dựng sẵn; chưa có bản
  ghi người học thật. Cần gửi bộ 8 câu cho lớp IELTS 0–3 để kiểm lại
  ngưỡng (file `~/workspace/ielts-rebuild/scratch-pronunciada/NHO_HOC_VIEN_DOC_MAU.md`
  đã chuẩn bị từ đêm 10/12).
- Lỗ hổng đã biết: một âm sai nằm trong một từ dài mà word prob vẫn
  ≥ 0,20 thì cổng prob không bắt được (chưa có ca quan sát). Xem lại
  khi có bản ghi học viên.
- Thang `score` của WASM không có tài liệu (1,0–2,0) và `llr_sub`
  không dùng được làm cổng (xem §2.3).
- Điện thoại thật của Linh (tốc độ, heap WASM, mic thật, Safari/Firefox);
  tiếng Hàn trên người học thật; giọng Anh-Anh thật (mẫu GB hiện tại là
  giọng máy Google TTS).
