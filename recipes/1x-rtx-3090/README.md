# 1x RTX 3090

**What it's for:** coding agents with long context, two sessions of 256K tokens at once.
**Searched through:** 2026-12-21. Engines were searched by model name for this card. New models came from the same day's pass for [2x Arc Pro B70](../2x-arc-pro-b70/README.md), not a second search.

## The options side by side
All on one 24 GB card. "Fit" counts full 262,144-token sessions. GiB unless it says otherwise.

| Option | Checkpoint and weight quant | Drafter | Engine | KV quant, and size per 256K session | Full 256K sessions that fit | Memory used | Speed | Measured by, on what |
|---|---|---|---|---|---|---|---|---|
| **[HyperQwen](qwen4-35b-a3b.md)** (pick) | Qwen4-35B-A3B, NVFP4 experts, int8 dense: 20.2 | MTP, built in, up to 6 tokens | vLLM `0.35.0rc1` + 63 patches | fp8, 2.75, **in system RAM** | 2 (shared pool of 571,950 tokens) | 20.2 + 1.1 KV cache + 1.7 = **23.0** | 234 tok/s behind 300K; back to a 200K session in 0.99 s | Author, 3090 at 270 W. Return time: a user, 3090 |
| TensorFold, Morrowmake | Qwen4, FITQ 3.2-bit: 13.9 | DFlash2, 0.49 | TensorFold 1.3.10 + 6 patches | int8, 2.76, on the card | 2 (each has its own space; up to 327,680) | 13.9 + 0.5 + 6.9 + 1.7 = **22.95** at 2x 327K; about 21.6 at 2x 256K | 448 to 855 tok/s for two, at 96K windows; 256K read in 39.9 s | Author, 3090 at 350 W. Two long sessions: memory only, no speed |
| ChriZzn | Qwen4, GPTQ int4 experts, int8 dense: about 18.6 | DFlash2 int8, 0.52, 2 to 4 tokens | vLLM `qwen4` image + 13 patches | 4-bit, 1.62, on the card | 1.9 (505K tokens shared) | 18.6 + 0.5 + 3.1 + 1.2 = about **23.4** | 237 tok/s after 237K; two users 355 to 358 total on 2K prompts | Author, 3090 at 370 W, PCIe 3.0 |
| seppia | Qwen4, UD-Q4_K_XL, 23 GB, part in RAM | DFlash2 | seppia v0.8.1 | seal4, 1.38 | 3 (shared) | **22.27** peak | 61 tok/s each with three 262K sessions | A user, 3090 at 350 W, PCIe 3.0 x16 |
| QEngine | Qwen4, 4-bit "kf" experts, int8 dense: 18.8 | DFlash2, 0.2 | QEngine 2.6.1 | fp8, 2.96 | 1 on the card (262,144 shared); more parked in RAM | not published; it fills the card | 439 tok/s on 128K recall tasks | Author, 3090, PCIe 4.0 |
| Mia-AiLab EXL3 | Qwen4, EXL3 v3 3.5-bit: 15.8 | MTP, built in | ExLlamaV3 1.7.1 kit | int4, 2.0 | 2 in memory (573K planned), **answers one at a time** | not published for 3.5-bit; 4.0-bit at 344K measured 22.7 | 131 tok/s after a 327K prompt | A user, 3090 in an external dock at 320 W, 4.0-bit v2 |
| OrtariaCore NemoChonk-3090 | Mistral 5 Nano 95B, Q3_K experts: 42.5, mostly in RAM | MTP, 2 tokens | ds4 fork | fp8, about 1.25 | 1 | fills the card, under 24 of RAM | 89 tok/s at 256K; 242K read in 225 s | Author, 3090 |

How the sums were done:
- `config.json`: 10 attention layers, 2 KV heads, head size 256. So 10 x 2 x 2 x 256 = 10,240 bytes a token at 8 bits. The other 30 layers keep a small fixed state.
- HyperQwen adds the MTP layer: 11,264. TensorFold adds an index and scales: 11,040, from its own patch notes. ChriZzn: 3.35 GB / 505K tokens = 6,634. QEngine publishes 12,144, EXL3 about 8,192. seppia: 10,240 values at 4.41 bits.
- The last number in each sum is what's left after subtracting from the author's measured total. ChriZzn's total is "24.0 of 24.5 GB", converted. Its weights are the files minus the embedding and vision tower, which sit in RAM.

**What to give up if the pick is too slow over the link:**
- Context: TensorFold's published `PARALLEL=4 CONTEXT=98304`, all on the card. A user runs this engine on a 3090 in an external dock on PCIe 4.0 x8 and read 106K tokens at 7,297 tok/s. That test was before two fixes on 2026-12-11 and 12, one of them for wrong answers past 2K tokens, so use the newest version.
- Answering at the same time: the EXL3 kit takes turns, and has the best answer quality found.

## The machine
- RTX 3090, 24 GB, Ampere (`sm_86`). No FP8 or NVFP4 hardware, so many official images refuse to start.
- **Not installed anywhere yet.** The plan is to use it as an external card.
- Small desktop: about 58 GB of usable RAM, 12-core Ryzen AI 9 HX 470 with AVX-512, 1.5 TB free on NVMe.
- **Link speed to the card isn't known.** Measure it first. It decides between the first two rows.

## Names to search by
RTX 3090, GA102, Ampere, SM86, `sm_86`, 24 GB. The 3090 Ti and A5000 are the same generation.

## General engines, when nothing is tuned for the model
llama.cpp, vLLM (often needs patches below SM89), ExLlamaV3.

## Models considered
Newest first. Models with a recipe are linked.

- 2026-12-21 **[Qwen4-35B-A3B](qwen4-35b-a3b.md):** picked. Untested here.
- 2026-12-21 **Mistral 5 Nano (NemoChonk) 95B A7B:** passed over for two sessions. Stronger on paper, but the 3090 engines found keep experts in RAM and serve one long session. Best next try if one session is enough: `OrtariaCore/NemoChonk-3090`. Its license limits large companies.
- 2026-12-21 **Inkling 2 Mini:** passed over. Close to Qwen4 in independent tests (122 against 124 of 129). From search results, no repo opened. The 3090 setups found hold one 250K to 384K session; two only fit at 128K.
- 2026-12-21 **Qwen3.8-27B:** passed over. Slightly better scores (127 of 129) but dense and slower, and its KV takes more room. On NInfer the two sessions share one 262K pool. Read in part.
- 2026-12-21 **Qwen3.8 Flash-Next:** passed over. One tester's best for hard coding at 128K on this card, with experts in RAM. From one blog post, no repo opened, not checked for two sessions.
- 2026-12-21 **Cascade 3 30B, Muse Glimmer 1.5 30B:** no engine search done in depth. Cascade has only the maker's scores; Glimmer was passed over because it seemed to lose facts in long prompts on 2x Arc Pro B70. That turned out to be a mistake in the check (2026-12-22), so it's worth another look.
