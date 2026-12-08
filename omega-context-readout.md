# Context and next-token prediction in Omega-1B

Yide Lin · WhiteMoonsoil Ω-Lab Research Team · Jilin WhiteMoonsoil Technology Co., Ltd.

We evaluated a frozen Omega-1B checkpoint at the 5-billion-token continuation milestone. On 24 PG-19 book excerpts, a bounded inference-time readout reduced next-token loss from 1.65093 to 1.64558 bits per UTF-8 byte (BPB). Loss fell on 19 of the 24 books. The paired decrease was 0.00535 BPB (95% book-bootstrap interval 0.00156 to 0.00906).

| PG-19 excerpts | Scored bytes | Native | Same-book readout | Other-book readout |
| --- | ---: | ---: | ---: | ---: |
| Initial 12 books | 2,956 | 1.57559 | 1.56921 | 1.57613 |
| Separate 24 books | 6,517 | 1.65093 | 1.64558 | 1.65223 |

The CPU ONNX evaluation used a 64-token context preceded by BOS and then scored the continuation one token at a time. Each comparison used identical target bytes. The readout used earlier inputs 17–64 token positions back and added 129 bytes to the native 2,048 bytes of persistent state per stream. The other-book control drew its readout inputs from a different book while keeping the model's recurrent input intact. The same settings were used on both panels.

On the initial 12 books, keeping the last 1, 16, or all 64 context tokens gave 1.63335, 1.59407, and 1.57559 BPB. Replacing the earlier prefix with text from another book while preserving the last 16 tokens gave 1.60117 BPB. A separate intervention that slowed recurrent updates gave 1.57664 BPB with the full context.

The accompanying per-book results give the target byte counts and summed natural-log losses. To recompute each corpus BPB, divide the sum of losses by the total target bytes times ln(2).

Contact: whitemoonsoil@163.com
