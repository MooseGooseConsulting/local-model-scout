# 2x Intel Arc Pro B70

## What to run
**Run [Swift Qwen4-35B-A3B](swift-qwen4-35b-a3b.md), one server on each card.** It's the [Qwen4 setup](qwen4-35b-a3b.md) with a fine-tuned checkpoint: across the three coding agents both ran, it passed 32 of 32 terminal tasks against Qwen4's 29 of 32. With OpenHands and Qwen Code it did worse, 6 of 8 and 6 of 7, so use pi or mini-swe-agent. On eight long real-repo tasks they pass about equally (7 of 8 and 6 of 7), but Swift needs about 40% less time. NemoChonk Nano 95B, the bigger model, passed 2 of the 4 it finished and took about three times as long as Swift. [Muse Glimmer 1.5 30B](muse-glimmer-1.5-30b.md) also works for two agents with inputs of about 254K tokens, and it passed 6 of 8 terminal tasks. But it reads a new prompt that long in about 6 minutes, where Qwen4 reads 246K tokens in about 51 seconds. Later turns in the same conversation start in 1 second. Try Glimmer when its better published scores matter more than the wait.

| Option | Checkpoint and format | Engine | Memory used | Two 256K sessions at once | Terminal-Bench 2.0, same 8 tasks | Reading a long new prompt | Writing, per agent | Where the numbers came from |
|---|---|---|---|---|---|---|---|---|
| Qwen4-35B-A3B | EXL3 4.17-bit | xe-serve v0.18.0, one server per card | 30.3 GiB per card (pool fills it) | about 4 per card, worked out; not tested | 7 of 8, 2 at a time per card | 246K in about 51 s; next turn 0.1 s | 131 tok/s, 2 busy per card | ran here 2026-12-22 |
| Swift Qwen4-35B-A3B | EXL3 4.17-bit | xe-serve v0.18.0, one server per card | 30.3 GiB per card (pool fills it) | about 4 per card, worked out; not tested | 8 of 8 twice, 2 at a time per card | 246K in about 52 s; next turn 0.1 s | 130 to 153 tok/s, 2 busy per card | ran here 2026-12-22 |
| NemoChonk Nano 95B | MXFP4 and Q8 | B-Line v1.4.4, one server on both cards | 30.7 GiB per card | 4 slots of 256K; two over 200K ran at once | 6 of 7, 2 at a time | 220K in 84 s alone, about 170 s with two at once | 113 tok/s, 2 busy; 19 tok/s with 4 long tasks | ran here 2026-12-22 |
| Muse Glimmer 1.5 30B | Meta INT4 | xe-serve v0.18.0, one server per card | 19.5 GiB per card | yes, both answered correctly | 6 of 8, 2 at a time | 254K in 370 to 376 s | 45 and 54 tok/s, 2 busy | ran here 2026-12-22 |

Eight tasks are too few to rank these on quality. The long coding tasks, with inputs up to 223K tokens, are on [Swift's](swift-qwen4-35b-a3b.md#long-tasks-deepswe-11) and [Nano's](nemochonk-nano-95b-a7b.md#long-tasks-deepswe-11-four-at-a-time) pages.

## What it's for
Coding agents with long context. At least two sessions of 256K tokens at once.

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
**Searched through:** 2026-12-22

Newest first. Models with a recipe are linked.

- 2026-12-22 **[d3 27B](d3-27b-decision.md)** (decision model, not for coding): works on one card, 91.6% against Kev 27B's 88.7% on DecideBench v2.
- 2026-12-22 **[Nanbeige4.3-33B](https://huggingface.co/Nanbeige/Nanbeige4.3-33B-INT4)** (B-Line has a preset): passed over, doesn't meet the need. The engine says one 256K session needs 26.8 GiB of KV memory at 8-bit, and one card has 13.9 GiB free; split over both cards it still can't hold two. One card tops out at 120,832 tokens. Good scores by the maker.
- 2026-12-22 **[NemoChonk Nano 95B A7B](nemochonk-nano-95b-a7b.md)** (Mistral): works with several agents at once on B-Line v1.4.4, 6 of 7 terminal tasks, but too slow here on long ones: 2 of 4 finished tasks passed at 19 tok/s each. On xe-serve it passed 8 of 8, one request at a time.
- 2026-12-22 **[Muse Glimmer 1.5 30B](muse-glimmer-1.5-30b.md)** (Meta): works, one server on each card. The 2026-12-21 entry said it lost facts in long prompts. That was a mistake in the check: every real question was answered correctly, and what it "missed" was a planted instruction it refused as a prompt injection.
- 2026-12-21 **[Nemotron-Labs-Cascade-3-30B-A3B](cascade-3-30b-a3b.md):** new, should fit with room to spare (33.6 GB of weights). Untested. Only the maker's scores for the full model, about level with Qwen4 or below.
- 2026-12-21 **Matilda Quokka 1 40B:** passed over for now. Maker's scores only, a dense 40B (slower per token), and a new architecture needing patched engines.
- 2026-12-21 **Sage-Evolve-35B:** passed over for now. Maker's scores only. Claims strong long-context recall, so worth a look if someone independent confirms it.
- 2026-12-21 **edama-petit 31B A3B:** passed over. Japanese-focused research preview, maker's scores only.
- 2026-12-22 **[Swift Qwen4-35B-A3B](swift-qwen4-35b-a3b.md):** works, 8 of 8 tasks against Qwen4's 7 on the same setup, on two runs each.
- 2026-12-21 **ThinkingCap-Qwen4** (a Qwen4 fine-tune that thinks less): not tried. Its copy for this engine has no published B70 command.
- 2026-12-21 **Pack of Pups, Loyal 6GB** (very small ternary copies): passed over; this machine has room for bigger ones. One tester's Pups copy [finished 1 of 4 big builds against 4 of 4](https://zolotube.com/watch?v=7F0lFda-B8Q) for 4-bit Qwen4.
- 2026-12-21 **Disciplined-Qwen4, Darwin 35B and other Qwen4 repacks:** passed over, not checked further.
- 2026-12-21 **BerryLM OS 18B-A3B:** passed over. Russian and English, maker's scores only, about level with Qwen3.6-35B.
- 2026-12-21 **Inkling 2 Mini Base, Olmo Research Preview 72B, Youtu-VL-A4B Base:** passed over. Base models, not agents.
- 2026-12-21 **Small or single-purpose models** (MolmoWeb 2, Granite Switch 4.2, O11y-1 Flash, Nanbeige4.3-3B, Viridian, Dust, Bienenelfe Mini, Relic Y2K, SmolSwarm 9B, Sage-Decision 1.5, Realtime1-Mini-Thinker): passed over. Not general coding agents for this machine.
- 2026-12-21 **DeepSeek-V4.1-Flash-1214, Mistral 5 Flash, Hydra 1 Flash, INTELLECT-4, Nex-N3, Nex-IC, Nex-IC-Flash:** too big, about 180B to 763B parameters against 64 GB of card memory.
- 2026-12-15 **[Qwen4-35B-A3B](qwen4-35b-a3b.md):** working, on both cards.
- 2026-12-15 **MiniCPM5-15B-A2.5B:** passed over. Clearly weaker in independent tests (110 of 129).
- 2026-12-15 **ZAYA1.5-8B-Diffusion:** passed over. Weak at long context, and it loses its speed advantage outside the hardware it was built for.
- 2026-12-15 **Ling-3.2-flash:** too big, about 575 GB.
- 2026-12-14 **Qwen3.8-27B, Swift 1.5 and Flint** (all 27B-class, 4-bit): weights downloaded, never run.
- 2026-11-30 **[Inkling 2 Mini](inkling-2-mini.md):** works on one card through vLLM. Never tested on real tasks. Outscored by Nano on 2026-12-21.
- 2026-11-30 **Qwen3.8 Flash-Next** (3-bit) on Strata: worked, across both cards. A 112K-token prompt took 33.6 s to first token, then 75 tok/s. No recipe written yet.
- 2026-11-30 **Qwen3.8-27B** (EXL3): worked on one card but slow, 98.5 s to first token on the same prompt.
