# RTX 5090

**What it's for:** coding agents with long context. How many sessions at once wasn't said; two of 256K is assumed.
**Searched through:** not finished. Started 2026-12-21; releases were searched, but not until two searches in a row found nothing new.

## What to try first
**Muse Glimmer 1.5 30B on the vLLM recipe.** Nothing here has been run on this machine. Every number is an author's.

It has the only complete set of commands, a measured memory total, and a reading speed measured with real 262K-token prompts. An earlier version of this page put Perence first because its README lists a 262K prompt read in 16.5 s. That was a mistake: its test counts four characters as one token and repeats six sentences. By the model's own tokenizer that prompt is about 143,000 tokens, which makes the two about level.

| | Perence | vLLM (`mxfp0`) | Basalt |
|---|---|---|---|
| **Checkpoint** | Meta's NVFP4, repacked into its own file | Meta's NVFP4, as published | Meta's NVFP4, repacked. 2 to 3.6-bit versions too |
| **Drafter** | DFlash-2, 16-token blocks | DFlash-2, 15 tokens | DFlash-2, 16-token blocks |
| **KV quant** | FP8 | NVFP4 global, BF16 windows | BF16 by default; INT8, FP8 or NVFP4 |
| **KV for one 256K session** | 1.7 GiB | 1.0 GiB | 1.9 GiB at INT8 |
| **KV space as published** | 512K tokens, shared by up to 32 requests | 1.88M tokens, up to 4 requests | set at start |
| **Full 256K sessions** | 2 (4 with `--context 1m`) | 4 | no published setup for several |
| **Weights and drafter** | 17.9 GiB, vision included | 18.0 GiB, vision included | 16.3 GiB, vision in system RAM |
| **Total on the card** | about 25 GiB of 31.8, calculated | 30.1 GiB, measured | not published |
| **Writing, one session** | 203 tok/s, mixed prompts | 256 to 296 code, 161 prose | 292 conversation, 199 prose |
| **Writing, several** | 1,093 tok/s over 8 | 818 to 878 over 4 | 476 over 4, 635 over 8 |
| **Reading** | labeled 262K, really about 143K: 16.5 s, or 8,700 tok/s | 105K: 11.6 s, or 9,100 tok/s | 128K: about 25 s, or 5,300 tok/s |
| **Reading a real 262K** | not published | 39 s | not published |
| **Source** | [`3cf5e7e`](https://github.com/PcificLtd/perence/tree/3cf5e7e) README and `vram_planner.rs` | [`c97bc01`](https://github.com/mxfp0/Muse-Glimmer-1.5-30B-NVFP4-RTX-5090/tree/c97bc01) README and `serve.sh` | [`99ea07f`](https://github.com/jesdga95/basalt/tree/99ea07f39) `docs/models/museglimmer.md` |

Each author measured on their own RTX 5090 with their own prompts, so the writing speeds don't line up exactly. NInfer doesn't support this model.

## The machine
- One RTX 5090, 32 GB. Nobody has looked at the machine: system memory, driver, OS, power limit and whether a display uses the card are unknown.
- System memory matters. The Qwen4 recipe below asks for at least 64 GB.

## Names to search by
RTX 5090, Blackwell, SM120, `sm_120`, `sm_120a`, GB202. RTX PRO 6000 Blackwell is the same generation with 96 GB.

## General engines, when nothing is tuned for the model
vLLM, SGLang, llama.cpp (CUDA).

## Engines built for this generation of card
Perence, Basalt, NInfer, Strata. Strata hasn't been read.

## Models considered
- 2026-12-21 **[Muse Glimmer 1.5 30B](muse-glimmer-1.5-30b.md)** (Meta): the pick. Untested here. The linked recipe is the vLLM one; Perence's isn't written yet.
- 2026-12-21 **Qwen4-35B-A3B:** runner-up, and the one to use if speed or many agents matter most. `mxfp0/Qwen4-35B-A3B-NVFP4-RTX-5090` (`11ea3b7`) claims 1,553 tok/s over 8 requests and 990K tokens of sessions. Lost on quality scores (24 against 31, AA v5.1), and that recipe defaults to the Swift fine-tune, which did worse than stock in one of two independent 4-bit coding tests. On an RTX 5090, stock passed [54 of 71 agent tasks](https://openbeast.ai/benchmarks/).
- 2026-12-21 **Inkling 2 Mini:** third. [52 of 71 on the same tasks](https://openbeast.ai/benchmarks/inkling-2-mini/), level with Qwen4 within noise, very fast on Basalt. AA v5.1: 19.
- 2026-12-21 **Nemotron-Labs-Cascade-3-30B-A3B:** fits. Three days old, maker's scores level with or below Qwen4. No independent test of the full model found.
- 2026-12-21 **Qwen3.8-27B:** fits. Level with Inkling 2 Mini on the same 71 tasks but about three times slower.
- 2026-12-21 **Sage-Evolve-35B:** fits. [Matched Qwen4 after a retry](https://graphometer.ai/models/sage-evolve-35b/) on a 5090, but slower.
- 2026-12-21 **Flint 1.1:** passed over. The 4-bit copy is about 25 GB, leaving little room for sessions. One small test saw 5 of 32 tool calls malformed.
- 2026-12-21 **NemoChonk Nano 95B A7B:** about 60 GB, so most of it would sit in system memory. Look again if the machine has plenty.
- 2026-12-21 **DeepSeek-V4.1-Flash, Mistral 5 Flash, INTELLECT-4, Hydra 1 Flash, Ling-3.2-flash:** too big.
