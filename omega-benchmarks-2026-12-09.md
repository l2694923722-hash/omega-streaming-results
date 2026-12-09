# Ω-1B benchmark and language-behavior update

WhiteMoonsoil Ω-Lab Research Team · 8–9 December 2026

## Community speed measurements

On a single RTX PRO 6000 Blackwell Server Edition (96 GB), the 5B-training-token mixed-INT8/FP32 variant recorded **1,994.6 output tokens/s**. On 9 December it ranked **1 of 11 runs** returned by LocalMaxxing's discrete-GPU, 96 GB, batch-1, parameter-size-1 filter. This cohort includes sub-billion-parameter models and different GPU configurations. A run measures decoding speed on its own workload. The single-GPU hardware page has a different scope. [Official run](https://www.localmaxxing.com/en/runs/cmxefq0d00031px01ofachbsa) · [Hardware page](https://www.localmaxxing.com/en/hardware/rtx-pro-6000-blackwell-server-edition?gpus=1) · [Filter and source rows](https://www.localmaxxing.com/api/leaderboard?paramSize=1&batchSize=1&memTier=96&hwClass=DISCRETE_GPU)

| Rank in snapshot | Model and official run | Hardware group | Precision label | Output tok/s |
| ---: | --- | --- | --- | ---: |
| 1 | [omega-1b-5b-lookup-head-w8a8](https://www.localmaxxing.com/en/runs/cmxefq0d00031px01ofachbsa) | RTX PRO 6000 Blackwell Server Edition | mixed-INT8-FP32 | 1,994.60 |
| 2 | [MobileLLM-125M](https://www.localmaxxing.com/en/runs/cmtifkl7l04d6p401fy8pqoz5) | RTX PRO 6000 Blackwell | Q8_0 | 1,271.35 |
| 3 | [Qwen2.5-0.5B-Instruct](https://www.localmaxxing.com/en/runs/cmtifkr3w04dfp401cr3cb4q4) | RTX PRO 6000 Blackwell | Q8_0 | 1,060.05 |
| 4 | [MobileLLM-350M](https://www.localmaxxing.com/en/runs/cmtifkn1s04d9p401laho4ayx) | RTX PRO 6000 Blackwell | Q8_0 | 980.79 |
| 5 | [SmolLM2-360M-Instruct](https://www.localmaxxing.com/en/runs/cmtifkp9504dcp4010bp1ufdx) | RTX PRO 6000 Blackwell | Q8_0 | 968.11 |
| 6 | [Qwen3-0.6B-GGUF](https://www.localmaxxing.com/en/runs/cmtifksy104djp4010zdex11q) | RTX PRO 6000 Blackwell | Q4_K_M | 956.36 |
| 7 | [Qwen3.5-0.8B](https://www.localmaxxing.com/en/runs/cmr0jekxh00gyld01diqiz8un) | RTX PRO 6000 Blackwell | BF16 | 778.37 |
| 8 | [Llama-3.2-1B-Instruct-GGUF](https://www.localmaxxing.com/en/runs/cmtickjiu03g4p401y8kfx4f6) | RTX PRO 6000 Blackwell | Q8_0 | 699.91 |
| 9 | [gemma-3-1b-it](https://www.localmaxxing.com/en/runs/cmtifkv5t04dmp4018mq25c9h) | RTX PRO 6000 Blackwell | Q4_K_M | 664.26 |
| 10 | [LFM3-1.7B-GGUF](https://www.localmaxxing.com/en/runs/cmvsz718x08hjs601e84x5hcx) | RTX PRO 6000 Blackwell Workstation Edition | Q4_K_M | 300.90 |
| 11 | [LFM3-1.7B-GGUF](https://www.localmaxxing.com/en/runs/cmvsz6tb808hgs6019kp3i3lb) | RTX PRO 6000 Blackwell Workstation Edition | Q4_K_M | 176.60 |

On the same PRO GPU the three local BF16 measurements were **1,452.0, 1,448.7 and 1,455.4 tok/s**, median **1,452.0**. The public ranked run above uses mixed INT8. The laptop mixed-INT8 run recorded **955.9 tok/s** on an RTX 5070 Ti Laptop GPU with 12 GB. LocalMaxxing displays a desktop 16 GB label for that run. Follow-up laptop rounds varied substantially with the measurement conditions. [Laptop run](https://www.localmaxxing.com/en/runs/cmxeel51r002xpx01x6iswop4) · [Hardware-label issue](https://github.com/LottoLottoLotto/localmaxxing-cli/issues/37)

Inferometer published **7.51 generated tok/s** for ONNX Runtime on CPU, concurrency one, on a restricted quick profile up to 512 tokens. Cache status was unverified on two performance tests. The report supplied no relative machine standing. TokenMark's run status at this check was **extracted**. HWBench acknowledged receipt for review. [Inferometer report](https://inferometer.fyi/r/hMYyOLUoBxUG) · [TokenMark submission](https://tokenmark.app/submit?tab=result&id=YPM7RvnszhtC4FS4UZhm)

## Retrieval and language controls

At nominal 8K context, the eight RULER NIAH retrieval tasks contained 32 prompts each. The model-only control scored **0.00%**; the system with an explicit external register scored **78.52%** (macro average). Four examples per task had previously been inspected. On the other 224 the system scored 78.57%. The register uses additional storage. In a separate synthetic wording control it scored 256/256 with supported record syntax and 0/256 with paraphrased records. The team posted these results to the maintainers for consideration; this is a retrieval subset and its official leaderboard inclusion is unconfirmed. [Result submission](https://github.com/NVIDIA/RULER/issues/119#issuecomment-7537012738) · [Wording control](https://github.com/NVIDIA/RULER/issues/119#issuecomment-7537044225)

In a separate test of the frozen native 2 KiB state, 20 noun pairs were used to fit a number-sensitive state direction and 20 different pairs were tested. At 5B, pluralizing the subject increased the relative odds of *are* in 40/40 noun–phrase combinations. All 80 forced choices still preferred *is* (40/80 correct). Targeted state changes shifted the verb preference more than equal-length random changes: +1.123 natural-log odds, noun-paired 95% bootstrap interval [0.938, 1.279]. At 6B the same native PyTorch comparison yielded +1.123 [0.932, 1.282]. In an exploratory challenge, 24 further nouns were used to construct pairs with identical words and opposite subject number. At both 5B and 6B, only **3/48 pairs** moved toward the verb appropriate for the subject. These short English templates show a number-sensitive signal and a clear limit in assigning it to the subject. They do not establish general role binding or an emergence threshold.

## CPU and prediction quality

The 8 December ONNX run on two CPU threads reduced median single-stream step time from **143.85 to 61.57 ms** (2.34×). A separate calibrated readout improved **1.61200 to 1.58522 BPB** on longer English passages from 24 further PG-19 books (25,559 target bytes; all 24 improved). The calibrated version uses 64 MiB of shared statistics in addition to the 2 KiB recurrent history per stream. [Full report](https://github.com/l2694923722-hash/omega-streaming-results/blob/main/onnx-runtime-update.md)

[Measurements](omega-benchmarks-2026-12-09.json) · [Dataset](https://huggingface.co/datasets/WhiteMoonsoil-OmegaLab/omega-1b-streaming-results) · [Versioned archive](https://doi.org/10.5281/zenodo.24652726) · [WhiteMoonsoil research](https://whitemoonsoil.com/research/)
