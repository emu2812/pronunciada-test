# Hiệu chỉnh ngưỡng "đạt" — Trang thử chấm phát âm Pronunciada (v2)

Ngày: 11/12/2026. Lệnh gốc: Linh 09:53 11/12/2026 — "Tự hiệu chỉnh theo
quốc tế sao cho cực chuẩn". Bổ sung bắt buộc: bộ ca kiểm đối chiếu ELSA
xong 10:19 11/12/2026 (`~/workspace/ielts-rebuild/scratch-v292/elsa-check/
REPORT_ELSA.md`, 90 ca) kết luận cổng v1 KHÔNG ĐẠT mức ELSA — v2 này
đối chiếu trực tiếp trên bộ ca đó, và sửa lại cả những quyết định v2-nháp
đã chốt trước khi có báo cáo ELSA (xem §3.4: hai quyết định bị đảo ngược).

## VERDICT — ĐỌC 30 GIÂY

| | Cổng v1 | Cổng v2-final (chỉ chấm 1 lần) | v2 + chấm đối chiếu (đề xuất cho web) |
|---|---|---|---|
| Lỗi sót (43 ca lỗi ELSA) | 37/43 = **86,0%** | 30/43 = **69,8%** | 9/43 = **20,9%** |
| Báo sai (46 ca đúng) | 0/46 | 0/46 | 3/46 = **6,5%** |
| EN lỗi sót | 16/16 = 100% | 16/16 = 100% | 3/16 (personal, effect, sent-think) |
| ZH lỗi sót | 8/11 = 72,7% | 1/11 = 9,1% | 0/11 |
| KO lỗi sót | 13/16 = 81,3% | 13/16 = 81,3% | 6/16 (asp-da/ba, tense-ga/da, gamsa, annyeong) |

**Kết luận trung thực: cổng v2-final (chấm 1 lần) VẪN KHÔNG đạt mức
"chấm như ELSA".** Nó chỉ sửa được tiếng Trung (nhờ cổng chặn thanh
điệu). Lỗi hướng A ở tiếng Anh và tiếng Hàn — đúng kiểu lỗi của học
viên thật — vẫn qua cổng gần như toàn bộ. Muốn bắt được các lỗi đó
phải dùng **chấm đối chiếu (contrastive, §4)**: chấm cùng audio với cả
target đúng và target "nói thật" rồi so sánh. Kết hợp cổng tuyệt đối +
cổng thanh điệu + chấm đối chiếu thì sót còn 9/43, báo sai 3/46 — tốt
hơn hẳn nhưng vẫn chưa phải "ngang ELSA", và chấm đối chiếu CHƯA có
trong `checkPass` hiện tại (cần bảng cặp tối thiểu + chấm 2 lần — việc
của coordinator web v292+, xem §9). **KHÔNG đẩy v292 với cổng v1 rồi
gọi là "chấm như ELSA"; cũng không gọi cổng v2-final là "ngang ELSA".**
Mọi câu chữ trên web về chấm phát âm chỉ nói "máy ước lượng".

## 1. Nguồn đã đọc

| Nguồn | Dùng cho quyết định nào | Kết quả chính |
|---|---|---|
| Pronunciada — README (Hugging Face `kimitonatsu/pronunciada`) | Ý nghĩa `prob`; có ngưỡng khuyến nghị không | `prob` là xác suất chấp nhận từ calibrator fit trên speech chấm bởi chuyên gia; 0,5 = biên chấp/đánh trượt theo chuẩn chuyên gia. **Không có ngưỡng đạt khuyến nghị.** Hạn chế: "A native English speaker's words are marked down a little more often than by Azure. 2.7% of them score below 0.6". Bằng chứng người học thật chỉ có ở 6/10 thứ tiếng (EN, ZH, ES, DE, FR, IT); KO chỉ có native + Common Voice do tình nguyện viên chấm (yếu hơn). Benchmark so với Azure: Pronunciada 0,788 vs Azure 0,681 (đồng thuận với chuyên gia). |
| Pronunciada — `docs/DESIGN.md` | Cách điểm được tính | Đã đọc để hiểu `prob`/`score`/`llr_sub`. |
| Microsoft Learn — Azure Pronunciation Assessment | Thang điểm 0–100 có mốc đạt chính thức không | **Không công bố ngưỡng đạt.** Số 0,75 duy nhất trong tài liệu là ngưỡng tin cậy phát hiện ngắt câu — KHÔNG phải mốc đạt phát âm. |
| CEFR — Phonological Control (Companion Volume 2020) | Neo định tính cho "đạt" | B1: "Pronunciation is generally intelligible. Can approximate intonation and stress at both utterance and word levels. Accent is usually influenced by other language(s) he/she speaks." → Neo đạt = **B1 "nghe hiểu được"** (hiểu được dù còn giọng nước ngoài, thỉnh thoảng phát âm sai), KHÔNG phải nói như bản ngữ. |
| British Council / IDP (IELTS accent); ETS (TOEIC) | IELTS/TOEIC có yêu cầu giọng không | IELTS không yêu cầu Anh-Anh; TOEIC không yêu cầu Anh-Mỹ; cả hai chỉ chấm độ hiểu được. Target Anh-Anh (IELTS) / Anh-Mỹ (TOEIC) trên trang là **chuẩn dạy đã chốt của web**, không phải yêu cầu kỳ thi. |
| REPORT_ELSA.md + cases.json (90 ca) — `scratch-v292/elsa-check/` | Đối chiếu v2 trên lỗi hướng A thật | Xem §2.3 — đây là bằng chứng chính của v2-final, thay thế bằng chứng hướng B của v1/v2-nháp. |
| Nghiên cứu Pronunciada DESIGN + Azure + ELSA EPS + GOP (báo cáo subagent 09:57 11/12) | Khung lý thuyết | `prob` ở strictness 0,5 nội suy P(lenient ok) và P(strict ok); calibrator KO/ZH chuyển từ EN + bias riêng từng tiếng; KO có identity factor, ZH có char-score (AUC 0,87 vs word prob 0,81 với lỗi thanh); Azure PronScore là trung bình có trọng số (Accuracy 40–60%), không có mốc đạt, chỉ có 0,75 là tin cậy phát hiện ngắt; ELSA EPS: B1 bắt đầu 50/100, B2 63/100; không có ngưỡng per-phoneme nào được ELSA/Speechace/SpeechSuper công bố. GOP literature: ngưỡng per-phone qua EER là chuẩn; không có ngưỡng chung. Lỗi điển hình của người Việt: bỏ phụ âm cuối, /θ ð/→/t d/, /ɪ–iː/, ZH thanh 4 khó nhất + sandhi thanh 3, KO lỏng thay căng/bật hơi + /l/ cuối → /n/. |

### Quy ước bên thứ ba (KHÔNG phải tài liệu chính thức — ghi rõ khi dùng)

| Nguồn | Nói gì | Dùng ở đâu |
|---|---|---|
| Taalhammer | "A sound below 80 on Azure's 0–100 scale counts as wrong; Azure itself flags a word as mispronounced below 60, and recommends setting thresholds to fit the learner, more leniently for children." | Hỗ trợ neo dải 60–80 cho điểm tổng. |
| SpeakSmart | "Above 80 is generally intelligible. 60–80 means the listener can mostly understand but might notice something. Below 60 means specific phonemes are pulling your overall score down." | Hỗ trợ neo dải 60–80 cho điểm tổng. |
| Skill mapping IELTS (bên thứ ba) | PronScore ≥ 0,90 → band 8–9; 0,80–0,89 → 7–7,5; 0,65–0,79 → 6–6,5 "Generally intelligible, some errors"; 0,50–0,64 → 5–5,5. | Hỗ trợ neo total 0,70 ≈ band 6 "generally intelligible". |

## 2. Số liệu đo thật

Số thập phân dùng dấu phẩy theo quy ước của Linh; trong code vẫn là dấu chấm.

### 2.1 v1 — mẫu bản ngữ FLEURS + 3 ca lỗi dựng sẵn (giữ làm lịch sử)

| | EN | ZH | KO |
|---|---|---|---|
| prob câu | 0,9926 | 0,9706 | 0,9729 (WASM 0,9700) |
| total | 0,8681 (WASM 0,8673) | 0,8084 (WASM 0,8072) | 0,8128 (WASM 0,8111) |
| Từ đúng có prob thấp nhất | 0,9476 | **0,4816** ("在") | 0,9615 |
| Âm vị đúng có prob thấp nhất | 0,9746 (WASM 0,9665) | 0,7800 (WASM 0,8047) | **0,4239** (WASM 0,4214, âm k trong 똑같은) |
| Thanh điệu ZH | — | 32 âm tiết, 7 âm tiết tone_prob < 0,5, thấp nhất 0,1476 / 0,1554 (WASM), **0 âm tiết < 0,10** | — |

Ca lỗi v1 (cùng audio bản ngữ, đổi 1 chỗ trong target — **hướng B**):
EN river → Liver (từ prob 0,0276); ZH 孩 thanh 2 → 海 thanh 3
(tone_prob 0,0556); KO 군대 → 군태 (tʰ prob 0,0848 Python / 0,0887
WASM); nội dung sai hẳn (total 0,4898).

### 2.2 v2-nháp — TTS + ca lỗi ngược chiều (giữ làm lịch sử; hai kết luận đã bị đảo ngược ở §3.4)

- 73 ca TTS đúng/sai + 10 ca ngược chiều + FLEURS (722 âm vị đúng).
  Cổng v2-nháp: từ 0,20; âm EN/ZH 0,20, KO 0,30; tổng 0,70; cổng điểm
  âm EN (score thang Python < 0,60); gợi ý thanh điệu 0,05.
- Bằng chứng v2-nháp (đều là **hướng B** — audio đúng, target sai):
  Liver 'l' score 0,53; tink 't' 0,55; probably 'æ' 0,38; interesting
  'ɛ' 0,59 (cổng prob đều lọt); dal→tal tʰ prob 0,221 (qua 0,20, trượt
  0,30); âm đúng thấp nhất: EN 0,97 / ZH 0,92 / KO 0,42 (prob),
  EN 0,73 / ZH 0,73 / KO 0,543 (score thang Python).
- Ánh xạ thang `score`: WASM score/2 ≈ Python score, lệch tối đa 0,027
  trên 245 âm vị đúng + âm lỗi 'l' (trung bình 0,001) — ánh xạ ổn định,
  nhưng cổng score không tách được lỗi hướng A (xem §2.3) nên đã bỏ.

### 2.3 Đối chiếu ELSA — bộ 90 ca (43 lỗi hướng A + 46 đúng/control/FLEURS + 1 invalid)

Nguồn: `scratch-v292/elsa-check/REPORT_ELSA.md` + `cases.json` (số thô
Python + CDP từng ca). Audio edge-tts (EN `en-GB-RyanNeural`, ZH
`zh-CN-XiaoxiaoNeural`, KO `ko-KR-SunHiNeural`) + 4 mẫu FLEURS gốc.
Target tái tạo bằng đúng `phones_for`, EN strip `ɹ`. **Hướng A (mặc
định): audio = từ/câu SAI đọc lên, target = từ/câu ĐÚNG (đúng kiểu lỗi
của học viên). Hướng B: audio đúng, target đổi 1 chỗ.**

#### 2.3.1 Cổng v1 trên bộ này: sót 37/43 = 86,0%, báo sai 0/46

| Ngôn ngữ | Lỗi sót | Báo sai |
|---|---|---|
| EN | 16/16 = 100% | 0/19 |
| ZH | 8/11 = 72,7% | 0/12 |
| KO | 13/16 = 81,3% | 0/15 |
| **Tổng** | **37/43 = 86,0%** | **0/46 = 0%** |

Ca lỗi trong từ dài: sót 16/18 = 88,9%. 6 ca bắt được duy nhất: 3 ca
KO hướng B (tʰ 0,009–0,030) + 2 ca ZH đơn âm tiết qua cổng từ (妈
0,084–0,096) + 1 ca ZH dài qua cổng phone (ʈʂ 0,139 — bắt nhầm cơ chế,
lỗi thực chỉ là thanh điệu).

#### 2.3.2 Phát hiện chính — bất đối xứng hướng A / hướng B

Cùng một cặp lỗi, đổi chiều thì kết quả đảo ngược:

| Cặp | Hướng A: audio SAI, target ĐÚNG (lỗi học viên thật) | Hướng B: audio ĐÚNG, target SAI |
|---|---|---|
| KO 군대/군태 | t prob **0,557** → SÓT | tʰ prob **0,017** → BẮT |
| KO 다/타 (trong câu) | t prob **0,948** → SÓT | tʰ prob **0,030** → BẮT |
| KO 군대/군태 (trong câu) | t prob **0,715** → SÓT | tʰ prob **0,009** → BẮT |
| EN pronunciation | oʊ 0,939 / aʊ 0,588 → SÓT cả 2 chiều | — |
| ZH 买/卖 (trong câu) | tone 0,014 → SÓT (hint-only) cả 2 chiều | — |

Giải thích: target phone lenis (`t`/`k`/`p` của ㄷ/ㄱ/ㅂ) **chấp nhận
cả audio bật hơi** (alts của phone lenis + bản chất âm học: [tʰ] vẫn
gần [t]), trong khi target phone bật hơi (`tʰ`) **từ chối mạnh audio
lenis**. Hiệu chỉnh v1 chỉ dựa trên ca hướng B nên cổng phone 0,20 bắt
được đúng chiều đó — còn chiều lỗi thật của học viên thì cổng mù. Đây
là điểm mù nghiêm trọng nhất của v1: **nó được hiệu chỉnh trên chiều
ngược với lỗi thật**. Mọi ngưỡng v2-final đều kiểm trên ca hướng A.

#### 2.3.3 Chỉnh ngưỡng đơn thuần KHÔNG tách được lỗi khỏi đúng

| Tín hiệu | Ca lỗi (sai) | Ca đúng (thấp nhất) | Kết luận |
|---|---|---|---|
| Phone prob của âm sai | 0,51–1,00 (EN/KO hướng A) | đúng thấp nhất: KO ʃ **0,25** (ko-s-weather), KO k **0,42** (FLEURS) | Ngưỡng phone 0,60 sẽ oan 2 ca đúng KO mà chỉ bắt thêm được 4 ca lỗi mới (tổng 8/43) |
| Word prob của từ sai | 0,42–1,00 | đúng thấp nhất: KO 한국 **0,39** (ko-ctl-hanguk), ZH 在 **0,48** | Ngưỡng word 0,50 sẽ oan 2 ca đúng mà chỉ bắt thêm được 1 ca lỗi mới (en-sent-pron 0,42) |
| Total | lỗi 0,79–0,90 | đúng 0,75–0,90 | Chồng lấn hoàn toàn, không ngưỡng nào tách được |

Ngữ cảnh câu KHÔNG cứu được cổng: 4/4 ca EN trong câu sót, 3/3 ca ZH
trong câu sót, 2/4 ca KO trong câu sót (2 ca bắt được đều là hướng B).
Thậm chí `en-sent-think` (audio "sink" trong câu) cho θ prob **0,989**
— gần như hoàn hảo — trong khi đứng riêng cho θ 0,672.

#### 2.3.4 Thanh điệu ZH: tín hiệu có, cổng v1 không dùng

10/11 ca lỗi ZH có tone_prob rất thấp (**0,002–0,028**); ca còn lại
`zh-tone-ma1to3` là 0,135. Ngược lại, 3 ca đúng cũng có tone_prob thấp
(0,048–0,072) nhưng đều trên 0,03 (xem §3.3). Ca đúng gần cổng nhất:
`zh-s-nihao` tone 0,048; `zh-ctl-lib` 0,071; `zh-s-lib` 0,069.

#### 2.3.5 Cổng điểm âm (score gate) trên hướng A: bắt 0 ca

Chấm lại toàn bộ 90 ca bằng Python, lưu full per-phone score
(`v2-work/elsa_py_full.json`, script `v2-work/analyze_elsa_v2.py`):

| Ngôn ngữ | Âm lỗi: min score thấp nhất (thang Python) | Âm đúng: min score thấp nhất | Cổng 0,60 bắt được |
|---|---|---|---|
| EN | 0,613 (en-min-light) — các ca còn lại 0,632–0,982 | 0,764 (en-ctl-pronunciation) | **0/16** (0,65 bắt 2/16, 0,70 bắt 4/16, 0 báo sai) |
| ZH | 0,918 | 0,732 (zh-fleurs) | **0/11** ở mọi ngưỡng ≤ 0,70 |
| KO | 0,684 (ko-long-daehan) | **0,473** (ko-ctl-hanguk) | **0/16** ở 0,60; mọi ngưỡng ≥ 0,50 đều báo sai ko-ctl-hanguk |

`llr_sub`/`peak_post` (Python `features`, WASM không có): lỗi âm l
(llr_sub −9,84) còn thấp hơn âm ts đúng trong "在" (−12,59) — không
dùng được làm cổng; đã kiểm ở v1.

#### 2.3.6 Chấm đối chiếu (contrastive) — tín hiệu duy nhất tách được hướng A

Cùng audio, chấm 2 lần: target đúng và target "nói thật" (phones_for
của audio_text; với control thì target đối là audio_text của ca lỗi
ghép cặp). Luật W|P>0: TRƯỢT nếu P(từ alt) > P(từ đích) HOẶC P(âm alt)
> P(âm đích) ở vị trí khác nhau duy nhất. Script
`v2-work/analyze_elsa_v2.py` + `analyze_elsa_v2b.py`; số đầy đủ
`v2-work/elsa_contrastive.json` + `elsa_contrastive_full.json`.

| Luật (Python, 43 lỗi + 32 cặp control) | Bắt lỗi | Báo sai control |
|---|---|---|
| W: diff_word > 0 | 29/43 | 3/32 |
| P: diff_phone > 0 (căn đúng vị trí) | 16/43 | 1/32 |
| **W\|P: word > 0 HOẶC phone > 0** | **30/43** | **3/32** |
| W\|P margin 0,05 | 25/43 | 1/32 |
| W\|P margin 0,10 | 23/43 | 1/32 |

Kết hợp cổng tuyệt đối v2 + cổng thanh điệu + contrastive W|P>0:
**sót 9/43 = 20,9%, báo sai 3/46 = 6,5%** (tính trên số thô CDP cho
cổng tuyệt đối + Python cho contrastive).

9 ca vẫn sót sau khi kết hợp: en-long-personal, en-long-effect,
en-sent-think, ko-asp-da, ko-asp-ba, ko-tense-ga, ko-tense-da,
ko-long-gamsa, ko-long-annyeong. 3 ca báo sai: en-ctl-full,
en-ctl-pronunciation, ko-ctl-hanguk.

Giới hạn của contrastive:
- KO bật hơi/căng đơn âm tiết hướng A **không tách được bằng bất kỳ
  tín hiệu nào của mô hình này** trên audio TTS: ko-asp-da/ba
  diff_word ≈ 0 (−0,009/−0,002), diff_phone −0,61/−0,63 (âm — mô hình
  thích phone lenis /t/ hơn cả khi audio là /tʰ/); ko-tense-ga/da
  diff ≈ 0. Có thể do giọng TTS bật hơi yếu, hoặc calibrator KO khoan
  dung với lenis — chỉ bản ghi học viên thật mới trả lời được.
- en-sent-think: diff_word −0,034, diff_phone −0,002 — trong câu, mô
  hình gần như không phân biệt được sink/think (θ 0,989).
- 3 ca ZH từ dài (zh-sent-lib, zh-long-lib, zh-long-nihao) không căn
  được từ để tính diff_word (phones_for tách từ khác nhau: 图书馆 1 từ
  nhưng 图书惯 2 từ) — nhưng cả 3 đều bị cổng thanh điệu bắt
  (tone_prob 0,011–0,024).
- Cặp pronunciation/pronounciation là artefact G2P (audio đúng
  "pronunciation" cho P(pronounciation) = 0,966 > P(pronunciation) =
  0,861 trong Python) — cặp này phải loại khỏi bảng đối chiếu hoặc sửa
  ở tầng G2P; đường WASM không tái hiện báo sai này (xem §6).

## 3. Quy tắc đạt v2-final (áp cho cả 3 thứ tiếng — chỉ chấm 1 lần)

**TRƯỢT (phải đọc lại) nếu bất kỳ điều nào sau đây:**

| # | Cổng | Ngưỡng | Lý do + nguồn | Bắt được trên bộ ELSA |
|---|---|---|---|---|
| (a) | Từ — xác suất chấp nhận của từ | word prob **< 0,20** | Như v1: bắt Liver 0,028; cho qua mọi từ đúng (thấp nhất 0,39 KO — cách cổng 2×). Xa dưới 0,5 (biên chấp chuyên gia) vì bài luyện chỉ nên trượt lỗi rõ (B1 cho phép thỉnh thoảng phát âm sai). | 2 ca (2 ZH đơn âm tiết) + ca Liver hướng B |
| (b) | Âm vị — xác suất chấp nhận của âm | phone prob **< 0,20** (cả 3 tiếng) | Như v1, đã hoàn KO 0,30 về 0,20 (xem §3.4). | 4 ca (3 KO hướng B tʰ 0,009–0,030 + 1 ZH ʈʂ 0,139) |
| (c) | Điểm tổng | total **< 0,70** | Như v1: chặn nội dung sai hẳn (0,49); ≈ band 6 IELTS "generally intelligible" theo mapping bên thứ ba. Không bắt được ca lỗi nào trong bộ ELSA (ca duy nhất total bắt được là ca invalid đã loại). Giữ làm lưới chặn nội dung sai hẳn. | 0 ca lỗi (chỉ ca invalid) |
| (d) | **Thanh điệu ZH — MỚI, cổng chặn** | tone_prob **< 0,03** (âm tiết nào, thanh nghe ≠ thanh cần) | Bắt 10/11 ca lỗi thanh điệu (0,001–0,028), 0 báo sai trên 12 ca đúng ZH (thanh đúng thấp nhất 0,048). Biên mỏng: lỗi cao nhất 0,028, đúng thấp nhất 0,048 — cần kiểm lại bằng bản ghi học viên thật. Ca zh-tone-ma1to3 (0,135) vẫn lọt — ghi rõ là giới hạn. | 10/11 ca lỗi ZH (trừ ma1to3) |

**Thanh điệu ZH — gợi ý mềm (không chặn):** 0,03 ≤ tone_prob < **0,05**
→ hiện "Thanh điệu nghe chưa rõ — nghe lại mẫu" (kèm âm tiết + thanh
cần, KHÔNG khẳng định "nghe thanh X" vì tone_heard sai cả với giọng
đúng: thanh 1 nghe thành 4, thanh 3 nghe thành 5). Trên bộ ELSA, 1/12
ca đúng ZH (zh-s-nihao, 0,048) vẫn bị gợi ý sai — chấp nhận được vì chỉ
là gợi ý, nhưng ghi rõ.

**Fluency: chỉ hiển thị, không làm cổng.**

**Màu từng âm vị giữ nguyên:** xanh ≥ 80%, vàng 50–79%, đỏ < 50% —
khớp ngữ nghĩa `prob` (0,5 = biên chấp).

**Luồng giữ nguyên:** đọc lại thoải mái cho tới khi đúng mới qua;
nút "Bỏ qua" luôn mở, bỏ qua không ✓, không XP, không mở khóa âm sau.

### 3.1 Hiệu năng v2-final trên bộ ELSA (chỉ chấm 1 lần)

| | Lỗi sót | Báo sai |
|---|---|---|
| EN | 16/16 = 100% | 0/19 |
| ZH | 1/11 = 9,1% (chỉ zh-tone-ma1to3) | 0/12 |
| KO | 13/16 = 81,3% | 0/15 |
| **Tổng** | **30/43 = 69,8%** | **0/46 = 0%** |

So với v1 (37/43 sót): v2-final chỉ cải thiện nhờ cổng thanh điệu ZH
(7 ca ZH). EN và KO hướng A gần như nguyên vẹn.

### 3.2 Mốc cũ 0,75 sai ở đâu (như v1, giữ nguyên)

- Cho cả 3 ca lỗi qua: Liver total 0,8511; ZH 0,8084; KO 0,8128 — đều
  ≥ 0,75. Không có cơ sở trong tài liệu Microsoft (0,75 là ngưỡng tin
  cậy phát hiện ngắt câu). Một số duy nhất không phân biệt được lỗi âm
  cụ thể và lỗi nội dung.

### 3.3 Vì sao chọn tone 0,03 (không phải 0,05)

Khoảng quan sát: lỗi cao nhất 0,028 (zh-long-zhongguo), đúng thấp nhất
0,048 (zh-s-nihao). Mọi ngưỡng trong (0,028; 0,048) cho kết quả giống
hệt trên bộ này (10/11 bắt, 0 báo sai). Chọn 0,03 — đầu dưới của
khoảng — vì cổng chặn thì biên an toàn phía báo sai quan trọng hơn phía
bắt lỗi (báo sai chặn học viên đúng; sót lỗi chỉ cho qua). Ngưỡng
0,05 + điều kiện word prob < 0,80 (đề xuất trong REPORT_ELSA.md §7.3)
cho kết quả tệ hơn: bắt 9/11 (zh-long-zhongguo word 0,85 > 0,80 nên
không chặn). Đã kiểm và loại.

### 3.4 Hai quyết định v2-nháp bị đảo ngược sau đối chiếu ELSA

1. **Cổng âm vị KO 0,30 → hoàn về 0,20.** Bằng chứng v2-nháp (hướng B):
   dal→tal tʰ 0,221, âm đúng KO thấp nhất 0,424 (FLEURS). Bằng chứng
   ELSA (hướng A): 0,30 không bắt thêm ca lỗi nào (t hướng A 0,56–
   0,95) mà báo sai 1 ca đúng (ko-s-weather, âm ʃ 0,252 < 0,30). Trên
   bộ ELSA, cổng 0,20 và 0,30 bắt cùng 3 ca KO hướng B; 0,30 thêm 1
   báo sai. → Hoàn về 0,20 cho cả 3 tiếng.
2. **Cổng điểm âm EN (score < 0,60 thang Python) → BỎ.** Bằng chứng
   v2-nháp (hướng B): Liver 'l' 0,53, tink 't' 0,55, probably 'æ'
   0,38, interesting 'ɛ' 0,59. Bằng chứng ELSA (hướng A): cổng 0,60
   bắt **0/16 EN, 0/11 ZH, 0/16 KO**; âm đúng KO thấp nhất 0,543
   (score) nên mọi ngưỡng ≥ 0,50 đều có nguy cơ báo sai KO. Hướng B
   không bao giờ xảy ra trên web thật (target luôn là từ đúng; audio
   mới là thứ sai) nên bằng chứng hướng B không có giá trị cho cổng
   này. → Bỏ hẳn khỏi `checkPass` (không giữ làm cổng phụ).

### 3.5 Lỗ hổng còn lại của v2-final (ghi rõ, không giấu)

- EN hướng A: mọi cặp tối thiểu (ship/sheep, think/sink, light/right,
  bad/bed, full/fool, pin/pen), mọi từ dài sai 1 âm vị, mọi ca trong
  câu — đều qua cổng (16/16).
- KO hướng A: mọi lỗi bật hơi/căng đơn âm tiết, mọi từ dài sai 1 phụ
  âm, 2/4 ca trong câu — đều qua cổng (13/16; 3 ca bắt được đều là
  hướng B).
- ZH: chỉ còn zh-tone-ma1to3 (thanh 1 → thanh 3, tone_prob 0,135).
- WASM và Python lệch nhau ở word prob: ca "Probabry" Python 0,554
  vs WASM 0,143 (lệch 0,41; báo cáo ELSA ghi lệch lớn nhất trên ca
  hợp lệ là 0,171). Mọi cổng phải kiểm trên đường WASM, không chỉ
  Python. Ngược lại, **chênh lệch contrastive (diff) giữa WASM và
  Python chỉ ~0,02** trên 12 ca harness (§6) — diff triệt tiêu sai số
  riêng của từng động cơ, nên contrastive đáng tin hơn cổng tuyệt đối
  khi chuyển sang đường web thật.

## 4. Chấm đối chiếu (contrastive) — đề xuất cho web v292+ (CHƯA có trong checkPass này)

### 4.1 Luật (đề xuất)

Với mỗi bài luyện có **cặp tối thiểu đã biết** (vd ship/sheep,
think/sink, light/right, 다/타, 군대/군태, 买/卖):
1. Chấm audio 2 lần bằng cùng scorer: lần 1 với target đúng, lần 2
   với target "nói thật" (từ/câu dễ nhầm — vd học viên hay đọc sheep
   thay ship thì target đối là "sheep").
2. Tính `diff_word` = P(từ alt | audio) − P(từ đích | audio) ở từ
   khác nhau đầu tiên (căn theo chỉ số từ; với ZH từ dài tách từ khác
   nhau thì dùng cổng thanh điệu thay cho diff_word).
3. Tính `diff_phone` = P(âm alt | audio) − P(âm đích | audio) ở vị trí
   âm khác nhau duy nhất (cắt tiền tố/hậu tố chung của 2 chuỗi phone;
   còn đúng 1 phone mỗi bên mới tính; các trường hợp khác = không xác
   định).
4. **TRƯỢT nếu diff_word > 0 HOẶC diff_phone > 0** (margin 0).
   Biến thể margin 0,05: bắt ít hơn (25/43 thay vì 30/43) nhưng báo
   sai còn 1/32 thay vì 3/32 (xem §2.3.6).

### 4.2 Bằng chứng

- Python (43 lỗi + 32 cặp control): W|P>0 bắt 30/43, báo sai 3/32.
  Kết hợp cổng tuyệt đối + cổng thanh điệu + W|P>0: **sót 9/43, báo
  sai 3/46**.
- WASM (harness `?calibtest=1` mục 5, 12 ca, §6): 9/9 ca lỗi đồng dấu
  với Python (6 bắt, 3 sót); control: chỉ 1/3 báo sai của Python được
  tái hiện (en-ctl-full), 2 ca còn lại WASM không báo sai
  (en-ctl-pronunciation: Python +0,105 → WASM −0,066;
  ko-ctl-hanguk: Python +0,009 → WASM 0,000). **Đường WASM báo sai ít
  hơn Python trên tập con này.**
- Chi phí: chấm 2 lần thay vì 1 (mỗi lần ~50–200 ms trên WASM theo đo
  harness; cần đo lại trên máy thật). Target đối phải có sẵn (tính
  trước bằng `phones_for`, lưu kèm target đúng — không gọi G2P trong
  trình duyệt).

### 4.3 Quy tắc bảng cặp (bắt buộc trước khi triển khai)

- Mỗi cặp phải **kiểm chứng**: chấm audio đúng với cả 2 target — nếu
  P(alt) > P(target) ngay cả khi audio đúng thì **loại cặp đó khỏi
  bảng đối chiếu** (vd cặp pronunciation/pronounciation trong Python;
  cặp full/fool báo sai cả Python lẫn WASM ở mức nhỏ +0,01 — cân nhắc
  loại hoặc chấp nhận).
- Bảng cặp chỉ gồm cặp tối thiểu thật trong chương trình học (ship/
  sheep, think/sink, light/right, bad/bed, full/fool, pin/pen,
  다/타, 군대/군태, ㄱ/ㅋ, ㅂ/ㅍ, 买/卖, …). Bài không có cặp tối thiểu
  thì chỉ dùng cổng tuyệt đối.
- Không bịa cặp: mỗi cặp phải có audio kiểm chứng (TTS hoặc bản ghi
  thật) cho thấy luật tách được.

### 4.4 Giới hạn (không giấu)

- KO bật hơi/căng hướng A không tách được ngay cả bằng contrastive
  (§2.3.6) — cần bản ghi học viên thật để xem lỗi thật có rõ hơn
  giọng TTS không.
- en-sent-think trong câu không tách được (diff ≈ 0 cả 2 mức).
- Báo sai 3/46 (Python) — chủ yếu ở cặp full/fool và
  pronunciation/pronounciation (artefact G2P).

## 5. Target giọng — sửa tiền đề sai của brief (như v1, giữ nguyên)

Brief ban đầu ghi "IELTS dùng tiếng Anh Anh; TOEIC dùng tiếng Anh Mỹ"
như cơ sở chuẩn quốc tế. **Sai.** IELTS không yêu cầu Anh-Anh
(British Council, IDP) và TOEIC không yêu cầu Anh-Mỹ (ETS); cả hai chỉ
chấm độ hiểu được, chấp nhận mọi giọng chuẩn. Track IELTS/EN dùng
target **Anh-Anh (không -r)**; TOEIC dùng target **Anh-Mỹ** — vì đó là
**chuẩn dạy đã chốt của web**, KHÔNG phải yêu cầu của kỳ thi. Footer
trang ghi rõ điều này để không ai hiểu lầm.

## 6. Thay đổi code (chỉ `test-page-hf/test.html`, KHÔNG sửa test-page/ gốc, KHÔNG động web live)

- Hằng cổng: `GATE_WORD_PROB = 0.20`, `GATE_PHONE_PROB = 0.20` (chung
  cả 3 tiếng; đã bỏ dạng object `{en: 0.20, zh: 0.20, ko: 0.30}`),
  `GATE_TOTAL = 0.70`, **mới** `GATE_TONE_FAIL = 0.03`,
  `GATE_TONE_HINT = 0.05`. **Đã xóa** `GATE_PHONE_SCORE_EN` (cổng
  điểm âm EN) — xem §3.4.
- `checkPass(result)`: giữ 3 cổng cũ (từ/âm/tổng) + thêm cổng chặn
  thanh điệu ZH (tone_prob < 0,03 và thanh nghe ≠ thanh cần → thêm lý
  do "thanh điệu … chưa đúng (cần thanh X, nghe chưa rõ Y%)"); gợi ý
  thanh điệu chỉ khi 0,03 ≤ tone_prob < 0,05, câu chữ mới không khẳng
  định "nghe thanh X". `passProvisional` giữ làm wrapper.
- `showResult`: bỏ dấu ✓/⚠️ ở dòng hiển thị thanh điệu từng âm tiết
  (tone_heard sai cả với giọng đúng nên dấu ⚠️ gắn sai cho giọng đúng);
  chỉ hiện số tone_prob để tham khảo, phán xét duy nhất là gợi ý/cổng
  ở trên. Dòng gợi ý đổi thành "Thanh điệu nghe chưa rõ: …".
- Footer mới: ghi quy tắc v2-final (từ/âm 20%, tổng 70%, thanh điệu
  < 3% chưa đạt, 3–5% chỉ gợi ý) + neo CEFR B1 + **cảnh báo trung thực
  rằng cổng này chưa bắt được lỗi hướng A ở EN/KO** (vd /l/ thay /r/,
  ㅌ thay ㄷ) và chấm đối chiếu mới bắt được các lỗi đó.
- Harness `?calibtest=1`: cập nhật kỳ vọng theo cổng mới (3e dal→tal
  hướng B giờ ĐẠT — ghi nhận cổng 0,20 không bắt; 3f zh_ma2 giờ TRƯỢT
  ở cổng thanh điệu; 2 ca synth cổng score đã xóa; synth KO 0,25 giờ
  ĐẠT); **thêm mục 5 nguyên mẫu contrastive** (12 ca ELSA, chấm 2 lần
  bằng đúng scorer WASM của trang, so sánh diff với Python).

## 7. Kiểm chứng `?calibtest=1` (11/12/2026, headless Chrome qua CDP, serve HTTP cục bộ 8901, zip HF serve cục bộ qua `?zipUrl=`)

**30/30 ca như kỳ vọng. 0 lỗi console, 0 fetch lỗi.** Chạy 2 lần, số
liệu y hệt nhau (WASM chấm xác định). File kết quả:
`v2-work/calibtest-v2final-result.json`.

| # | Ca | Kỳ vọng | Kết quả đo | Kết luận |
|---|---|---|---|---|
| 1 | EN câu mẫu đúng (file) | Đạt | total 0,8984; min word prob 0,9816; min phone prob 0,9863; 0 gợi ý | OK |
| 2 | ZH câu mẫu đúng (file) | Đạt | total 0,8072; min word prob 0,4816 ("在"); min phone prob 0,8047; 0 gợi ý | OK |
| 3 | KO câu mẫu đúng (file) | Đạt | total 0,8111; min word prob 0,9615; min phone prob 0,4214; 0 gợi ý | OK |
| 4 | Nội dung sai hẳn (giọng EN chấm câu EN khác) | Trượt | total 0,4898; lý do "điểm tổng 49% (cần ≥ 70%)" + "từ “how” chưa đúng (0%)"; nút qua câu tắt | OK |
| 5 | EN Liver thật (audio FLEURS + target đổi river → Liver) | Trượt | total 0,8477; Liver word prob 0,0282; lý do "từ “Liver” chưa đúng (3%)"; nút tắt | OK |
| 6 | ZH sai thanh điệu thật (target đổi 孩 thanh 2 → 海 thanh 3) | Đạt, không gợi ý | total 0,8072; tone_prob 0,0553 (> 0,05 nên không gợi ý); nút mở — GHI NHẬN: ca lỗi thanh 2→3 này qua cổng (xem §3.5) | OK (theo kỳ vọng v2; giới hạn đã ghi rõ) |
| 7 | KO sai bật hơi thật hướng B (target tái tạo bằng phones_for, đổi 군대 → 군태) | Trượt | total 0,8095; tʰ phone prob 0,0887; lý do "âm /tʰ/ trong “군태” chưa đúng (9%)"; nút tắt | OK |
| 8 | EN probably hướng B (TTS "Probably" + target "Probabry") | Trượt | total 0,8334; word prob WASM 0,1428 (< 0,20 — Python đo 0,554, lệch 0,41, xem §3.5); lý do "từ “Probabry” chưa đúng (14%)" | OK |
| 9 | KO dal→tal hướng B (TTS "달입니다" + target 탈) | Đạt (ghi nhận) | total 0,8106; tʰ 0,2149 (> 0,20); 0 lý do — ghi nhận cổng 0,20 không bắt cặp này | OK (theo kỳ vọng v2-final) |
| 10 | ZH cổng chặn thanh điệu (TTS "他说麻" thanh 2 + target "他说骂" thanh 4) | Trượt | total 0,847; tone_prob 0,005; lý do "thanh điệu “骂” chưa đúng (cần thanh 4, nghe chưa rõ 1%)"; nút tắt | OK |
| 11–18 | 8 ca tổng hợp qua đúng `checkPass`/`showResult` | Theo từng ca | Liver 0,0276 trượt; 在 0,4816 đạt; KO k 0,4239 đạt; tone 0,0556 đạt không gợi ý; KO tʰ 0,25 đạt (hoàn cổng); KO tʰ 0,35 đạt; tone 0,005 trượt cổng chặn; tone 0,060 đạt không gợi ý | OK |
| 19–30 | 12 ca nguyên mẫu contrastive (mục 5) | WASM đồng dấu Python | Xem bảng dưới | OK (10/12 đồng dấu; 2 ca control WASM không báo sai như Python — xem dưới) |

### Nguyên mẫu contrastive trên đường WASM (mục 5, 12 ca)

| Ca | diff_word WASM (Python) | diff_phone WASM (Python) | WASM bắt? | Python bắt? |
|---|---|---|---|---|
| en-min-ship | +0,029 (+0,032) | +0,051 (+0,060) | ✓ bắt | ✓ bắt |
| en-min-think | +0,048 (+0,044) | +0,327 (+0,341) | ✓ bắt | ✓ bắt |
| en-min-bad | +0,073 (+0,079) | +0,199 (+0,200) | ✓ bắt | ✓ bắt |
| en-long-personal | −0,098 (−0,089) | — (—) | ✗ sót | ✗ sót |
| en-sent-think | −0,034 (−0,034) | −0,004 (−0,002) | ✗ sót | ✗ sót |
| zh-tone-ma2 | +0,885 (+0,876) | — (—) | ✓ bắt | ✓ bắt |
| ko-asp-da | −0,009 (−0,009) | −0,618 (−0,610) | ✗ sót | ✗ sót |
| ko-long-gundae | +0,044 (+0,031) | +0,428 (+0,408) | ✓ bắt | ✓ bắt |
| ko-longB-gundae | +0,245 (+0,249) | +0,972 (+0,973) | ✓ bắt | ✓ bắt |
| en-ctl-full (control) | +0,011 (+0,012) | +0,039 (+0,033) | báo sai | báo sai |
| en-ctl-pronunciation (control) | −0,066 (+0,105) | — (—) | không báo sai | báo sai |
| ko-ctl-hanguk (control) | 0,000 (+0,009) | −0,971 (−0,968) | không báo sai | báo sai |

**Kết luận mục 5:** 9/9 ca lỗi đồng dấu WASM↔Python (6 bắt, 3 sót);
diff WASM–Python lệch tối đa ~0,02 (trừ ko-long-gundae word +0,013).
Đường WASM báo sai ít hơn Python: chỉ 1/3 control báo sai
(en-ctl-full, diff nhỏ +0,011 — cặp full/fool vốn khó). 2 báo sai của
Python không tái hiện trên WASM (pronunciation: artefact G2P của
Python; hanguk: diff 0,000 — dao cạo).

### Hồi quy sau sửa (cùng đợt, CDP)

- **Autotest** `?autotest=1`: EN 0,9926 / 0,8984 / 0,9197 (7 từ, 18
  span âm); ZH 0,9706 / 0,8072 / 0,9166 (19 từ, 80 span, 19 chú thích
  thanh điệu); KO 0,9700 / 0,8111 / 0,8655 (17 từ, 109 span, 7 cờ bật
  hơi/căng) — **y hệt bản trước sửa tới 4 chữ số**; cổng âm chặn đúng
  (total 0,4898 / prob 0,0783, nút qua câu tắt); bỏ qua + đọc lại đúng;
  0 lỗi console, 0 fetch lỗi.
- **Racetest** `?racetest=1`: 4/4 chuỗi hai chiều (en→zh→en,
  zh→en→zh, en→ko→en, ko→en→ko) ổn định đúng ngôn ngữ cuối, điểm khớp
  đúng bản trước; cổng tải lại đúng gói: scorer zh → en, chấm được
  prob 0,9926 / total 0,8984; 0 lỗi console, 0 fetch lỗi.
- **Mictest** `?mictest=1` (mic giả, `samples/en_gb.wav`): chấm prob
  0,9353 / total 0,8687, 7 từ, 18 span âm, cổng qua câu MỞ; 0 lỗi
  console, 0 fetch lỗi. (Điểm qua mic giả dao động giữa các lần chạy
  0,70–0,94 — hiện tượng đã biết: MediaRecorder mã hóa lại + file
  fake-audio bị lặp; điểm chấm file trực tiếp mới là mốc ổn định.)
- **Metertest** `?metertest=1` (mic giả): kết luận mức thu RMS −18,4
  dBFS · cắt đỉnh 0,0% · không cảnh báo, nút Chấm điểm bật; 0 lỗi
  console, 0 fetch lỗi.

### Bài học trong lúc kiểm — sửa tay target KO làm sai hẳn kết quả (giữ từ v1)

Sửa tay phone `t` → `tʰ` trong target có sẵn giữ lại `alts` và `tense`
của phone cũ → tʰ prob 0,2776 thay vì ~0,08. Target tái tạo đúng bằng
`phones_for` cho tʰ prob 0,0848 (Python) / 0,0887 (WASM). **Target lỗi
phải tái tạo bằng đúng `phones_for`, không sửa tay từng phone.**

### File tạm dùng cho kiểm (chỉ để kiểm cục bộ, KHÔNG có trong bộ đẩy)

- `samples/en_fleurs.wav` (md5 `e9b5a223c7dd6e445f810e9c00c83319`) +
  `samples/en_fleurs.target.json` — lấy từ gói `pronunciada-browser.zip`.
- `samples/ko_aspiration.target.json` — tái tạo bằng `phones_for` trên
  câu KO đã đổi 군대 → 군태.
- `samples/en_probably.wav` + `en_probably.target.json` (TTS
  "Probably he is right." + target "Probabry he is right.").
- `samples/ko_dal.wav` + `ko_dal_tal.target.json` (TTS "이것은
  달입니다." + target 탈).
- `samples/zh_ma2.wav` + `zh_ma2_ma4.target.json` (TTS "他说麻。" +
  target "他说骂。").
- `samples/elsa-*.wav` + `elsa-*.target.json` + `elsa-*.alt.json`
  (12 ca ELSA mục 5; audio + target copy từ
  `scratch-v292/elsa-check/`; alt = `phones_for(audio_text)`,
  EN strip `ɹ`).
- Symlink `samples/pronunciada-browser.zip` → trỏ tới gói zip gốc
  (chỉ để serve cục bộ cho harness, KHÔNG đẩy).

## 8. Chưa có chuẩn quốc tế / chưa kiểm được

- **Không có ngưỡng đạt khuyến nghị chính thức** từ Pronunciada hay
  Microsoft. Các số 0,20 / 0,70 / 0,03 / 0,05 là suy ra từ dữ liệu đo
  thật (bộ ELSA 90 ca + TTS v2 + FLEURS) + neo CEFR B1 + quy ước bên
  thứ ba. Đây là **mốc hiệu chỉnh lần 2** — phải chỉnh lại sau khi có
  bản ghi người học thật.
- **Chưa có bản ghi thật của học viên.** Toàn bộ audio lỗi là giọng
  máy edge-tts đọc từ sai (hoặc target đổi 1 chỗ trên audio đúng) + 1
  giọng bản ngữ FLEURS/ngôn ngữ. Giọng máy phát âm "sai" một cách sạch
  sẽ, rõ ràng — học viên thật sai theo cách khác (nửa vời, lẫn lộn,
  không ổn định), nên tỷ lệ sót trên học viên thật có thể khác. Bộ 8
  câu nhờ lớp IELTS 0–3 đọc mẫu đã chuẩn bị
  (`~/workspace/ielts-rebuild/scratch-pronunciada/NHO_HOC_VIEN_DOC_MAU.md`,
  Linh chưa gửi) — đây là bước hiệu chỉnh cuối cùng, chưa có.
- Cổng thanh điệu 0,03 có biên mỏng (lỗi cao nhất 0,028, đúng thấp nhất
  0,048) — cần kiểm lại bằng bản ghi thật trước khi tin hoàn toàn.
- KO bật hơi/căng hướng A không tách được bằng bất kỳ tín hiệu nào của
  mô hình này trên audio TTS — cần bản ghi học viên thật để xem lỗi
  thật có rõ hơn không.
- Điện thoại thật của Linh (tốc độ, heap WASM, mic thật, Safari/
  Firefox); tiếng Hàn trên người học thật; giọng Anh-Anh thật (mẫu GB
  hiện tại là giọng máy Google TTS).

## 9. Đối chiếu 7 mục việc còn lại trong REPORT_ELSA.md §7

| # | Mục việc (REPORT_ELSA.md §7) | Trạng thái sau v2-final |
|---|---|---|
| 1 | Hiệu chỉnh v2 đối chiếu bộ ca ELSA (giảm sót EN/KO hướng A mà không sinh báo sai, đặc biệt 3 ca gần cổng §5); nếu v2 chỉ hạ ngưỡng prob thì không tách được — cần tín hiệu khác | **XONG.** v2-final kiểm trên toàn bộ 90 ca (số thô CDP + chấm lại Python): cổng tuyệt đối sót 30/43, báo sai 0/46; tín hiệu khác đã tìm và chứng minh: chấm đối chiếu (§4) + cổng chặn thanh điệu (§3). 3 ca gần cổng §5 (ko-ctl-hanguk word 0,391; ko-s-weather phone 0,252; en-s-name word 0,699) đều ĐẠT dưới cổng v2-final (không hạ ngưỡng word/phone dưới 0,20). |
| 2 | Xem xét tín hiệu chấm khác ngoài prob tuyệt đối (chấm đối chiếu / llr_sub / cổng phone theo cặp lỗi) | **XONG (chứng minh) — CHƯA TRIỂN KHAI vào checkPass.** Chấm đối chiếu chứng minh tách được (Python + WASM, §2.3.6 + §4 + §7-mục 5). `llr_sub` đã kiểm và loại (§2.3.5). Cổng phone theo cặp lỗi (vd θ/s) không cần nữa vì contrastive bao quát. Triển khai vào web là việc của coordinator (§10). |
| 3 | Thanh điệu ZH — quyết xem tone có làm cổng không | **ĐÃ QUYẾT: CÓ, cổng chặn ở 0,03** (§3.3). Bắt 10/11, báo sai 0/12 trên bộ ELSA; gợi ý mềm 0,03–0,05. Cần hiệu chỉnh lại ngưỡng bằng bản ghi thật (biên mỏng). |
| 4 | Cổng yếu từ dài → ca kiểm hồi quy: đưa 18 ca từ dài vào suite kiểm hồi quy của v292 | **MỘT PHẦN XONG (trang thử), CÒN LẠI CHO COORDINATOR.** Trang thử: 12 ca ELSA (gồm 5 ca từ dài: personal, sent-think, gundae ×2, pronunciation) đã vào harness `?calibtest=1` mục 5 + các ca 3d/3e/3f; toàn bộ 90 ca + số thô ở `scratch-v292/elsa-check/cases.json` để coordinator đưa vào suite v292. |
| 5 | Ca invalid `en-longB-beautiful`: loại khỏi tỷ lệ; nếu giữ mục beautiful thì dựng ca thay thế (đổi đúng 1 phone, kiểm `phone_diff` == 1) | **ĐÃ LOẠI khỏi mọi tỷ lệ** (v2-final không tính ca này). Ca thay thế chưa dựng — mục beautiful không nằm trong 12 ca harness; ghi nhận để làm sau nếu cần giữ mục này. |
| 6 | Hiệu chỉnh lại bằng bản ghi thật của học viên trước khi tuyên bố bất kỳ mức "ngang ELSA" nào; tới lúc đó mọi câu chữ trên web chỉ nói "máy ước lượng" | **CHƯA LÀM ĐƯỢC — đang chờ Linh.** Bộ nhờ đọc mẫu đã soạn, Linh chưa gửi. Footer trang thử đã ghi rõ giới hạn (không nói "ngang ELSA"); khuyến nghị coordinator giữ câu chữ "máy ước lượng" trên web. |
| 7 | Kiểm lại trên điện thoại thật + giọng người thật trước khi coi v292 là xong về mặt chấm | **CHƯA KIỂM.** Như §8: điện thoại thật của Linh, Safari/Firefox, giọng Anh-Anh thật, tiếng Hàn trên người học thật. |

## 10. Khuyến nghị cho coordinator (đưa vào checkPass của web v292)

### 10.1 Cổng tuyệt đối — áp dụng ngay (số chính xác)

```js
const GATE_WORD_PROB = 0.20;   // từ nào prob < 0.20 -> chưa đạt
const GATE_PHONE_PROB = 0.20;  // âm nào prob < 0.20 -> chưa đạt (CẢ 3 TIẾNG — không riêng KO)
const GATE_TOTAL = 0.70;       // điểm tổng < 0.70 -> chưa đạt
const GATE_TONE_FAIL = 0.03;   // ZH: âm tiết nào tone_prob < 0.03 (thanh nghe ≠ thanh cần) -> chưa đạt
const GATE_TONE_HINT = 0.05;   // ZH: 0.03 ≤ tone_prob < 0.05 -> chỉ gợi ý, không chặn
```

- **KHÔNG dùng** cổng điểm âm (score < 0,60) và **KHÔNG dùng** cổng KO
  0,30 — cả hai đã bị đảo ngược sau đối chiếu ELSA (xem §3.4).
- Hiệu năng kỳ vọng trên bộ ELSA (chỉ cổng tuyệt đối): sót 30/43,
  báo sai 0/46. **Không gọi đây là "chấm như ELSA".**

### 10.2 Chấm đối chiếu — triển khai để bắt lỗi hướng A (đề xuất, có bằng chứng)

- Luật: §4.1 (diff_word > 0 HOẶC diff_phone > 0 → trượt; margin 0).
- Cần: bảng cặp tối thiểu (mỗi cặp kiểm chứng theo §4.3) + target đối
  tính trước bằng `phones_for` (lưu kèm target đúng) + chấm 2 lần.
- Hiệu năng kỳ vọng (Python, kết hợp cổng tuyệt đối + tone + W|P>0):
  sót 9/43, báo sai 3/46. Đường WASM đã kiểm trên 12 ca: đồng dấu
  Python 9/9 ca lỗi; báo sai ít hơn Python (1/3 control).
- **Ngay cả sau khi có chấm đối chiếu, vẫn chưa phải "ngang ELSA"**
  (sót 20,9%, báo sai 6,5%; KO bật hơi/căng hướng A vẫn không bắt
  được). Chỉ tuyên bố "ngang ELSA" sau khi hiệu chỉnh lại bằng bản ghi
  học viên thật (§8) và đo lại trên bộ đó.
- Câu chữ trên web: giữ "máy ước lượng", không ghi "chuẩn ELSA" /
  "ngang ELSA".
