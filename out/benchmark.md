# Benchmark results

25 questions · generator = MODEL_STRONG (`qwen2.5-7b-16k`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 0 / 0 · fast 0 / 0

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 36% | 0% | 9.81 | 1.0 | 52 / 49 | 0.0000 | 0 |
| flat | 82% | 93% | 18.34 | 1.0 | 1006 / 51 | 0.0000 | 0 |
| agentic | 84% | 96% | 55.88 | 3.0 | 3059 / 124 | 0.0000 | 0 |
| wiki | 70% | 14% | 13.22 | 1.0 | 970 / 12 | 0.0000 | 0 |
| graph | 86% | 76% | 39.51 | 1.0 | 2594 / 52 | 0.0000 | 0 |
| hybrid | 84% | 96% | 15.79 | 1.0 | 2798 / 53 | 0.0000 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 25% | 50% | 75% | 100% | 50% | 50% |
| conflict (n=1) | 50% | 50% | 50% | 0% | 50% | 50% |
| cross_component (n=3) | 17% | 83% | 100% | 100% | 100% | 83% |
| multi_hop (n=4) | 50% | 75% | 75% | 75% | 88% | 88% |
| single_hop (n=13) | 38% | 88% | 85% | 58% | 88% | 88% |
| unanswerable (n=2) | 25% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 131 | 152007 / 18778 | 4200.7 | 0.0 |
| graph | 110 | 118031 / 55010 | 11334.0 | 0.0 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q02 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q03 | single_hop | 0.0 | 0.5 | 0.5 | 0.0 | 1.0 | 1.0 |
| q04 | single_hop | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 0.5 | 0.5 | 0.0 | 0.5 | 0.5 |
| q06 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.5 | 0.5 | 0.5 | 1.0 | 1.0 | 0.5 |
| q08 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| q10 | cross_component | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q11 | conflict | 0.5 | 0.5 | 0.5 | 0.0 | 0.5 | 0.5 |
| q12 | single_hop | 0.5 | 1.0 | 0.5 | 1.0 | 1.0 | 0.5 |
| q13 | single_hop | 0.0 | 0.5 | 0.5 | 1.0 | 1.0 | 1.0 |
| q14 | cross_component | 0.5 | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 |
| q15 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q16 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q17 | multi_hop | 0.5 | 0.5 | 0.5 | 0.0 | 1.0 | 1.0 |
| q18 | multi_hop | 0.5 | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 |
| q19 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 0.5 | 0.5 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q21 | aggregation | 0.0 | 0.5 | 1.0 | 1.0 | 0.0 | 0.5 |
| q22 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 0.5 | 1.0 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q24 | unanswerable | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
