# Six small language models on matched training targets · 18 December 2026

[Evaluating Tranquillitatis in Omega-1B: Whole-Book Prediction and Exact Recall with 2 KiB of State per Stream](https://doi.org/10.5281/zenodo.25366858) · Technical report 1.4 RC2

**Prediction.** Each run used about 2.55 million parameters and the same 524,288 targets. On 192 new documents, pooled bits per byte averaged 2.6121 for Omega, 2.6532 for RWKV-7, 2.7383 for Mamba-2, 2.7689 for Gated DeltaNet, 2.8225 for GLA and 2.8367 for the Transformer. The paired Omega minus RWKV-7 difference was −0.04115 BPB (99% interval −0.05048 to −0.03207, conditional on three seeds). Each family received 28 runs in the final search. Earlier search budgets differed.

**State and speed.** Small Omega retained 512 bytes per stream. On one book its mean was 3.1908 BPB, compared with 3.2045 for RWKV-7. In the measured implementations, GLA led one-token throughput and the Transformer led 128-token block throughput at 32 streams.

**Recall.** On 1,283 passages across three seeds, the only three full-vocabulary hits occurred on one passage and survived replacement of earlier context. With external candidate lists, accuracy ranged from 27.20% to 28.35%. The separate Omega-1B evaluation uses 2 KiB per stream.

The supplement includes all 23 tables and aggregate measurements for the six-model comparison. The 192 new documents are distinct from the earlier 192 and 102 replay windows. See Appendices B and C for selection, uncertainty and implementation details. The earlier four-model experiment remains available in the 17 December archive.

[Full report and typesetting source](https://doi.org/10.5281/zenodo.25366858) · [Evaluation series](https://doi.org/10.5281/zenodo.24652726)
