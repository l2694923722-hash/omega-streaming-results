# Omega-1B runs on ONNX Runtime

Yide Lin · WhiteMoonsoil Ω-Lab Research Team · Jilin WhiteMoonsoil Technology Co., Ltd.

We ran the frozen Omega-1B checkpoint from the 5-billion-token continuation milestone on ONNX Runtime, carrying state from one token to the next. On the FP32 compatibility test, ONNX and PyTorch predicted the same top token at all 32 positions in the single-stream run and all 128 stream-positions in the four-stream run.

**CPU test environment.** AMD Ryzen 9 8945HX, two CPU threads, ONNX Runtime 1.32.0 with CPUExecutionProvider, ONNX 1.23.2, PyTorch 2.13.0. Each step consumed one input token per stream.

| FP32 compatibility run | Top-token matches | Largest absolute logit difference | PyTorch median step | ONNX Runtime median step |
| --- | ---: | ---: | ---: | ---: |
| 1 stream | 32/32 | 0.0000944 | 288.1 ms | 167.6 ms |
| 4 streams | 128/128 | 0.0000801 | 623.7 ms | 260.9 ms |

**State precision.** In a separate ONNX run with preallocated buffers, we scored the same 947 target tokens (2,956 UTF-8 bytes) from 12 PG-19 books. The two state formats agreed on the top prediction at 946 of 947 positions. Computation within the step used FP32; BF16 describes the state carried between steps.

| Persistent history per stream | Bits per byte | Median step, 1 stream | Median step, 4 streams |
| --- | ---: | ---: | ---: |
| FP32, 4,096 bytes | 1.575621 | 138.8 ms | 173.8 ms |
| BF16, 2,048 bytes | 1.575589 | 129.1 ms | 176.8 ms |

Step times cover the entire batch. The compatibility run used 29 timed steps after three warm-up steps; the state-format run used 24 after five. State sizes count the history carried between steps. Model weights and execution buffers are separate.

The accompanying JSON contains the measured values. Contact: whitemoonsoil@163.com
