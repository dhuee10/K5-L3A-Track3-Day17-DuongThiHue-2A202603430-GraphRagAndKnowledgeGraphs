# Báo cáo Lab Day 17 — Agent Knowledge Base

> **Trạng thái:** bản nháp. Các mục 0, 1, 2 và phần deterministic của 5–6 đã có số liệu thật (đo không cần LLM).
> Những chỗ đánh dấu **⏳** cần chạy `kb.compile_wiki`, `kb.graph_build` và `kb.benchmark` rồi điền vào.

**Họ tên:** Dương Thị Huệ · **MSSV:** 2A202603430 · **Provider / model:** `LLM_PROVIDER=openai`, `MODEL_STRONG=qwen2.5-7b-16k`, `MODEL_FAST=qwen2.5-3b-16k`

## 0. Đọc repo (mục 0.1)

1. **Công bằng:** mọi hệ thống đều sinh câu trả lời bằng cùng `flat_rag.generate()` với cùng `ANSWER_SYSTEM`, cùng `MODEL_STRONG`, cùng `max_tokens=500`, qua cùng client `llm.chat()` có cache theo hash nội dung. Chỉ phần *context* thay đổi, nên chênh lệch accuracy đến từ retrieval/cấu trúc tri thức. Token của các thread song song (`llm.imap`) được đếm trong `Usage` riêng của từng thread rồi `_merge()` cộng vào counter của thread gọi; benchmark `reset_usage()` trước và sau mỗi câu nên chi phí judge không lẫn vào chi phí hệ thống.
2. **Metadata trang** (`data/raw/*.md`): `url, title, section, prev, next, links, symbols`. `section` dùng cho near-duplicate (Part 4, chỉ so khác section) và cạnh `IN_SECTION`; `next` → cạnh `NEXT` (Part 5) và `follow_links` (Part 3); `links` → `LINKS_TO` (Part 5) và `follow_links`; `symbols` → `MENTIONS`/`MEMBER_OF` (Part 5) và seed của GraphRAG (Part 6).
3. **Loại câu** (25): `single_hop` 13, `multi_hop` 4, `cross_component` 3, `aggregation` 2, `unanswerable` 2, `conflict` 1. Dự đoán trước: flat RAG thua ở `conflict` (q11 — chọn một phía) và `cross_component`/`multi_hop` (q09, q10, q18 — cần trang thứ hai không chứa từ khoá của câu hỏi).

## 1. Khám phá corpus

| Section | Số trang |
|---|---|
| timeline-js | 24 |
| timeline-react | 21 |
| examples | 13 |
| features | 12 |
| installing | 10 |
| basics | 8 |
| best-practices | 7 |
| integrations | 6 |
| about | 5 |
| graph-nexus | 3 |
| site | 1 |
| **Tổng** | **110** |

Dài nhất: `graph-nexus-timeline-js-api` (41 246 ký tự), `graph-nexus-timeline-react-api` (34 757), `graph-nexus-api` (19 027) · Ngắn nhất: `examples-teammessages` (105), `examples-projecttimeline` (119), `examples-servicemap` (121) · Số cặp gần trùng (Jaccard shingle 5 từ ≥ 0.5, khác section): **16**, tất cả là `timeline-react-*` → `timeline-js-*` · Top symbol (số trang): `Chart.load` 12, `Chart.layout` 10, `Chart.foreground` 8, `Chart.expand`/`Chart.setProperties`/`Chart.options`/`Graph.neighbours`/`Chart.merge` 6. Chỉ 34/110 trang có symbol; tổng 347 liên kết nội bộ.

**Nhận xét.** 45/110 trang (41%) là Timeline, trong đó 16 trang React gần như chép từ bản JS, nên top-k dễ bị chiếm bởi hai bản sao của cùng một nội dung. Độ dài lệch 400 lần (105 → 41 246 ký tự): trang API khổng lồ "hút" điểm BM25 của mọi tên hàm. Thông tin cho một câu thường rải trên nhiều trang (q11: PDF export nói "không phụ thuộc", trang security/third-party nói ngược lại), nên một chunk đơn lẻ không đủ.

## 2. Chunking, BM25, flat RAG

`fixed` (1200 ký tự, overlap 200): 499 chunk, trung vị 1200 · `heading`: 808 chunk, trung vị 386, lớn nhất 3 577 (một section dài không có dòng trống nên không tách được).

Gold-page recall của top-6 chunk (BM25, không embedding), 23 câu có gold:

| Câu hỏi | Gold page | `fixed` | `heading` |
|---|---|---|---|
| q01 | integrations-webgl | 1/1 | 1/1 |
| q06 | self-links, graph-centrality | 2/2 | 2/2 |
| q09 | map-mode, combos | 1/2 | 1/2 |
| q10 | 3d-view, map-mode | 1/2 | 1/2 |
| q11 | pdf-export, about-security, third-party-libraries | **2/3** | **3/3** |
| q18 | deprecation-process, installing-upgrading | 1/2 | 1/2 |
| **Trung bình 23 câu** | | **0.920** (19/23 đủ) | **0.935** (20/23 đủ) |

BM25 đã rất mạnh trên corpus này vì câu hỏi gọi đúng tên API; khác biệt duy nhất nằm ở q11. Các câu còn thiếu (q09, q10, q18) đều là câu hai trang, trong đó trang thứ hai (map mode, upgrading) không chia sẻ từ khoá với câu hỏi — đây là chỗ cho agentic/graph.

**Vì sao breadcrumb và tokenizer giúp BM25.** Breadcrumb (`PDF Export > Dependencies`) đưa tên trang và tên mục vào *mọi* chunk, nên một đoạn ngắn kiểu "None. The writer is built in." vẫn khớp câu hỏi chứa "PDF export … library"; chunk cố định cắt giữa chừng mất ngữ cảnh này. Tokenizer tách `GraphNexus.webGLSupport()` thành `graphnexus.webglsupport, graphnexus, webglsupport, web, gl, support`, nên cả câu hỏi viết tự nhiên ("check WebGL support") lẫn câu gọi đúng tên hàm đều khớp.

## 3. Agentic loop

⏳ Cần chạy `python -m kb.agentic_rag "<câu>"` cho 3 câu dưới đây (gợi ý chọn câu).

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| (dừng ngay bước 1, ví dụ q01) | ⏳ | ⏳ | ⏳ |
| (phải `follow_links`, ví dụ q10/q18) | ⏳ | ⏳ | ⏳ |
| q24 | ⏳ | ⏳ | ⏳ |

Agentic tốn thêm bao nhiêu lời gọi LLM / token so với flat: ⏳ (flat = 1 lời gọi; agentic = 1 + số lần judge, lấy từ cột `LLM calls` và `tokens in` ở mục 7).

## 4. Compiled wiki

- Near-duplicate: 16 trang React được gộp về bản JS trước khi compile (không tốn LLM).
- Dòng `CONFLICT:` tìm được (trích nguyên văn từ `data/wiki/_lint.md`) và kiểm tra trên trang gốc: ⏳
- Chi phí index wiki (`out/index_costs.json`): ⏳ lời gọi, ⏳ token vào / ⏳ token ra.

## 5. Knowledge graph

Lớp deterministic + derived (đo với `--no-llm`); lớp llm ⏳:

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| Page | 110 | deterministic |
| Symbol | 266 | deterministic |
| Section | 11 | deterministic |
| Object | 11 | deterministic |
| MENTIONS | 434 | deterministic |
| LINKS_TO | 347 | deterministic |
| MEMBER_OF | 256 | deterministic |
| IN_SECTION | 110 | deterministic |
| NEXT | 95 | deterministic |
| RELATED | 156 (78 cặp) | derived |
| MENTIONED_IN | ⏳ | derived |
| triple (REQUIRES, INCOMPATIBLE_WITH, …) | ⏳ | llm |

10 symbol không có dấu chấm nên không có `MEMBER_OF` (266 vs 256). Hub lớn nhất: `page:graph-nexus-api-signatures` (bậc 164), `page:graph-nexus-basics-combos` (93), `page:graph-nexus-basics-map-mode` (84), `obj:Chart` (69); 10 node vượt `HUB_DEGREE = 40`. Stretch `SIMILAR_TO` (chỉ dựa trên `MENTIONS`): 124 cặp, phần lớn là đồng xuất hiện trên trang liệt kê API chứ không phải giống nhau thật.

- Tỉ lệ triple bị loại: sai ontology ⏳%, sai evidence ⏳% (đếm số triple trước/sau lọc trong `extract_triples`).
- 3 triple hữu ích nhất: ⏳
- 1 triple sai lọt qua bộ lọc, và vì sao lọt: ⏳ (ứng viên: evidence khớp ≥ 70% từ nhưng quan hệ bị suy diễn ngược chiều).

## 6. GraphRAG

Đo trên graph deterministic + derived (chưa có lớp llm), `hops=2`:

| Câu | Seed | Subgraph (node / cạnh) | Bỏ hub cut-off | Trang đưa vào context | Gold có mặt |
|---|---|---|---|---|---|
| q11 | third-party-libraries, about-security, basics-architecture (BM25) | 22 / 35 | 122 / 181 | webgl, **pdf-export**, graph-nexus, obfuscation-requirements, api, architecture | **1/3** |
| q10 | 3d-view, site | 117 / 208 | 311 / 639 | site, **3d-view**, **map-mode**, layout-basics, api-signatures, coding-tips | **2/2** |
| q06 | graph-centrality, examples-centrality, self-links | 43 / 51 | 114 / 219 | site, **graph-centrality**, api, graph-engine, **self-links**, examples | 2/2 |

- **q11:** flat top-6 chứa đủ 3 gold (third-party-libraries, about-security, …, pdf-export). Graph *có* hai trang gold làm seed nhưng làm rơi chúng ở bước chọn trang: `textualize` xếp trang theo số fact trích dẫn, và khi chưa có lớp llm hai seed này không có fact nào được giữ, nên bị các trang nhiều `LINKS_TO` (webgl, api) vượt lên. Đây là điểm yếu cụ thể cần kiểm lại sau khi có lớp llm; nếu vẫn thua, sửa bằng cách ưu tiên seed khi hoà điểm. ⏳ so sánh lại sau khi build đủ graph.
- **q10:** graph lấy được `basics-map-mode` mà flat bỏ sót (flat 1/2), nhờ cạnh `LINKS_TO` từ trang 3D view — đúng loại câu `cross_component` mà graph nên thắng.
- **Bỏ hub cut-off:** subgraph phình 2.7–5.5 lần (q11: 22 → 122 node; q10: 117 → 311), gần như phủ một nửa graph qua `api-signatures`/`obj:Chart`, nên context bị pha loãng bởi fact không liên quan. Chất lượng câu trả lời khi bỏ cut-off: ⏳

## 7. Benchmark

⏳ Dán bảng chính từ `out/benchmark.md` sau khi chạy `python -m kb.benchmark` (6 hệ thống × 25 câu):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | ⏳ | – | | | | | |
| flat | ⏳ | (retrieval-only: 93.5%) | | | | | |
| agentic | ⏳ | | | | | | |
| wiki | ⏳ | | | | | | |
| graph | ⏳ | | | | | | |
| hybrid | ⏳ | | | | | | |

1. Hệ thống thắng ở từng loại câu, và vì sao: ⏳ (kỳ vọng kiểm chứng: q10 — graph/agentic lấy được map-mode; q11 — chỉ wiki/hệ thống thấy cả hai phía mới nêu mâu thuẫn).
2. Recall có giải thích được accuracy không? ⏳ Ứng viên "recall cao mà vẫn sai": q11 ở flat (recall 3/3 nhưng có thể chọn một phía).
3. Điểm hoà vốn của wiki / graph: chi phí index một lần `C_index` chia cho chênh lệch chi phí mỗi câu so với agentic, `N* = C_index / (cost_agentic − cost_wiki)`; ⏳ thay số.
4. Kiểm tra tay 5 câu: đồng ý với judge ⏳/5. Thiên lệch có thể có: judge dùng cùng `qwen2.5-7b` với generator, nên có xu hướng chấm cao câu trả lời viết theo văn phong của chính nó và ít bắt được lỗi mà chính nó cũng mắc.

**Giới hạn:** 25 câu (q11 là câu `conflict` duy nhất, `aggregation` và `unanswerable` mỗi loại 2), một lần chạy, judge cùng model với generator, model 7B/3B chạy cục bộ. Giá token ở `.env` là placeholder (`PRICE_*` mặc định) trừ khi đã đặt giá thật, nên cột cost chỉ dùng để so sánh tương đối.

## 8. Khuyến nghị

⏳ Viết sau khi có số liệu mục 7. Khung lập luận dự kiến: với đo retrieval-only, BM25 + heading chunk đã đạt 93.5% gold recall và chỉ hụt ở câu hai trang (q09, q10, q18), nên lựa chọn mặc định hợp lý là flat/hybrid; chỉ trả thêm chi phí index wiki/graph nếu mục 7 cho thấy chúng thắng rõ ở nhóm `multi_hop + cross_component + conflict`.
