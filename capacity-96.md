# Numeric retrieval on the same 96 prompts: 7 correct at 4 KiB, 93 at 16 KiB

The WhiteMoonsoil Ω streaming system read multiple key–value records and returned the number for the requested key. Both configurations used the same fixed layout. The per-stream history budgets exclude model weights and temporary working memory.

We fixed both configurations before generating 32 prompts per seed (43, 44, 45) for RULER `niah_multikey_2` at nominal length 8,192. Both configurations answered 7 prompts correctly, only the 16 KiB configuration answered another 86 correctly, and both missed 3. In the chart below, each cell represents one prompt. Green indicates a hit and gray a miss.

[Per-prompt results and shard hashes](capacity-96.json). A hit requires the reference decimal string, including any leading zeros, to appear among the decimal strings in the response.

---

# 同样 96 道数字检索题，每路历史从 4 KiB 增至 16 KiB，答对数从 7 增至 93

白月壤 Ω 流式系统读取含有多组键值的输入，按问题指定的键返回数字。两档配置使用同一固定布局和相同的 96 道题。4 KiB 与 16 KiB 指每路历史预算，权重和临时工作内存另计。

![每个种子下，两档配置在相同32题上的逐题结果](capacity-96.png)

题目来自 RULER 的 niah_multikey_2，标称长度为 8,192。先固定配置，再用种子 43、44、45 各生成 32 题。两档均命中 7 题，仅 16 KiB 命中 86 题，两档均未命中 3 题。

[下载逐题结果与分片 SHA-256](capacity-96.json)。每行给出题号、参考数字串和两档最终回答中出现的十进制数字串。保留前导零，按参考串是否出现在对应列表中计分。该结果描述这一个数字检索子任务上的系统表现。

吉林省白月壤科技有限公司 · 白月壤Ωlab研究团队 · 林义德
