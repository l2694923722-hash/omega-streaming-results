# Whole-book streaming with 2 KiB of recurrent history

吉林省白月壤科技有限公司 · 白月壤Ωlab研究团队 · 林义德

Omega-1B scored 14,772,536 native tokens across all 100 PG-19 test books. The longest contained 1,667,685 tokens without an internal reset. Each stream retained 2,048 bytes of history. On 381,845 WikiText-103 targets, corpus perplexity was 104.92 with resets every 256 inputs and 102.53 with continuous state. All 61 articles reaching a reset improved; the 43-token article tied.

At a 1,536-native-token prompt on a laptop RTX 5070 Ti, peak PyTorch allocation was 1.915 GiB for Omega and 2.117 GiB for Pythia-1B step1000. History alone was 2 KiB and 192 MiB respectively. Each tokenizer covered a different byte count.

The matched-suffix control held 256 recent tokens fixed across 58 articles. Original minus swapped-prefix loss was +0.00023 nats per target (article-paired 95% interval −0.00044 to +0.00088).

## Controlled name–number binding

**同一个问题，换入另一份记忆后，模型会报哪个号码？**

专项训练的 Ω 模型读了两个人的编号。在 `root=1, variant=4` 这道题上，它答 `9729034`。配对记录中，两个人的编号对调。保持问题不变，只换入配对记录的记忆矩阵，模型改答 `1597406`，正是同一个人在那份记录里的编号。

1,024 道题中，模型原本完整答对 586 道。其中 380 道在交换后完整答出了换入记录里的对应号码（64.8%）。把矩阵清零后，完整答对原号码的是 0/1,024。

![交换矩阵与清零后的七位编号预测](matrix-intervention.png)

[查看全部 1,024 条输出并复算 380/586](omega-streaming-results.zip) · [Zenodo 归档](https://doi.org/10.5281/zenodo.24652727)

解压后，逐题输出在 `binding/data/matrix-intervention.json`，复算脚本是 `binding/reproduce.py`。

In a separate experiment, a task-trained Omega variant read two name–number records. We kept the question fixed and exchanged the memory matrix between paired contexts. Of 1,024 prompts, 586 originally produced the correct seven-digit first line. In 380 of those 586, the answer changed to the donor’s number (64.8%, group-bootstrap 95% interval 59.1–70.3%). Zeroing the matrix yielded 0 correct original numbers.

## Recompute

Run `python check_stream.py` from this directory. For intervention counts and intervals install `binding/requirements.txt` and run `python binding/reproduce.py`. Data are evaluation records. These commands recompute statistics from archived outputs.
