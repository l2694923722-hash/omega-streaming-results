# Evaluating Tranquillitatis in Omega-1B: Whole-Book Prediction and Exact Recall with 2 KiB of State per Stream

*A Recurrent Architecture for Bounded-State Long-Context Modeling*

Yide Lin and WhiteMoonsoil Ω-Lab Research Team · 17 December 2026 · Technical report 1.3 RC9

## Whole-book prediction

Omega-1B retains 2 KiB of history per stream. From 2B to 10B continuation targets, pooled bits per byte (BPB) fell from 2.71052 to 2.33277 on 100 PG-19 test books. On a further 24 screened books, pooled BPB fell from 2.72016 to 2.33394. Loss fell on every book in both panels.

## Exact recall

On 1,283 reserved LAMBADA items, exact whole-word completions rose from 0 to 1. The last 32 tokens sufficed for that answer. In a separate synthetic task, changing a digit 4,096 tokens before the query changed the native output distribution in 144/144 pairs. The native model answered both versions correctly in 0/144 pairs. With explicit records, the system answered both correctly in 112/144 pairs and passed 56/72 groups of 36 questions.

## Four small models

Each run used 524,288 training targets and about 2.56 million parameters. The table reports aggregate input throughput at 32 streams. Single-step and block measurements use different input sizes.

| Model | Window BPB | One book BPB | History at book end | Step tokens/s | Block tokens/s | Candidate accuracy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Omega | 2.8453 | 3.4152 | 512 B | 25,981 | 70,665 | 27.07% |
| Transformer | 2.8491 | 3.4282 | 100.9 MiB | 9,790 | 969,422 | 24.50% |
| Mamba-2 | 2.8924 | 3.4194 | 214 KiB | 6,146 | 197,984 | 26.66% |
| RWKV-7 | 2.8320 | 3.3827 | 34 KiB | 6,238 | 54,734 | 27.80% |

All four models scored 0/1,283 in full-vocabulary whole-word generation. At 32 streams, peak allocations were 450.09, 187.90, 326.38 and 172.93 MiB in table order.

## Reading the data

- Tables 2 and 7 compare four small implementations on the same 524,288 training targets per run. Table B2 compares two Omega variants at each scale. The 80M comparison is within Omega.
- BPB is total negative log likelihood in nats divided by UTF-8 bytes and ln(2). The small models read one book. The 1B checkpoint comparison uses separate 100-book and 24-book panels.
- The 100-book comparison uses an archived early run and a later run on different setups. The screened 24-book comparison uses identical hardware and precision. Exact-match screening covers the available training inventory.
- State per stream excludes weights, shared tables and workspace. Throughput measures aggregate input tokens per second across streams on one implementation and hardware setup.
- R18 uses explicit records. The 72 synthetic groups each require all 36 answers for a pass. The 144 pairs require both versions correct. The 1,283 reserved natural-text examples use a separate greedy whole-word test.
- Tables 12 and 13 concern 341 development items. Table 14 concerns reserved items. Candidate-assisted measures supply choices. Section 6 uses AI-generated questions.
- Trial numbers 1 to 3 preserve the paired order in Table B1. Blank timing fields indicate unmeasured trials. Prefix measurements in B3 use nested subsets of the same book.

The JSON file contains all 20 tables as printed, the screened book aggregates and numeric trial summaries. The ZIP also contains separate CSV files. The window_and_book file uses new_nats for window loss in nats per token, all/story/zh/en for window BPB, continuous/reset for whole-book BPB, and step1/step32/block32 for input tokens per second. State uses bytes and peak allocation uses MiB. Trial indices replace run identifiers. Files contain statistics only. The paper gives the evaluation conditions and limitations.

[Project repository](https://github.com/l2694923722-hash/omega-streaming-results) · [Dataset](https://huggingface.co/datasets/WhiteMoonsoil-OmegaLab/omega-1b-streaming-results) · [Evaluation archive](https://doi.org/10.5281/zenodo.24652726)

PDF SHA-256 fea40ffedc37a4afb923badbd317ab7063af2cb4ae20a0f70f07ae2e7767d7d0
