# Numeric retrieval on 96 prompts: 7 correct at 4 KiB, 93 at 16 KiB

The WhiteMoonsoil Ω streaming system read multiple key–value records and returned the number for the requested key. Both configurations used the same fixed layout. The per-stream history budgets exclude weights and temporary working memory.

We fixed the configurations before generating 32 prompts per seed (43, 44, 45) for RULER niah_multikey_2 at nominal length 8,192. Both configurations answered 7 prompts correctly, only the 16 KiB configuration answered another 86 correctly, and both missed 3.

![Per-prompt hits and misses at two history budgets](capacity-96.png)

[Per-prompt results and shard hashes](capacity-96.json). A hit requires the reference decimal string, including any leading zeros, to appear among the decimal strings in the response.

Jilin WhiteMoonsoil Technology Co., Ltd. · WhiteMoonsoil Ω Lab Research Team · Yide Lin
