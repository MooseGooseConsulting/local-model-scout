# Muse Glimmer 1.5 30B on one RTX 5090

**Status:** untested here
**Last changed:** 2026-12-21
**Launch script:** [`start.sh`](https://github.com/mxfp0/Muse-Glimmer-1.5-30B-NVFP4-RTX-5090/blob/c97bc016e53fffdc1550801ce43fba045e2eff18/start.sh), 2026-12-18, by the setup's author, for one RTX 5090.
**We changed:** nothing yet. It hasn't run here.
**In one line:** Meta's NVFP4 checkpoint on patched vLLM, up to 4 sessions sharing 1.88M tokens of KV, NVFP4 KV, DFlash-2 drafter, 30.1 of 31.8 GiB, 256 to 296 tok/s on code

"README", "config" and "serve" below are files in the author's repo at commit [`c97bc01`](https://github.com/mxfp0/Muse-Glimmer-1.5-30B-NVFP4-RTX-5090/tree/c97bc016e53fffdc1550801ce43fba045e2eff18).

## Model
| | Value | From |
|---|---|---|
| Checkpoint | `meta-models/Muse-Glimmer-1.5-30B-NVFP4` at `10be8b0abc62ea899ac715f7d9ad29517b203604` | config |
| Size and shape | 30B, dense. 13 global attention layers and 39 sliding-window layers | README; dense per [xe-serve](https://github.com/SergiioB/xe-serve) |
| Weight format | NVFP4 with W4A16 and MXFP8 parts, made by Meta, not requantized | README |
| Download size | 17.43 GB | README |
| Drafter | `meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant` at `29586efd3008f8df8f0c6fd573ec283e3cd85e43`, 1.87 GB | config, README |
| Drafter type and length | DFlash-2, 15 tokens, probabilistic, block rejection | serve |
| Other files | None needed. An optional steering vector is off by default | README |
| License | Apache-2.0 for the weights, MIT for the scripts | README |

## Engine
| | Value | From |
|---|---|---|
| Engine and version | vLLM `v0.36.0rc1` nightly `bbeefbde4d`, image `vllm/vllm-openai@sha256:2abda28d50bf84be954eb207cbe0f0bae70579b7c457761cdf0b4131b86e0c1e`, FlashInfer 0.7.7 | config, README |
| Patches | [vLLM PR #75696](https://github.com/vllm-project/vllm/pull/75696) for the model, plus the author's own for faster prompt reading, KV layout, scheduling and API fixes | README |
| Driver and system needs | One Blackwell card with 30,000 MiB free, Docker with the NVIDIA toolkit. Tested on driver 595.112.07, CUDA 13.2 | README |
| Newest version seen | Recipe v4, 2026-12-20. PR #75696 merged on 2026-12-21, so newer vLLM nightlies include it | checked 2026-12-21 |

## Settings
| | Value | Flag | From |
|---|---|---|---|
| Context per session | 1,048,576 | `--max-model-len 1048576` | serve |
| Sessions at once | 4. Four full 256K sessions need about 4.1 GiB, which fits (calculated). The author tested two | `--max-num-seqs 4` | serve, `docs/experiments.md` |
| KV quant | NVFP4 on the global layers, BF16 on the sliding-window layers and the drafter | `--kv-cache-dtype nvfp4 --kv-cache-dtype-skip-layers sliding_window` | serve |
| KV space | 8.08 GiB, 1,876,428 tokens | `--gpu-memory-utilization 0.95` | `docs/experiments.md` |
| Saved sessions | Prefix cache on, in VRAM only | engine default | README |
| Prompt chunk size | 4,032 tokens | `--max-num-batched-tokens 4032` | serve |
| Split across cards | One card | `--tensor-parallel-size 1` | serve |
| Moved off the card | Nothing | | serve |
| Vision | On, 4 images per prompt, no video | `--limit-mm-per-prompt '{"image":4,"video":0}' --skip-mm-profiling` | serve |
| Tool and reasoning parsers | `muse_glimmer` for both | `--enable-auto-tool-choice --tool-call-parser muse_glimmer --reasoning-parser muse_glimmer` | serve |
| Sampling | Temperature 1.0, top-p 0.95, top-k 64. Reasoning effort `low` to `xhigh` | sent with each request | README |
| Fast prompt reading | Mode 2 | `VLLM_MUSE_NVFP4_NATIVE_PREFILL=2` | serve |
| KV layout | BLNHC | `VLLM_KV_CACHE_LAYOUT=BLNHC` | serve |
| Reuse of prompt tokens | On | `VLLM_MUSE_PROMPT_TOKEN_CACHE=1` | serve |
| Checkpoints for edits | Off | `PREFIX_CACHE_RETENTION_INTERVAL=0` | serve |
| Turns for short requests | Off | `PREFILL_YIELD=off` | serve |

## Memory
| | On the card | From |
|---|---|---|
| Weights | 16.2 GiB | calculated from the download size |
| Drafter | 1.7 GiB | calculated from the download size |
| KV | 8.1 GiB | author measured |
| Everything else | 4.0 GiB | calculated: the total minus the rows above |
| **Total expected** | **30.1 of 31.8 GiB** (30,792 of 32,607 MiB, peak) | author measured |
| Total we measured | not run | |
| System RAM | not published | |
| Disk | About 45 GB: 20 for weights, 25 for the image and its cache | README |

## Commands
The author's, from [the README](https://github.com/mxfp0/Muse-Glimmer-1.5-30B-NVFP4-RTX-5090/blob/c97bc016e53fffdc1550801ce43fba045e2eff18/README.md?plain=1#L41-L42):

```bash
git clone https://github.com/mxfp0/Muse-Glimmer-1.5-30B-NVFP4-RTX-5090 && cd Muse-Glimmer-1.5-30B-NVFP4-RTX-5090
./install.sh          # pull pinned vLLM image, download + verify weights, build patched image
./start.sh            # serve on 127.0.0.1:8032 in the background
```

Ready when `curl -f http://127.0.0.1:8032/health` succeeds. Stop it with `./stop.sh`.

What `start.sh` runs inside the container, with the defaults filled in:

```bash
/models/Muse-Glimmer-1.5-30B-NVFP4 \
  --served-model-name muse-glimmer-1.5-30b-nvfp4 \
  --host 0.0.0.0 --port 8000 --tensor-parallel-size 1 \
  --max-model-len 1048576 --max-num-seqs 4 --max-num-batched-tokens 4032 \
  --gpu-memory-utilization 0.95 \
  --kv-cache-dtype nvfp4 --kv-cache-dtype-skip-layers sliding_window \
  --reasoning-parser muse_glimmer --enable-auto-tool-choice --tool-call-parser muse_glimmer \
  --sse-keep-alive-interval 15 --enable-per-request-metrics --enable-prompt-tokens-details \
  --limit-mm-per-prompt '{"image":4,"video":0}' --skip-mm-profiling \
  --speculative-config '{"method":"dflash","model":"/models/Muse-Glimmer-1.5-30B-NVFP4-assistant","num_speculative_tokens":15,"draft_sample_method":"probabilistic","draft_temperature_scale":1.0,"rejection_sample_method":"block"}' \
  --per-request-spec-decode-metrics summary
```

**We changed:** nothing.

## Speed
| | Author | Ours |
|---|---|---|
| Hardware and power limit | One RTX 5090. Power limit not published | not run |
| Reading a new prompt | 32K: 10.8K tok/s, 3 s. 105K: 9.1K tok/s, 12 s. 262K: 6.7K tok/s, 39 s. 1M: 2.9K tok/s, 6 min | |
| Writing, one session | Code 256 to 296 tok/s, prose 161, reasoning 341 to 376. Temperature 1.0 | |
| Writing, 4 sessions | 246 tok/s each, 818 to 878 in total. Temperature 0, 512 tokens each | |
| Coming back to a saved session | Two 262K documents held at once: 1.05 to 1.15 s, one request at a time | |
| Changing the middle of a saved session | 62 s with two 262K documents. 26 s with checkpoints every 8,192 tokens | |
| Start-up | 38 s, about 4 minutes the first time | |

## Harness
| | Value |
|---|---|
| Coding agent it runs with | Not chosen. The server speaks the OpenAI and Anthropic APIs |
| Test harness | Not chosen |
| Command | |
| Result | not run |
| Long-context check | Author: planted codes found at every size up to 346K, and 3 of 3 at 1M. That tests lookup, not understanding |
| The author's own tests | 330 problems from BFCL, CRUXEval-O, MATH-500 and AIME 2024: 1 wrong answer, against 2 with the stock prompt reader |

## What's missing
- A test harness and a coding agent. Neither has been picked.
- Four full 256K sessions at once. The numbers say they fit; nobody has shown it.
- System RAM use, and the power limit behind the author's speeds.

## Problems and fixes
Nothing run here. Seen elsewhere:
- **Lost facts in long prompts** on the [Arc machine](../2x-arc-pro-b70/muse-glimmer-1.5-30b.md), with other engines. Test real long prompts early.
- **False "tests passed" reports** at low effort in Claude Code when a test suite outlasts its 120 s limit: 10 of 24 sessions, in [glimmer-lab](https://github.com/Siddhant-K-code/glimmer-lab).
- The recipe is days old and has one author.

## Why this one
- Artificial Analysis index v5.1, read 2026-12-19: 31, against 24 for Qwen4-35B-A3B. [Source](https://isdept.ai/insights/open-weight-models/)
- **Perence** and **Basalt** are engines built for this generation of card. At similar prompt sizes neither publishes a clear lead. See the [side-by-side](README.md).
- **vLLM's own recipe** is unpatched and easier to maintain, but publishes no long-context results for this card.

## History
- 2026-12-21: written from the author's README, `config.sh`, `serve.sh` and `docs/experiments.md`. Nothing run.
