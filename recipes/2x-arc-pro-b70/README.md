# 2x Intel Arc Pro B70

**What it's for:** coding agents with long context. At least two sessions of 256K tokens at once.
**Searched through:** 2026-12-21

## The machine
- Two Arc Pro B70, 32 GB each. 64 GB of card memory, about 31 GB usable per card.
- 30 GB of system memory. This runs out before card memory does. 8-core desktop CPU without AVX-512.
- Ubuntu 26.04, kernel 7.0, `xe` driver. Docker.
- Each card is on PCIe 3.0 x8, with no direct card-to-card transfer, so engines go through system memory.
- Capped at 180 W per card. On Qwen4, lifting the cap gave about 6% faster prompt reading and 10% faster output.

## Names to search by
Arc Pro B70, Arc Pro B60, Arc B580, Battlemage, BMG, BMG-G31, `bmg_g31`, Xe2, XPU, SYCL, Level Zero. The B60 and B580 are the same generation, so work for them often carries over.

## General engines, when nothing is tuned for the model
llama.cpp (SYCL or Vulkan), vLLM for Intel GPUs, OpenVINO, Intel llm-scaler.

## Models considered
Newest first. Models with a recipe are linked.

- 2026-12-21 **[NemoChonk Nano 95B A7B](nemochonk-nano-95b-a7b.md)** (Mistral): tried on xe-serve and on B-Line. On xe-serve it passed 2 of 2 terminal tasks and one 253K-token prompt. Recipe written, on B-Line for two sessions; its commands are untested.
- 2026-12-21 **[Muse Glimmer 1.5 30B](muse-glimmer-1.5-30b.md)** (Meta): tried on xe-serve, B-Line and llama.cpp. Terminal tasks passed, but it lost track of facts in long prompts: 1 of 4 at 123K tokens on B-Line, 0 of 1 at 253K on xe-serve. The llama.cpp run timed out. Failure written up.
- 2026-12-21 **[Nemotron-Labs-Cascade-3-30B-A3B](cascade-3-30b-a3b.md):** new, fits with room to spare. Untested. Only the maker's scores for the full model, about level with Qwen4 or below.
- 2026-12-21 **Matilda Quokka 1 40B:** passed over for now. Maker's scores only, a dense 40B (slower per token), and a new architecture needing patched engines.
- 2026-12-21 **Sage-Evolve-35B:** passed over for now. Maker's scores only. Claims strong long-context recall, so worth a look if someone independent confirms it.
- 2026-12-21 **edama-petit 31B A3B:** passed over. Japanese-focused research preview, maker's scores only.
- 2026-12-21 **Qwen4-35B fine-tunes and repacks** (Swift, ThinkingCap, Disciplined, Pack of Pups) and **Loyal 6GB:** passed over. Variants of models already covered, with no independent tests found.
- 2026-12-21 **Inkling 2 Mini Base, Olmo Research Preview 72B:** passed over. Base models, not agents.
- 2026-12-21 **Small or single-purpose models** (MolmoWeb 2, Granite Switch 4.2, Nemotron 3.5 Decision 8B, Clef 2, jina-decision, O11y-1 Flash, Nanbeige4.3-3B, Viridian, Dust, Bienenelfe Mini, Relic Y2K): passed over. Not general coding agents for this machine.
- 2026-12-21 **DeepSeek-V4.1-Flash-1214, Mistral 5 Flash, Hydra 1 Flash, INTELLECT-4, Nex-N3, Nex-IC:** too big, about 180B to 763B parameters against 64 GB of card memory.
- 2026-12-15 **[Qwen4-35B-A3B](qwen4-35b-a3b.md):** working, on both cards.
- 2026-12-15 **MiniCPM5-15B-A2.5B:** passed over. Clearly weaker in independent tests (110 of 129).
- 2026-12-15 **ZAYA1.5-8B-Diffusion:** passed over. Weak at long context, and it loses its speed advantage outside the hardware it was built for.
- 2026-12-15 **Ling-3.2-flash:** too big, about 575 GB.
- 2026-12-14 **Qwen3.8-27B, Swift 1.5 and Flint** (all 27B-class, 4-bit): weights downloaded, never run.
- 2026-11-30 **[Inkling 2 Mini](inkling-2-mini.md):** works on one card through vLLM. Never tested on real tasks. Outscored by Nano on 2026-12-21.
- 2026-11-30 **Qwen3.8 Flash-Next** (3-bit) on Strata: worked, across both cards. A 112K-token prompt took 33.6 s to first token, then 75 tok/s. No recipe written yet.
- 2026-11-30 **Qwen3.8-27B** (EXL3): worked on one card but slow, 98.5 s to first token on the same prompt.
