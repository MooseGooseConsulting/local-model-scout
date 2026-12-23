# Inkling 2 Mini on Arc Pro B70 (one card)

**Status:** working, but only ever run with one request at a time
**Date:** 2026-11-30

**Launch script:** [the B70 cookbook's Inkling page](https://github.com/SergiioB/intel-arc-pro-b70-inference-cookbook/blob/be47eb9af6/docs/inkling2-mini/INKLING2-MINI-VLLM-XPU.md), 2026-11-24, for one Arc Pro B70.
**We changed:** how it was built, with the two fixes under Problems. Whether we also changed its settings wasn't recorded.

## Checkpoint
`thinkingmachines/Inkling-2-Mini`, branch `main`, revision `ed40e7da625f594fc9c4990f5f66be24873c22d7`. About 20 GB, used as published. Newest seen 2026-12-22: `5703cc202c`, from 2026-12-11. What changed in it hasn't been checked.

## Pieces
- vLLM for Intel GPUs: `vllm-project/vllm` commit `647a76866b`, installed as wheel `0.34.0rc1.dev1133+g647a76866.xpu`, with `torch 2.15.0+xpu`, `triton 3.9.0+xpu`, `vllm-xpu-kernels 0.1.17`.
- Inkling support: `mgaruccio/vllm-inkling2-xpu` commit `2e9d28b04f`. Newest seen 2026-12-22: no commits since 2026-12-15.
- Faster output layer: vLLM PR #69186 as a patch. It merged on 2026-11-25, so a newer vLLM already has it.
- Faster expert kernels, launch script and the overall recipe: `SergiioB/intel-arc-pro-b70-inference-cookbook` commit `be47eb9af6`, `docs/inkling2-mini/INKLING2-MINI-VLLM-XPU.md`.

## Build
Follow the cookbook page at that commit, then its `patches/inkling2-mini-vllm-xpu/build-nvfp4-cutlass-xe2.sh`. You will also need the two fixes under Problems. This section hasn't been re-run from a clean machine.

## Serve
```bash
VLLM_BIN=./vllm-inkling-venv/bin/vllm MODEL=/path/to/Inkling-2-Mini \
  DSPARK=1 INK2_CUTLASS_MOE=1 CTX=163840 MAX_BATCHED=1024 GPU_MEM_UTIL=0.95 \
  VISION=0 HOST=127.0.0.1 PORT=8201 \
  benchmarks/inkling2-mini/launch-inkling2-mini-vllm-xpu.sh
```
At 180 W the engine reported room for 180,021 tokens in total.

## Check it
A short sum answered correctly (`391`) with a 128-token budget. With 32 tokens it spent the whole budget thinking and answered nothing, so don't cap it low.

## Harness
None yet. One long real prompt was replayed for timing only.

## What we ran
- **2026-11-30, vLLM route:** one 152,085-token code-analysis prompt. First token after 87.5 s, then 17.5 ms per token (about 57 tok/s). It hit the 1,024-token cap while still thinking, so there is no answer to judge.
- **2026-11-30, Strata route:** failed on the same prompt. No first token after 25 minutes. See Other routes.

## Problems and fixes
- **`cannot find -lze_loader`** at startup: the GPU loader library wasn't where the compiler looked. Link it into the environment's `lib` and set `LIBRARY_PATH` and `LD_LIBRARY_PATH` to it.
- **`level_zero/ze_api.h: No such file or directory`** next: unpack the `libze-dev` package that matches the installed `libze1` (1.34.0 here) and point `CPLUS_INCLUDE_PATH` at it. Nothing needs installing system-wide.
- **Asking for no thinking didn't work.** `enable_thinking=false` and `reasoning_effort=none` were sent, and 1,022 of 1,024 tokens were still thinking.

## Why this model
Close to Qwen4 in independent tests, and strong at document work. Small enough for one card.
- Bendyline, independent, 43 tasks x 3, 2026-12-04 to 12-09: 122 of 129, against 124 for Qwen4-35B-A3B. https://bendyline.com/posts/mediummodelsdecember.html

## Other routes
Speeds are the authors' own. None but Strata has been run here.
- **Strata, SQ-20 pack** (`strata-engine/Inkling-2-Mini-Strata`): tried 2026-11-30. Its launcher hung measuring drafting, with GPU resets in the kernel log at the same time. Starting it by hand with drafting off worked, but reading a long prompt ran at about 99 tok/s, too slow to use. Try again when its Intel engine is newer.
- **`Danmoreng/intel-b70-inkling2-mini-vllm`:** converted 4-bit weights, 262K context, claims 116 to 166 tok/s at 180 W. Its server script stops at 22:44 Berlin time every day, so edit that line first (read at the source 2026-12-22).
- **`riceharvest/b70-qwen38-cookbook`:** official weights, compressed memory for sessions, claims two 256K sessions on one card. The most promising one to try next. That setting compresses session memory about 7.5x, so test recall in long prompts.
- **`arcitech-psp/inkling-arc`:** claims 4 sessions of 131K.
- **`MarcAldrich/Inkling-2-Mini-Intel-Arc-Pro-B70`:** GGUF weights in a container, claims 85 tok/s, slower at reading prompts.
- **`marfrit/arcint`:** OpenCL, slower by its own numbers, but very active.
- **vLLM itself:** PR #71263 adds Intel support for this model and was still open on 2026-12-22. When it merges, most of the pieces above go away.

## History
- 2026-11-30: tried two routes.
- 2026-12-15: searched for engines and found the other routes.
- 2026-12-21: searched again. Two routes above updated.
- 2026-12-22: written from the November notes. PR #69186 has merged, and the checkpoint has moved.
