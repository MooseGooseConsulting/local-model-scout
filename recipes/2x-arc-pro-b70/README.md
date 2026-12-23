# 2x Intel Arc Pro B70

## What to run
Pick on published benchmarks, then on speed and how many agents you need. All three have run here.

1. **[Muse Glimmer 1.5 30B](muse-glimmer-1.5-30b.md)**, one server per card. Scores near the top and leaves about 11 GiB free on each card. The catch is long prompts: a new one of 254K tokens takes about 6 minutes to read. The next turn takes 1 second.
2. **[NemoChonk (Mistral 5) Nano 95B](nemochonk-nano-95b-a7b.md)**, one server across both cards. Scores about level with Glimmer and reads long prompts much faster. It fills both cards and most of the system memory, and it was slow here with four long tasks at once.
3. **[Swift Qwen4-35B-A3B](swift-qwen4-35b-a3b.md)**, one server per card. Scores lower, and it's the fastest of the three here. It's a fine-tune of [Qwen4](qwen4-35b-a3b.md) that writes less for the same work.

For quick decisions rather than coding, see [d3 27B](d3-27b-decision.md).

| | Glimmer 1.5 30B | Nano 95B | Swift Qwen4-35B |
|---|---|---|---|
| **Published scores** | | | |
| Artificial Analysis index v5.1 | [31.0](https://artificialanalysis.ai/models/muse-glimmer-1-5) | [33.3](https://artificialanalysis.ai/models/mistral-5-0-nano) | [23.9](https://artificialanalysis.ai/models/qwen4-35b-a3b) for plain Qwen4 |
| Terminal-Bench 4.1, run by Artificial Analysis | 34.8% | 32.8% | 21.2% for plain Qwen4 |
| **Setup** | | | |
| Weights | Meta INT4 | MXFP4 and Q8 | EXL3 4.17-bit |
| KV | 4-bit | 4-bit | 8-bit |
| Drafter | Meta DFlash-2, INT4 | DBlaze V2 | DBlaze-FT |
| Engine it ran on | xe-serve v0.18.0 | B-Line v1.4.4 | xe-serve v0.18.0 |
| Launch script | [xe-serve's Muse guide](https://github.com/SergiioB/xe-serve/blob/v0.18.0/skills/xe-serve-model-playbooks/meta/muse-glimmer-15.md), 2026-12-19 | [B-Line's Nano guide](https://github.com/nxtlvlyt/b-line/blob/v1.4.4/docs/nemo-gpu-preview.md), 2026-12-22 | [the publisher's `serve-b70.sh`](https://huggingface.co/SharkQuant/Swift-Qwen4-35B-A3B-EXL3-4.17bpw/blob/c7150aa81672e161e6a2af3f5652d74a8b8b7b7e/serve-b70.sh), 2026-12-14 |
| Did we change it? | no | yes | yes |
| **Ran here, 2026-12-22** | | | |
| Memory per card, of 30.3 GiB usable | 19.5 GiB | 30.7 GiB, full | 25.1 GiB |
| Agents at once | 1 per card | 4 | 2 per card |
| Reading a new long prompt | 254K in 370 to 376 s | 220K in 84 s | 246K in 44 to 51 s |
| Writing, per agent | 45 and 54 tok/s | 113 tok/s with two short tasks, 19 with four long ones | 149 tok/s |

The published scores are for the full models, read 2026-12-22. Swift isn't on either list, and its maker reports scores about level with plain Qwen4. Meta puts the loss from its INT4 copy at about 2%. Mistral released Nano in 4-bit.

**Our own test runs don't rank these.** They show that a setup starts, answers sensibly, how fast it is and how much memory it takes. Eight tasks can't separate models that published suites measure on hundreds.

**Newer engines are out.** xe-serve v0.19.0 and B-Line v1.4.5 came out on 2026-12-22, after most of these runs. v0.19.0 lets Glimmer and Nano serve several agents from one server. Not run here yet.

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

- 2026-12-22 **[d3 27B](d3-27b-decision.md)** (decision model, not for coding): works on one card.
- 2026-12-22 **[Nanbeige4.3-33B](https://huggingface.co/Nanbeige/Nanbeige4.3-33B-INT4)** (B-Line has a preset): passed over, doesn't meet the need. The engine says one 256K session needs 26.8 GiB of KV memory at 8-bit, and one card has 13.9 GiB free; split over both cards it still can't hold two. One card tops out at 120,832 tokens. Good scores by the maker.
- 2026-12-22 **[NemoChonk Nano 95B A7B](nemochonk-nano-95b-a7b.md)** (Mistral): works with several agents at once on B-Line v1.4.4, though slowly on four long tasks. Also works on xe-serve v0.18.0, one request at a time.
- 2026-12-22 **[Muse Glimmer 1.5 30B](muse-glimmer-1.5-30b.md)** (Meta): works, one server on each card. The 2026-12-21 entry said it lost facts in long prompts. That was a mistake in the check: every real question was answered correctly, and what it "missed" was a planted instruction it refused as a prompt injection.
- 2026-12-21 **[Nemotron-Labs-Cascade-3-30B-A3B](cascade-3-30b-a3b.md):** new. xe-serve v0.19.0 publishes a command for one B70, but we haven't found the weights it uses. Untested. Only the maker's scores for the full model, about level with Qwen4 or below.
- 2026-12-21 **Matilda Quokka 1 40B:** passed over for now. Maker's scores only, a dense 40B (slower per token), and a new architecture needing patched engines.
- 2026-12-21 **Sage-Evolve-35B:** passed over for now. Maker's scores only. Claims strong long-context recall, so worth a look if someone independent confirms it.
- 2026-12-21 **edama-petit 31B A3B:** passed over. Japanese-focused research preview, maker's scores only.
- 2026-12-22 **[Swift Qwen4-35B-A3B](swift-qwen4-35b-a3b.md):** works, one server on each card.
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
