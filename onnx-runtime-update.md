# Ω-1B on ONNX Runtime: faster CPU inference and lower passage BPB

WhiteMoonsoil Ω-Lab Research Team · Jilin WhiteMoonsoil Technology Co., Ltd. · 2026-12-08

We evaluated the frozen 5-billion-token continuation checkpoint on CPU. An optimized export reproduced the original export's predictions on the historical evaluation. A second export applied a calibrated readout to improve next-token probabilities. Both carry 2,048 bytes of BF16 recurrent history per stream.

## CPU step time

| Streams per batch | Original export | Optimized export | Speed ratio |
|---|---:|---:|---:|
| 1 | 143.85 ms | 61.57 ms | 2.34× |
| 4 | 212.47 ms | 90.47 ms | 2.35× |

Each value is the median of 48 warmed steps on a two-thread ONNX Runtime 1.32.0 CPU session with preallocated buffers. The two exports ran in interleaved order on identical inputs. Four-stream time covers the entire batch. External weight storage fell from 4,013,924,352 to 1,926,565,888 bytes. Across 947 scored positions on historical passages from 12 PG-19 books, all vocabulary scores and 969,728 BF16 state elements matched exactly. Both exports scored 1.575589 BPB.

## Next-token prediction

| PG-19 passage panel | Target UTF-8 bytes | Original BPB | Calibrated BPB | Books improved |
|---|---:|---:|---:|---:|
| Historical, 12 books | 2,956 | 1.57559 | 1.54747 | 9/12 |
| Short passages, 24 held-out books | 5,806 | 1.57909 | 1.54615 | 22/24 |
| Independently selected longer passages, 24 further books | 25,559 | 1.61200 | 1.58522 | 24/24 |

The calibration used shared reference statistics from 511 books and coefficients fitted on 23 separate development books. It adds a 64 MiB shared table and model-level constants. Per-stream recurrent history stays at 2 KiB. Model weights, shared data and execution buffers have separate memory costs. In a second, interleaved timing run, the optimized and calibrated exports took 65.22 and 64.55 ms per single-stream step, respectively. Four-stream medians in that run were 577.57 and 611.06 ms, illustrating the variability in workstation load.

The longer confirmation used a locked readout and deterministic selection of 24 books outside the local evaluation panels and the corpus used to compute the reference statistics. Each book contributed one continuous 192-word passage. We screened target-overlapping exact 12-word matches against the reference corpus. Full base-pretraining overlap is unknown. Each evaluation started with a beginning-of-sequence marker and 64 prefix tokens, then scored the observed continuation. BPB is total negative log probability in bits divided by total target UTF-8 bytes.

On the longer panel the reduction was **0.02678 BPB** (paired 95% book-bootstrap interval **0.01999–0.03479**, 20,000 resamples). A frequency-only calibration scored 1.59852. The compiled calibrated graph was checked directly on the historical and short panels. The longer confirmation applied the same locked readout to scores from the optimized ONNX graph. These measurements cover English book passages; the original whole-book evaluation has its own protocol.

[Machine-readable measurements](onnx-runtime-update.json) · [Earlier ONNX report](https://github.com/l2694923722-hash/omega-streaming-results/blob/main/onnx-runtime-report.md) · [Company research note](https://whitemoonsoil.com/news/2026-11-29-omega-streaming.html)
