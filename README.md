# Whole-book streaming with 2 KiB of recurrent history

[**arXiv:2612.29956**](https://arxiv.org/abs/2612.29956) · [**Research archive · 九项公开归档**](ARCHIVE.md) · [**S22 on CPU · 开源实现**](https://github.com/l2694923722-hash/tranquillitatis-s22) · [Hugging Face](https://huggingface.co/papers/2612.29956)

Omega-1B uses 2 KiB of recurrent state per stream. The separate S22 reference uses 512 bytes per stream and includes synthetic demo weights. [Run the cross-process test](https://github.com/l2694923722-hash/tranquillitatis-s22/blob/v1.0.0/README.en.md) or [browse the archived measurements](https://zenodo.org/records/25367129).

## Omega Tide on Tranquillitatis II · 24 December 2026

[**Digit Recall Across 4,096 Tokens with 512 Bytes of State**](papers/Omega-Tide-v1.1.pdf) · Technical report 1.1 · Yide Lin and WhiteMoonsoil Ω-Lab Research Team

[DOI 10.5281/zenodo.25600685](https://doi.org/10.5281/zenodo.25600685) · [Zenodo](https://zenodo.org/records/25600685) · [Hugging Face PDF](https://huggingface.co/datasets/WhiteMoonsoil-OmegaLab/omega-1b-streaming-results/blob/main/Omega-Tide-v1.1.pdf)

Omega Tide scored 2.2381 bits per byte on the shared 192-document panel and 2.3745 on a fresh panel. With 512 bytes of persistent state per language stream, it answered all 40 controlled digit questions correctly in each of three fits after a gap of 4,096 tokens. Greedy completion on LAMBADA remained difficult at 27/3,849. The report compares complete systems. Section 2.5 accounts for additional training and repeated exposure to the same text. The second-generation implementation and weights remain private.

## Streaming motion prediction and object re-association · 20 December 2026

[Tranquillitatis Beyond Language](https://doi.org/10.5281/zenodo.25453662) · Motion report 1.1 · [PDF](https://zenodo.org/records/25453662/files/Tranquillitatis-Motion-v1.1-bw-en.pdf) · [Manuscript, tables and checks](https://zenodo.org/records/25453662/files/Tranquillitatis-Motion-v1.1-bw-source-and-tables.zip)

This companion study measures state per tracked object. At 262,144 records, packing the motion state from 128 to 44 bytes reduced incremental GPU allocation from 32 to 12 MiB. Median update time for 512 tracks rose from 0.718 to 1.291 ms. A separate 128-byte variant with four bytes for box size passed both halves of 96.19% of the aerial re-association pairs. The velocity Kalman baseline with box size passed 96.49%.

## Six small language models on matched training targets · 18 December 2026

[Evaluating Tranquillitatis in Omega-1B: Whole-Book Prediction and Exact Recall with 2 KiB of State per Stream](https://doi.org/10.5281/zenodo.25366858) · Technical report 1.4 RC2

**Prediction.** Each run used about 2.55 million parameters and the same 524,288 targets. On 192 new documents, pooled bits per byte averaged 2.6121 for Omega, 2.6532 for RWKV-7, 2.7383 for Mamba-2, 2.7689 for Gated DeltaNet, 2.8225 for GLA and 2.8367 for the Transformer. The paired Omega minus RWKV-7 difference was −0.04115 BPB (99% interval −0.05048 to −0.03207, conditional on three seeds). Each family received 28 runs in the final search. Earlier search budgets differed.

**State and speed.** Small Omega retained 512 bytes per stream. On one book its mean was 3.1908 BPB, compared with 3.2045 for RWKV-7. In the measured implementations, GLA led one-token throughput and the Transformer led 128-token block throughput at 32 streams.

**Recall.** On 1,283 passages across three seeds, the only three full-vocabulary hits occurred on one passage and survived replacement of earlier context. With external candidate lists, accuracy ranged from 27.20% to 28.35%. The separate Omega-1B evaluation uses 2 KiB per stream.

[Tables and measurements (ZIP)](https://github.com/l2694923722-hash/omega-streaming-results/raw/main/omega-benchmarks-2026-12-18.zip) · [Summary (JSON)](https://github.com/l2694923722-hash/omega-streaming-results/raw/main/omega-benchmarks-2026-12-18.json) · [Paper (PDF)](https://zenodo.org/records/25366858/files/Omega-1B-Tranquillitatis-v1.4-rc2-en.pdf?download=1)

## Whole-book prediction and exact recall · 17 December 2026

[Evaluating Tranquillitatis in Omega-1B: Whole-Book Prediction and Exact Recall with 2 KiB of State per Stream](https://doi.org/10.5281/zenodo.25317404) · Technical report 1.3 RC9

**Whole books.** With 2 KiB of history per stream, Omega-1B reduced pooled bits per byte (BPB) from 2.71052 to 2.33277 across 100 PG-19 test books and from 2.72016 to 2.33394 across 24 screened books as continuation training increased from 2B to 10B targets. Loss fell on every book. Both checkpoints used the same hardware and precision for the 24-book comparison. The PG-19 runs used different setups.

**Exact recall.** The later checkpoint completed 1 of 1,283 reserved LAMBADA items exactly. The same answer was possible with the last 32 tokens alone. In a synthetic test with a 4,096-token gap, both variants had to be correct. Native state passed 0/144 pairs and the system with explicit records passed 112/144.

**Matched pilot.** Omega, Transformer, Mamba-2 and RWKV-7 each used about 2.56M parameters and 524,288 training targets per run. At 32 streams, Omega had the highest single-step throughput and Transformer had the highest block throughput. RWKV-7 had the lowest pooled window and single-book BPB. The 512 B end-of-book history belongs to the small Omega model. The 80M comparison covers two Omega variants.

The archive contains all 20 tables, screened book aggregates and numerical trial summaries. The earlier offline toolkit reproduces selected historical results only.

[Results guide](https://github.com/l2694923722-hash/omega-streaming-results/blob/main/omega-benchmarks-2026-12-17.md) · [JSON](https://github.com/l2694923722-hash/omega-streaming-results/blob/main/omega-benchmarks-2026-12-17.json) · [Tables and summaries (ZIP)](https://github.com/l2694923722-hash/omega-streaming-results/raw/main/omega-benchmarks-2026-12-17.zip) · [Paper (PDF)](https://zenodo.org/records/25317404/files/Omega-1B-Tranquillitatis-v1.3-rc9-en.pdf?download=1)

## Language prediction and factual recall · 15 December 2026

On 177 screened bilingual passages, native loss fell from 1.50292 BPB at 6B to 1.46587 at 10B. The enhanced system reached 1.40690 BPB at the same 10B checkpoint. A separate long-document recall test measured final answers independently of the prediction improvement. Three assisted systems each passed 29/64 groups. This update reports aggregates only. The earlier reproduction toolkit does not recompute these results.

[Bilingual paper 1.1](https://doi.org/10.5281/zenodo.25222934) · [Report](https://github.com/l2694923722-hash/omega-streaming-results/blob/main/omega-benchmarks-2026-12-15.md) · [Aggregate JSON](https://github.com/l2694923722-hash/omega-streaming-results/blob/main/omega-benchmarks-2026-12-15.json)

## Recompute the published results

Download and extract the [v1.0.0 reproduction toolkit](https://zenodo.org/records/25051746). In the folder containing `run.py`, use any desktop CPU with Python and run:

```sh
python run.py omega
```

The command checks the packaged files and recomputes **2.710525 bits per byte (BPB)** from 100 PG-19 book records and **1,994.6 output tokens/s** from 15 archived GPU timing measurements. It runs offline using the Python standard library. A fresh hardware benchmark requires a separate inference run. If you try the command, [share your result or the first error](https://github.com/l2694923722-hash/omega-streaming-results/issues) with your OS, Python version and toolkit version.

For the separate state-budget experiment, see [prediction quality from 2,048 bytes down to 8 bytes per stream](state-compression/README.md).

## Project terminology

Omega (Ω) is the model family built on the Tranquillitatis (静海) recurrent architecture. Tide (潮汐) names the G*DHT mathematical framework. DeltaRegister (△) is the optional register used in designated retrieval experiments. Breccia (角砾) names the state-compression techniques, and Flumen (河流) the shared-table mechanism. Each result below identifies the checkpoint and configuration measured.

## December 2026 benchmark update

Mixed INT8 reached **1,994.6 output tok/s** on one RTX PRO 6000 Blackwell Server Edition. On 9 December this run ranked **1/11 in a filtered LocalMaxxing snapshot** (parameter-size-1 filter, batch 1, discrete GPU, 96 GB). The report lists all 11 runs, BF16 local measurements, retrieval controls and the subject-number challenge. [Report and ranking table](https://github.com/l2694923722-hash/omega-streaming-results/blob/main/omega-benchmarks-2026-12-09.md) · [Official run](https://www.localmaxxing.com/en/runs/cmxefq0d00031px01ofachbsa) · [Data](https://huggingface.co/datasets/WhiteMoonsoil-OmegaLab/omega-1b-streaming-results/blob/main/omega-benchmarks-2026-12-09.json)


## ONNX update: CPU latency and passage BPB

On a two-thread CPU, median single-stream time fell from 143.85 to 61.57 ms (2.34×). At 947 historical target positions the optimized export preserved all scores and BF16 state elements. A separate calibrated readout reduced BPB from 1.61200 to 1.58522 across 24 further PG-19 book passages (24/24 improved). It adds a 64 MiB shared table; each stream carries 2,048 bytes of history. [Benchmark report](onnx-runtime-update.md) · [Per-book measurements](onnx-runtime-update.json)

## Omega-1B runs on ONNX Runtime

The frozen 5-billion-token checkpoint ran on a two-thread CPU. In the FP32 compatibility test, ONNX Runtime and PyTorch agreed on the top token at 32/32 single-stream and 128/128 four-stream positions. A separate ONNX run carried 2,048 bytes of BF16 history per stream. [CPU benchmark and test conditions](onnx-runtime-report.md) · [Measured values](onnx-runtime-results.json)



Jilin WhiteMoonsoil Technology Co., Ltd. · WhiteMoonsoil Ω Lab Research Team · Yide Lin



Ω-1B was pretrained on a total of 2 billion tokens. This is a severely limited pretraining budget for a 1-billion-parameter language model. The streaming results reported here are from that checkpoint. Omega-1B scored 14,772,536 native tokens across all 100 PG-19 test books. The longest contained 1,667,685 tokens without an internal reset. Each stream retained 2,048 bytes of history. On 381,845 WikiText-103 targets, corpus perplexity was 104.92 with resets every 256 inputs and 102.53 with continuous state. All 61 articles reaching a reset improved; the 43-token article tied.



At a 1,536-native-token prompt on a laptop RTX 5070 Ti, peak PyTorch allocation was 1.915 GiB for Omega and 2.117 GiB for Pythia-1B step1000. History alone was 2 KiB and 192 MiB respectively. Each tokenizer covered a different byte count.



The matched-suffix control held 256 recent tokens fixed across 58 articles. Original minus swapped-prefix loss was +0.00023 nats per target (article-paired 95% interval −0.00044 to +0.00088).



## Controlled name–number binding



In a separate experiment, a task-trained Omega variant read two name–number records. We kept the question fixed and exchanged the memory matrix between paired contexts. Of 1,024 prompts, 586 originally produced the correct seven-digit first line. In 380 of those 586, the answer changed to the donor’s number (64.8%, group-bootstrap 95% interval 59.1–70.3%). Zeroing the matrix yielded 0 correct original numbers.



In the archived row with root=1 and variant=4, the model originally answered 9729034. After the swap it answered 1597406, the number assigned to the same person in the donor context.



![Seven-digit retrieval after swapping or zeroing the matrix](matrix-intervention.png)



[Download the archived outputs and scoring scripts](omega-streaming-results.zip). Extract the archive before running the commands below.



## Numeric retrieval at two history budgets



On 96 paired prompts, the system retrieved the requested number 7 times at 4 KiB and 93 times at 16 KiB. [Read the report and inspect the per-prompt results](capacity-96.md).



## Recompute



Run `python check_stream.py` from this directory. For intervention counts and intervals install `binding/requirements.txt` and run `python binding/reproduce.py`. Data are evaluation records. These commands recompute statistics from archived outputs.



## Links



[Research note (Chinese)](https://whitemoonsoil.com/news/2026-11-29-omega-streaming.html) | [Archived data and citation (Zenodo)](https://doi.org/10.5281/zenodo.24652727)





## A billion-parameter language model with 8 bytes of dynamic state per stream



Omega-1B retained 8 bytes of dynamic state per stream and continued next-token scoring after reading 4,096 tokens of book text. Target BPB was 3.4501 at 8 bytes, 1.7702 at the original 2,048 bytes, and 4.0584 with state reset to zero at every step. At 384 bytes, BPB increased by 2.1–2.6% across the two panels.



[Technical note](https://doi.org/10.5281/zenodo.24754694) · [2 KiB streaming report](https://doi.org/10.5281/zenodo.24692022) · [GDHT Formal Studies](https://doi.org/10.5281/zenodo.24737129) · [Company report](https://whitemoonsoil.com/news/2026-11-29-omega-streaming.html)



[Results table](state-compression/README.md)



[Context and next-token prediction at the 5-billion-token milestone](omega-context-readout.md) · [Per-book measurements](omega-context-readout.jsonl)
