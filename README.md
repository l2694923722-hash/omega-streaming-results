# Whole-book streaming with 2 KiB of recurrent history

吉林省白月壤科技有限公司 · 白月壤Ωlab研究团队 · 林义德

Omega-1B scored 14,772,536 native tokens across all 100 PG-19 test books. The longest contained 1,667,685 tokens without an internal reset. Each stream retained 2,048 bytes of history. On 381,845 WikiText-103 targets, corpus perplexity was 104.92 with resets every 256 inputs and 102.53 with continuous state. All 61 articles reaching a reset improved; the 43-token article tied.

At a 1,536-native-token prompt on a laptop RTX 5070 Ti, peak PyTorch allocation was 1.915 GiB for Omega and 2.117 GiB for Pythia-1B step1000. History alone was 2 KiB and 192 MiB respectively. Each tokenizer covered a different byte count.

The matched-suffix control held 256 recent tokens fixed across 58 articles. Original minus swapped-prefix loss was +0.00023 nats per target (article-paired 95% interval −0.00044 to +0.00088).

## Controlled name–number binding

In a separate experiment, a task-trained Omega variant read two name–number records. We kept the question fixed and exchanged the memory matrix between paired contexts. Of 1,024 prompts, 586 originally produced the correct seven-digit first line. In 380 of those 586, the answer changed to the donor’s number (64.8%, group-bootstrap 95% interval 59.1–70.3%). Zeroing the matrix yielded 0 correct original numbers.

## Recompute

Run `python check_stream.py` from this directory. For intervention counts and intervals install `binding/requirements.txt` and run `python binding/reproduce.py`. Data are evaluation records. These commands recompute statistics from archived outputs.
