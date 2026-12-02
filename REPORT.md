# Báo cáo Lab Day 17 — Agent Knowledge Base

> **Trạng thái:** đã chạy đủ `kb.compile_wiki`, `kb.graph_build` và `kb.benchmark` (6 hệ thống × 25 câu, Ollama trên Intel Arc iGPU, 2026-12-01 22:48 → 2026-12-02 01:44). Số liệu ở các mục 3, 4, 5, 7 lấy từ lần chạy này.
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

Trace từ `python -m kb.agentic_rag "<câu>"` (judge = `qwen2.5-3b-16k`):

| Câu | Số bước | Chuỗi hành động (judge) | Trang trong context | Kết quả |
|---|---|---|---|---|
| q10 | 1 | `search(3D view map mode)` | 3d-view, site | Đúng: `view3d` bị bỏ qua khi bật map |
| q01 | 3 | `search(check WebGL support Nexus)` → `search(how to check if your environment supports WebGL)` → `search(check WebGL support Nexus)` | integrations-webgl, basics-architecture, about-performance | Đúng: `GraphNexus.webGLSupport()` |
| q18 | 2 | `search(how much notice deprecation process graph nexus)` × 2 | alpha-beta-features, events-basics, **about-deprecation-process**, graph-nexus, installing-upgrading | Chỉ nêu "at least six months notice" |
| q03 | 4 | 4 × `search` (`layout options api`, `what kind of layout it is`, `… organic`, `… is organic`) | — | hết `max_steps` |
| q24 | 2 | `search(commercial Nexus license cost per developer seat)` × 2 | third-party-libraries, examples-suppliernetwork, … | "The documentation does not cover this." |

Trong 5 trace trên, judge 3B trả `sufficient=false` ở mọi bước và chỉ chọn `search`; không trace nào dùng `open_page` hay `follow_links`. Số bước theo câu trong benchmark (25 câu): 1 bước ×5, 2 bước ×17, 3 bước ×2, 4 bước ×1.

Qua các trace, agent chủ yếu tìm kiếm lại thay vì sử dụng open_page hay follow_links. Có thể model 3B chưa đủ tốt trong việc lựa chọn công cụ. Accuracy chỉ tăng từ 82% lên 84% so với flat RAG nhưng thời gian xử lý tăng khoảng 3 lần.

Chi phí so với flat (trung bình/câu, mục 7): LLM calls 3.0 vs 1.0, token vào 3 059 vs 1 006 (×3.0), token ra 124 vs 51, latency 55.88 s vs 18.34 s.

## 4. Compiled wiki

- Near-duplicate: 16 trang React được gộp về bản JS trước khi compile (không tốn LLM).
- 21 trang chủ đề được biên dịch; `data/wiki/_lint.md` có 17 dòng (`conflict_lines = 17`), trong đó dòng của `combos` tự ghi "There are no conflicting claims". Hai dòng trích nguyên văn:
  - **map-mode:** "CONFLICT: WebGL mode can be used on a file system [graph-nexus-best-practices-cross-origin-images-cors] vs must be run from a web server [graph-nexus-best-practices-troubleshooting]"
  - **data-loading:** "CONFLICT: Combos can be created using `chart.combo().combine()` [graph-nexus-basics-combos] vs Combos can be created using `chart.combo()` [graph-nexus-timeline-js-docs]."
- Không có dòng `CONFLICT:` nào về PDF export (mâu thuẫn của q11); wiki được 0 điểm ở q11.
- Trong quá trình tổng hợp, LLM có thể làm mất ngữ cảnh của tài liệu gốc, dẫn đến hiểu nhầm các phát biểu là mâu thuẫn. Wiki cũng bỏ sót mâu thuẫn ở q11. Hai conflict được trích dẫn cần đối chiếu lại với tài liệu gốc.
- Chi phí index wiki (`out/index_costs.json`): **131** lời gọi, **152 007** token vào / **18 778** token ra, 4 200.7 s thời gian LLM (giá local = 0 USD).

## 5. Knowledge graph

Graph đầy đủ: **1 009 node / 3 634 cạnh** (`--no-llm`: 398 / 1 398). Lớp llm: 110 lời gọi, 118 031 token vào / 55 010 token ra, 11 334 s thời gian LLM.

| Loại node | Số lượng | Lớp |
|---|---|---|
| Page / Symbol / Section / Object | 110 / 266 / 11 / 11 | deterministic |
| Option / Feature / Value / Method | 138 / 133 / 106 / 85 | llm |
| Component / Library / Event / Mode | 76 / 39 / 25 / 9 | llm |

| Quan hệ | Số lượng | Lớp |
|---|---|---|
| MENTIONS / LINKS_TO / MEMBER_OF / IN_SECTION / NEXT | 434 / 347 / 256 / 110 / 95 | deterministic |
| REQUIRES | 417 | llm |
| CONFIGURED_BY | 183 | llm |
| PART_OF / DEFAULT_IS / IGNORES | 70 / 61 / 36 | llm |
| INCOMPATIBLE_WITH / REPLACED_BY / ALTERNATIVE_TO | 27 / 25 / 23 | llm |
| **Tổng triple llm giữ lại** | **842** (= số dòng `out/triples.jsonl`) | llm |
| MENTIONED_IN | 968 | derived |
| RELATED | 582 (với `--no-llm`: 156) | derived |

10 symbol không có dấu chấm nên không có `MEMBER_OF` (266 vs 256). Hub lớn nhất: `page:graph-nexus-api-signatures` (bậc 164), `page:graph-nexus-basics-combos` (93), `page:graph-nexus-basics-map-mode` (84), `obj:Chart` (69); 10 node vượt `HUB_DEGREE = 40`. Stretch `SIMILAR_TO` (chỉ dựa trên `MENTIONS`): 124 cặp, phần lớn là đồng xuất hiện trên trang liệt kê API chứ không phải giống nhau thật.

Lớp LLM giúp graph có thêm nhiều quan hệ ngữ nghĩa, hỗ trợ truy xuất các thông tin liên quan giữa nhiều thành phần. Tuy nhiên, việc evidence khớp từ ngữ không đảm bảo triple đúng về mặt ý nghĩa, chẳng hạn quan hệ có thể bị đảo ngược.

Chưa xác định được tỷ lệ triple bị loại vì lần chạy hiện tại không lưu số lượng triple trước khi lọc. Các triple cụ thể cũng cần được kiểm tra thêm.

## 6. GraphRAG

Đo trên graph deterministic + derived (chưa có lớp llm), `hops=2`:

| Câu | Seed | Subgraph (node / cạnh) | Bỏ hub cut-off | Trang đưa vào context | Gold có mặt |
|---|---|---|---|---|---|
| q11 | third-party-libraries, about-security, basics-architecture (BM25) | 22 / 35 | 122 / 181 | webgl, **pdf-export**, graph-nexus, obfuscation-requirements, api, architecture | **1/3** |
| q10 | 3d-view, site | 117 / 208 | 311 / 639 | site, **3d-view**, **map-mode**, layout-basics, api-signatures, coding-tips | **2/2** |
| q06 | graph-centrality, examples-centrality, self-links | 43 / 51 | 114 / 219 | site, **graph-centrality**, api, graph-engine, **self-links**, examples | 2/2 |

- **q11:** flat top-6 chứa đủ 3 gold (third-party-libraries, about-security, …, pdf-export). Graph *có* hai trang gold làm seed nhưng làm rơi chúng ở bước chọn trang: `textualize` xếp trang theo số fact trích dẫn, và khi chưa có lớp llm hai seed này không có fact nào được giữ, nên bị các trang nhiều `LINKS_TO` (webgl, api) vượt lên. Đây là điểm yếu cụ thể cần kiểm lại sau khi có lớp llm; nếu vẫn thua, sửa bằng cách ưu tiên seed khi hoà điểm.
- **q10:** graph lấy được `basics-map-mode` mà flat bỏ sót (flat 1/2), nhờ cạnh `LINKS_TO` từ trang 3D view — đúng loại câu `cross_component` mà graph nên thắng.
- **Bỏ hub cut-off:** subgraph phình 2.7–5.5 lần (q11: 22 → 122 node; q10: 117 → 311), gần như phủ một nửa graph qua `api-signatures`/`obj:Chart`, nên context bị pha loãng bởi fact không liên quan.

Khi bỏ hub cut-off, số node truy xuất tăng khoảng 2,7–5,5 lần trên graph deterministic. Việc mở rộng qua các hub có thể đưa nhiều thông tin không cần thiết vào context. Chưa đánh giá lại ảnh hưởng này trên graph đầy đủ.

## 7. Benchmark

Từ `out/benchmark.md` (6 hệ thống × 25 câu; generator và judge = `qwen2.5-7b-16k`; giá local = 0 nên cột cost bằng 0):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 36% | 0% | 9.81 | 1.0 | 52 / 49 | 0.0000 | 0 |
| flat | 82% | 93% | 18.34 | 1.0 | 1006 / 51 | 0.0000 | 0 |
| agentic | 84% | 96% | 55.88 | 3.0 | 3059 / 124 | 0.0000 | 0 |
| wiki | 70% | 14% | 13.22 | 1.0 | 970 / 12 | 0.0000 | 0 |
| graph | **86%** | 76% | 39.51 | 1.0 | 2594 / 52 | 0.0000 | 0 |
| hybrid | 84% | 96% | 15.79 | 1.0 | 2798 / 53 | 0.0000 | 0 |

Accuracy theo loại câu:

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 25% | 50% | 75% | 100% | 50% | 50% |
| conflict (n=1) | 50% | 50% | 50% | 0% | 50% | 50% |
| cross_component (n=3) | 17% | 83% | 100% | 100% | 100% | 83% |
| multi_hop (n=4) | 50% | 75% | 75% | 75% | 88% | 88% |
| single_hop (n=13) | 38% | 88% | 85% | 58% | 88% | 88% |
| unanswerable (n=2) | 25% | 100% | 100% | 100% | 100% | 100% |

Chi phí index một lần: wiki 131 lời gọi, 152 007 / 18 778 token; graph 110 lời gọi, 118 031 / 55 010 token. Điểm từng câu: xem `out/benchmark.md`.

1. **So sánh các hệ thống.** Flat RAG hoạt động tốt với câu hỏi đơn giản vì tên API thường xuất hiện trực tiếp trong tài liệu. Graph và hybrid tốt hơn ở câu hỏi multi-hop. Wiki làm tốt câu hỏi tổng hợp nhưng không xử lý được mâu thuẫn ở q11. Nhìn chung, graph đạt accuracy cao nhất (86%), còn hybrid cân bằng tốt hơn giữa accuracy và thời gian phản hồi.
2. **Recall và accuracy.** Recall cao chưa chắc dẫn đến accuracy cao. Graph chỉ đạt recall 76% nhưng accuracy đạt 86%, cao hơn agentic với recall 96%. Điều này cho thấy chất lượng thông tin truy xuất và khả năng suy luận của model cũng ảnh hưởng đến kết quả.
3. **Điểm hòa vốn.** Công thức: `N* = C_index / (cost_agentic − cost_wiki)`. Do sử dụng Ollama local nên chi phí API bằng 0. Nếu ước lượng dựa trên thời gian xử lý và so sánh với agentic RAG, wiki hòa vốn sau khoảng 99 câu hỏi, còn graph cần khoảng 693 câu hỏi.
4. **Đánh giá judge.** Do generator và judge sử dụng cùng model nên cả hai có thể mắc những lỗi suy luận giống nhau. Chưa xác định được tỷ lệ đồng thuận vì chưa hoàn thành kiểm tra thủ công 5 câu hỏi.

**Giới hạn:** Benchmark chỉ có 25 câu hỏi và được thực hiện một lần. Generator và judge sử dụng cùng model nên kết quả có thể bị thiên lệch. Chi phí API bằng 0 do chạy local, chưa tính chi phí điện năng và phần cứng.

## 8. Khuyến nghị

Với corpus hiện tại, flat RAG là lựa chọn hợp lý vì đơn giản, dễ triển khai và accuracy khá cao. Hybrid phù hợp khi cần cải thiện chất lượng mà vẫn đảm bảo tốc độ. GraphRAG nên được sử dụng cho các câu hỏi phức tạp cần kết nối thông tin từ nhiều trang.
