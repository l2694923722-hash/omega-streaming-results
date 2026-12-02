# A Billion-Parameter Language Model with 8 Bytes of Dynamic State per Stream

Yide Lin · WhiteMoonsoil Omega Lab · WhiteMoonsoil Technology Co., Ltd. (Jilin Province)

Omega-1B retained 8 bytes of dynamic state per stream and continued next-token scoring after reading 4,096 tokens of book text. Target BPB was 3.4501 at 8 bytes, 1.7702 at the original 2,048 bytes, and 4.0584 with state reset to zero at every step. At 384 bytes, BPB increased by 2.1–2.6% across the two panels.

| Configuration | Bytes per stream | Short BPB | 4,096-token BPB |
| --- | ---: | ---: | ---: |
| Original BF16 | 2,048 | 1.7180 | 1.7702 |
| 8-bit | 1,026 | 1.7182 | 1.7708 |
| Grouped 4-bit | 544 | 1.7322 | 1.7856 |
| 3-bit shared codebook | 384 | 1.7622 | 1.8071 |
| 2-bit shared codebook | 256 | 1.8545 | 1.8849 |
| 1-bit shared codebook | 128 | 2.1847 | 2.2149 |
| 8-byte experimental configuration | 8 | 3.4045 | 3.4501 |
| Zero-state control | 0 | 3.9868 | 4.0584 |

## Evaluation

We used the frozen Omega-1B checkpoint after a 2.0-billion-token continuation stage. The short panel used one passage from each of 48 PG-19 test books. The 4,096-token panel used eight other books and scored the following target passages. Each configuration scored identical target bytes within a panel. The dynamic state was packed and decoded at every token. The recurrence used BF16.

## Memory accounting

Bytes refer to the dynamic recurrent payload retained per stream. Model weights, temporary compute memory, and shared calibration data are separate. The 8-byte and 384-byte configurations used 2,816 bytes and 16,384 bytes of shared calibration data, respectively. This is a teacher-forced text prediction experiment. Inference speed, retrieval, total memory, and whole-book quality were outside this experiment.

[Company website](https://whitemoonsoil.com/news/2026-11-29-omega-streaming.html#omega-eight-byte-state) · [2 KiB streaming report](https://doi.org/10.5281/zenodo.24692022) · [Related GDHT mathematical studies](https://doi.org/10.5281/zenodo.24737129)
