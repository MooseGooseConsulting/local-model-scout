# 4x RTX PRO 6000 Blackwell

**What it's for:** coding agents with long context. At least two sessions of 256K tokens at once. Models bigger than the card memory are welcome.
**Searched through:** not set. The 2026-12-21 pass ran one release search and stopped before two in a row came up empty.

## In use here
DeepSeek-V4.1-Flash-1214 on Hyperflare (Flare) 0.7.8, since 2026-12-22. Weights are the maker's MXFP4 and FP8. KV is FP4 and FP8, as DeepSeek designed it. 64 requests at most, DSpark drafting up to 7 tokens, lookup table in RAM, no saved sessions in RAM.

Measured here 2026-12-22 on short coding tasks, tok/s for each request:

| | 1 request | 8 at once | 16 at once |
|---|---|---|---|
| DeepSeek V4.1 Flash, writing | 567 | 220 | 149 |
| DeepSeek V4.1 Flash, reading | 24,420 | 7,820 | 4,830 |
| Mistral 5 Flash on Flare 0.7.9, writing | 201 | 103 | 73 |
| Mistral 5 Flash on Flare 0.7.9, reading | 7,440 | 1,580 | 780 |

DeepSeek stayed: it's faster, and it scores higher on Terminal-Bench 4.1 (53.0 to 44.4). Mistral is still installed, switched off.

## The options, side by side
This table is from before that, so its pick is out of date.

Worked out 2026-12-21. "Full sessions" means 256K tokens each, all open at once. Each card has 95.6 GiB usable. Every speed is the author's own.

| Option | Weights | Drafter | Engine | KV | KV per 256K session | Full sessions that fit | Memory per card | RAM | Speed | Measured on |
|---|---|---|---|---|---|---|---|---|---|---|
| **[DeepSeek-V4.1-Flash-1214](deepseek-v4.1-flash-1214.md)** | maker's 4-bit and 8-bit, 510 GB | DSpark, 7 | vLLM-Moet r43 | 4-bit | 1.8 GiB | 24 by memory, limit 8 | 89.9 GiB: weights and drafter 71.6, KV 10.8, other 7.5 | 253 GiB | reads 34K tok/s at 196K; writes 859 alone, 2,078 with 8 | four Workstation cards, 425 W |
| Same model on Flare (now in use, on 0.7.8) | maker's, repacked without loss, 517 GB | DSpark, 7 | Flare 0.7.4 | 4-bit (from the code and the sum) | 0.9 GiB | 85 by memory, limit 64 | fills the card: weights and drafter 71.6, KV 18.8, other up to 5.2 | 253 GiB; author asks for 320 or more | reads 86K tok/s at 128K; writes 479 alone, 1,568 with 8 (different test) | four cards, 600 W |
| **[Kimi K3.1 Pro](kimi-k3.1-pro.md)** (lead) | 1.15-bit, 425 GiB | DFlash2, 5 | Flare | 8-bit | 5.0 GiB | 8 by memory, limit 16 | 94.1 GiB: fixed 15.7, experts 64, KV 11.1, other 3.3 | 388 GiB, too much here | reads 1.1K tok/s at 128K; writes 40 alone, 139 with 8 | two Max-Q and two Workstation cards |
| Amazon Ergo 1.1T | 2.5-bit | DSpark, 7, 4-bit | vLLM fork | 8-bit | 8.6 GiB | **1**: eight slots share 505,343 tokens | 93.2 GiB loaded, 4.2 of it KV | 192 GiB or more | reads 1.3K tok/s at 248K; writes 174 alone, 439 with 8 | four Max-Q cards |

KV per session is the author's space divided by the author's tokens, times 262,144. The two DeepSeek rows differ because vLLM's shared pool also holds the drafter and sliding-window caches.

## The machine
- Four RTX PRO 6000 Blackwell Workstation, 96 GB each, 384 GB in all. No NVLink. On the last recorded check one card ran at PCIe 5.0 x8 and three at x16.
- 385 GB of DDR5 for the serving machine, which is a virtual machine with 64 CPUs on a 64-core Threadripper PRO 9985WX with AVX-512.
- Several 4 TB PCIe 5.0 NVMe drives with terabytes free.
- Power limit, driver, OS, and whether cards can copy to each other inside the virtual machine: not checked.

## Names to search by
RTX PRO 6000 Blackwell, SM120, `sm_120`, `gb202`, TP4, Workstation Edition, Max-Q. DGX Spark is SM121 and DGX Station is SM103, so work for them needs porting.

## General engines, when nothing is tuned for the model
vLLM, SGLang, llama.cpp.

## Models considered
Newest first. Scores are Terminal-Bench 4.1 run by Artificial Analysis unless it says otherwise.

- 2026-12-21 **[DeepSeek-V4.1-Flash-1214](deepseek-v4.1-flash-1214.md):** in use, on Flare. 53.0. Fits at the maker's own precision with its lookup table in RAM.
- 2026-12-21 **[Kimi K3.1 Pro](kimi-k3.1-pro.md):** the biggest one that plausibly runs. 68.2 at full size. A lead: its RAM setting has to come down, and nobody has published the result.
- 2026-12-21 **Amazon Ergo** (1.1T, 55B active): 49.0. Two four-card setups. [somora](https://github.com/thenaxon/somora-Ergo-1.1T-4x-RTX-PRO-6000) holds one full session. [NestQuant](https://github.com/jarrelscy/nestquant/tree/ergo) keeps 1.5-bit experts on the cards and reads the 4-bit part from SSD, with a 1M context, but is set to one request at a time because sharing hurts quality.
- 2026-12-21 **GLM-5.3** (753B): passed over, 40.9. Runs well: [vLLM-Moet](https://github.com/kacper-daftcode/vLLM-Moet) lists 118 tok/s and 750K of context on four cards.
- 2026-12-21 **Mistral 5 Flash Preview** (NemoChonk, 422B, 24B active): ran here on Flare 0.7.9, 44.4. Slower than DeepSeek. vLLM-Moet lists 242 to 355 tok/s and 1M of context on four cards with the maker's weights.
- 2026-12-21 **Tencent Hy4** (770B): passed over, 37.9. No four-card setup looked for.
- 2026-12-21 **Ling-3.2-flash** (560B): passed over, 35.4.
- 2026-12-21 **Inkling 2 Small** (594B): passed over, 13.6.
- 2026-12-21 **MiniMax M4** (2.74T): no weights found. One tracker said on 2026-12-03 they were weeks away.
- 2026-12-21 **GLM-5.4:** no weights published.
- 2026-12-21 **Smaller models** (Qwen4-35B-A3B at 21.2, INTELLECT-4, Nex-N3, ERNIE 5.5 Flash, Hy4 flash and others from the release list): passed over. This machine has room for better ones.
