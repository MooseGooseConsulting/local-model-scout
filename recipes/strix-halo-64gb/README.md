# Strix Halo, 64 GB (Ryzen AI Max+ 395, Radeon 8060S)

**What it's for:** coding agents with long context. At least two sessions of 256K tokens at once.
**Searched through:** 2026-12-21

## Side by side
Two memory figures matter here: what stays pinned, and page cache that Linux can take back. The table counts pinned memory with two full 256K sessions. The budget is about 50 GB (46.6 GiB).

| Option | Checkpoint and weight quant | Drafter | Engine | KV quant, per 256K session | Full 256K sessions in 50 GB | Memory, two full sessions | Speed | Measured by, on what |
|---|---|---|---|---|---|---|---|---|
| Serving now | Qwen3.6-35B-A3B, Unsloth UD-Q4_K_M, 20.6 GiB | MTP, up to 9, plus n-gram | llama.cpp tuned for gfx1151 (`stew675/llama-cpp-rdna-boosts` r79) | 8-bit, 2.7 GiB | 4, each with its own space | about 40 GB total, reported | not given. The nearest build (UD-Q4_K_XL, Vulkan, no drafter) reads 2,871 tok/s empty and 1,832 at 32K, writes 63 and 51 | [Nathanw1014](https://github.com/Nathanw1014/strix-halo-llamacpp/releases), 64 GB |
| **[Swift Qwen4 on Gufo](swift-qwen4-35b-a3b.md)** (pick) | Swift-Qwen4-35B-A3B Q4_K_XL, 23.0 GiB | MTP, Unsloth Q5_K, 1.6 GiB | Gufo 0.42.0 | 16-bit, 5.67 GiB with the drafter's | 2, once the RAM cache is cut to 1 GiB. Four slots share room for 2.5 to 2.8 | up to 47.3 GiB (50.8 GB). As published up to 54.3 GiB (58.3 GB) | 34.5 tok/s each with four busy, reads 2,796 tok/s | audit8mind, 64 GB |
| Ciru MASTERCLASS v6.1 | Qwen4-35B-A3B, Ciru G4 4-bit, 17.6 GiB | DFlash2 Q4_K, 0.3 GiB, up to 15 | Loom 0.3.0+ciru.1 | 16-bit, 5.16 GiB | 2 at best under its 38 GiB cap, 3 with a bigger cap | 36.7 GiB (39.4 GB), capped at 38 GiB | 185 tok/s one session, reads 3,773 tok/s at 76K | Ciru, 128 GB |
| Muse Glimmer 1.5 30B on Gufo | Meta INT4, 14.9 GiB | DFlash2, 1.6 GiB | Gufo dev build + extension | 16-bit, 3.25 GiB | 4 (engine limit; room for 8) | 46.8 GiB (50.3 GB), 51.1 GiB with images | 46 tok/s, reads 392 tok/s in small pieces between turns | audit8mind, 64 GB |
| halogen Qwen4 | Qwen4-35B-A3B HT4 4-bit, 17.1 GiB | own head + DFlash2, 0.8 GiB | halogen 0.23.12, closed source | 16-bit, 6.2 GiB with scratch | 1 or 2. Its start-up rule keeps 20 GiB for the host and would probably halve the pool on 64 GB | about 42 GiB (45 GB) at its defaults | 161 tok/s one session, reads 3,300 tok/s at 32K | Peonist, 128 GB |

How the KV sums go: Qwen4 and Qwen3.6 keep full context on 10 of 40 layers. 10 x 2 x 2 heads x 256 x 2 bytes = 20,480 bytes a token. Qwen4 adds 640 for its index, 21,120 in all, which is the figure in Ciru's `model.json`. The MTP drafter adds 2,116. Glimmer: 13 global layers x 2 x 2 x 128 x 2 = 13,312.

Checks against what authors logged: Gufo's two 384K sessions, 17,427 MiB by this sum, 17,468 logged. Glimmer's 512K checkpoint, 13,312 bytes a token against 13,557.

## The machine
- Ryzen AI Max+ 395 with Radeon 8060S (gfx1151) and an XDNA 2 NPU, in a small NAS-style PC. Minisforum N5 MAX.
- 64 GB shared by CPU and GPU. The GPU may map about 60 GB. It is also a file server, so plan on about 50 GB for the model and its sessions.
- Linux. Models on a PCIe 5.0 NVMe drive.

## Names to search by
Strix Halo, Ryzen AI Max+ 395, Radeon 8060S, gfx1151, RDNA 3.5, Gorgon Halo (newer sibling, 8065S), XDNA 2, HRX, Loom, Gufo. Add "64 GB": most published results come from 128 GB machines.

## General engines, when nothing is tuned for the model
llama.cpp (Vulkan or ROCm; `Nathanw1014/strix-halo-llamacpp` and `halo-box/strix-llama.cpp` are tuned builds), vLLM through `asf0/libstrix`.

## Models considered
The list of new models came from the [2x Arc Pro B70](../2x-arc-pro-b70/README.md) pass of the same day, which has the same amount of memory. It wasn't searched again.

- 2026-12-21 **[Swift-Qwen4-35B-A3B](swift-qwen4-35b-a3b.md):** picked. A Qwen4 fine-tune that thinks about half as long. Untested here.
- 2026-12-21 **Qwen4-35B-A3B** (base): same recipe with other weights. Artificial Analysis has it at [21.2% on Terminal-Bench 4.1 at `xhigh` effort (11.1% at `high`) and 1488 on AA-Briefcase](https://artificialanalysis.ai/models/qwen4-35b-a3b), against [0.0% and 717](https://artificialanalysis.ai/models/qwen3-6-35b-a3b) for Qwen3.6-35B-A3B.
- 2026-12-21 **Muse Glimmer 1.5 30B:** runner-up. Better on hard terminal work (34.8% on Terminal-Bench 4.1, from the B70 pass) and it ran two real agents on a 64 GB machine. Passed over because it read new text at about 400 tok/s in agent use, which would make a cold 256K prompt take about 11 minutes. That's our extrapolation; `asf0/libstrix` lists 810 tok/s at 64K on its own engine. It also needs a development build and lost one tool call.
- 2026-12-21 **NemoChonk Nano 95B A7B:** passed over. One session on 64 GB: 192K with drafting or 256K without, with 1 to 2.5 GiB left for everything else.
- 2026-12-21 **Inkling 2 Mini:** passed over. Fits easily, but 5.6% on Terminal-Bench 4.1 (from the B70 pass).
- 2026-12-21 **Qwen3.8 Flash-Next, GLM-5.3-Flash, DeepSeek V4.1 Flash:** too big for two sessions here.
- 2026-12-21 **Qwen3.6-35B-A3B** UD-Q4_K_M on tuned llama.cpp: serving now, four sessions of 262,144. Stays until the pick has passed a trial.
