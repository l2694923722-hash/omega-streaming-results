# WhiteMoonsoil Ω-Lab · 白月壤研究档案

[Read the paper](https://arxiv.org/abs/2612.29956) · [Run S22 on CPU](https://github.com/l2694923722-hash/tranquillitatis-s22) · [Inspect the data](https://huggingface.co/datasets/WhiteMoonsoil-OmegaLab/omega-1b-streaming-results) · [Discuss on Hugging Face](https://huggingface.co/papers/2612.29956)

## How much history does a model need?

**Predicting the next token.** Omega-1B carries 2 KiB of recurrent state per stream. Between the 2B and 10B continuation checkpoints, pooled loss on 100 PG-19 books fell from 2.71052 to 2.33277 bits per byte. All 100 books improved.

**Recalling a specific digit.** Change one digit 4,096 tokens before the question. The output distribution changed in all 144 test pairs. The later checkpoint answered both versions correctly in 0 of 144 pairs unaided and 112 of 144 with explicit records. [Methods and limitations](https://arxiv.org/abs/2612.29956)

**Resuming a computation.** The separate S22 reference model has 2,552,960 trainable parameters. After 131,072 tokens of repeated sample text, one process saves 512 bytes of recurrent state. Another process loads the same weights and the saved state. In the supplied CPU run, all 8,192 scores at each of the next 32 supplied tokens and the final state matched uninterrupted execution. Resetting the state changed the top prediction at 9 of those 32 positions. [Measurements](https://github.com/l2694923722-hash/tranquillitatis-s22/blob/v1.0.0/docs/resumption.json)

## 在 CPU 上复现静海 S22

[下载完整包](https://github.com/l2694923722-hash/tranquillitatis-s22/releases/download/v1.0.0/Tranquillitatis-S22-v1.0.0.zip) · [模型与分词器](https://huggingface.co/WhiteMoonsoil-OmegaLab/tranquillitatis-s22) · [中文说明](https://github.com/l2694923722-hash/tranquillitatis-s22) · [English guide](https://github.com/l2694923722-hash/tranquillitatis-s22/blob/v1.0.0/README.en.md)

解压后在项目根目录执行以下命令。默认实验在四个位置比较连续运行、跨进程恢复和清空状态三种情形。将最后一条命令换成 `python demo.py --quick` 可以先做短测。

```bash
python verify.py
python -m pip install -r requirements.txt
python demo.py
```

论文中，Omega-1B 每路保留 2 KiB 递归状态，100 本书的预测损失均有改善。但在间隔 4,096 个词元的 144 对数字测试中，模型独立答对一对中两问的次数为 0，加入显式记录后为 112。S22 演示检验另一个问题，即保存 512 字节后能否继续相同的计算。两种状态大小都只计算每路递归状态，共享权重和临时工作区另计。S22 使用合成数据训练的演示权重，原论文的 1B 权重未随包公开。

## Public Zenodo records · 公开归档

Nine records as of 23 December 2026. Each link points to a specific release. Use the DOI on that record when citing its files. The software, papers and datasets carry their own licenses.

|研究方向 · Focus|归档 · Record|版本 · Version|
|---|---|---|
|整书预测与精确召回|[Evaluating Tranquillitatis in Omega-1B](https://zenodo.org/records/25366858) · [arXiv](https://arxiv.org/abs/2612.29956)|1.4 RC2|
|静海开源参考实现|[Tranquillitatis S22 · Omega 2.55M](https://zenodo.org/records/25549723)|1.0.0|
|整书测量与姓名数字绑定|[Whole-book streaming and controlled name–number binding](https://zenodo.org/records/25367129)|v9|
|复算工具|[WhiteMoonsoil Ω-Lab Research Reproduction Toolkit](https://zenodo.org/records/25051746)|1.0.0|
|记忆矩阵移植与记录位置|[Where Does Memory Go?](https://zenodo.org/records/25151222)|1.0|
|状态压缩|[Omega-1B with 384 Bytes of Dynamic State per Stream](https://zenodo.org/records/24754694)|[DOI](https://doi.org/10.5281/zenodo.24754694)|
|运动预测与目标重关联|[Tranquillitatis Beyond Language](https://zenodo.org/records/25453662)|1.1|
|形式化定理与反例|[GDHT Formal Studies](https://zenodo.org/records/25150649)|0.3.0|
|电池热事件预警实验|[Fixed-state early warning across three laboratory datasets](https://zenodo.org/records/25050268)|1.1.0|

[WhiteMoonsoil · 白月壤官网](https://whitemoonsoil.com/) · [whitemoonsoil@163.com](mailto:whitemoonsoil@163.com) · [X @whitemoonsoil](https://x.com/whitemoonsoil)
