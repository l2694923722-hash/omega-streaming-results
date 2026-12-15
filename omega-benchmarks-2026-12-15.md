# Omega-1B language prediction and factual recall

15 December 2026 · [Bilingual report, public edition 1.1](https://doi.org/10.5281/zenodo.25222934) · [Aggregate JSON](omega-benchmarks-2026-12-15.json)

On 177 screened Chinese and English passages, the enhanced system reduced prediction loss by **4.02%** relative to the native model at the same 10B checkpoint. In a separate long-document test, all three assisted systems passed **29 of 64 groups**.

## Prediction on matched passages

The 6B and 10B labels count valid prediction targets from the same continuation point. Each row compares the same text across systems. Lower bits per byte (BPB) indicate better prediction.

| Text collection | Native 6B | Native 10B | Enhanced 10B |
| --- | ---: | ---: | ---: |
| Fixed three-domain set | 1.35285 | 1.33868 | 1.26700 |
| New bilingual passages | 1.53152 | 1.48355 | 1.43149 |
| Screened subset | 1.50292 | 1.46587 | 1.40690 |
| English book excerpts | 1.57938 | 1.51254 | 1.48549 |

The 177 passages form a subset of the new bilingual collection. Screening covered only the training material available for comparison. At the fixed 10B checkpoint, loss fell on 139 of 177 passages. The 95% interval for the change in BPB was −0.0732 to −0.0463.

The 2 KiB figure covers history per stream. Model weights, runtime workspace and additional storage are separate costs. The earlier **2B** checkpoint scored **2.710525 BPB** across all 100 PG-19 test books. The corresponding whole-book score at 10B remains unknown.

## Supplementary comparison of assisted systems

The reference system and V8 each met the joint success criterion in 52/96 groups. V8.1 passed 60/96. The paired 95% interval for the difference in pass rates between V8.1 and the reference ranged from −2.08 to +18.75 percentage points.

## Two-entity recall in long documents

This 64-group recall test was separate from the enhanced prediction evaluation. The 4.02% reduction in BPB applies only to the screened passages. All three assisted systems used the same 10B base model. Passing a group required correct answers for both entities across all instances and all three question forms. Both error columns count incorrect final answers under one fixed question form.

| Assisted system | Wrong answers on updates | Wrong answers on retention | Groups passed |
| --- | ---: | ---: | ---: |
| Reference | 140/256 | 24/256 | 29/64 |
| V8.1 | 124/256 | 10/256 | 29/64 |
| V8.2 | 124/256 | 10/256 | 29/64 |

Individual errors fell while group success held steady. V8.2 and the reference each passed 13 groups missed by the other. Their paired difference was zero percentage points, with a 95% interval from −15.63 to +15.63 points.

## What exact reproduction requires

Lean 4 checked the mathematical specification of a single stream. When two histories yield different specified outputs after a common continuation, any deterministic system reproducing those outputs exactly must distinguish the histories. This condition leaves the choice of architecture open. Hardware behavior requires separate tests.

In a controlled observation, eight equal-length synthetic prefixes shared the same 256-token suffix. The eight resulting score vectors were distinct, yet all had the same top choice. Matching the top choice alone would miss these differences. The minimum necessary history budget remains unknown.

This release contains aggregate results only. The earlier reproduction toolkit covers earlier measurements and cannot recompute the results in this update.
