# Muse Glimmer 1.5 30B on 2x Arc Pro B70

**Status:** failed for long context. Terminal tasks passed, but facts were lost in long prompts.
**Date:** 2026-12-21

## Checkpoint
- `meta-models/Muse-Glimmer-1.5-30B-INT4`, newest seen 2026-12-21: `a40eef960b`.
- `meta-models/Muse-Glimmer-1.5-30B`, newest seen 2026-12-21: `4bc2b4050e`. Apache-2.0.
- Which revisions were tried here wasn't recorded.

## Pieces
Versions tried here weren't recorded. Newest seen 2026-12-21:
- `nxtlvlyt/b-line` tag `v1.4.2` (`bded62d2f6`), guide `docs/muse-gpu-preview.md`.
- `SergiioB/xe-serve` tag `v0.18.0` (`34e833078f`, 2026-12-20). Its release notes list a fix to Muse's DFlash-2 drafting and batched sessions on one card.

## Build

## Serve
Nothing to recommend until long prompts pass. When retrying, note B-Line's Muse guide: where card-to-card traffic goes through system memory, two one-card servers beat one server split across both. That would also give two separate sessions.

## Check it

## Harness

## What we ran
- **2026-12-21** (from the machine page): xe-serve, B-Line and llama.cpp. Terminal tasks passed. 1 of 4 long prompts at 123K tokens on B-Line, 0 of 1 at 253K on xe-serve. The llama.cpp run timed out.

## Problems and fixes
- **Lost facts in long prompts.** No fix known. Others report good recall on NVIDIA cards (100% on a 100K-token test by CArouter; a 131K-token counting test 10 of 10 on vLLM), so the engine or settings here may be at fault rather than the model. Not confirmed. https://carouter.ai/benchmarks https://github.com/Siddhant-K-code/glimmer-lab
- **Next thing to try:** repeat the same long prompts on a current xe-serve or B-Line with drafting off, to see whether the loss stays.

## Why this model
Small, dense, and ranked high for its size.
- Artificial Analysis Intelligence Index v5.1: 31 (xhigh), read 2026-12-19. https://isdept.ai/insights/open-weight-models/

## Other routes
- **vLLM XPU:** one write-up used open pull request `vllm-project/vllm#75696` for Muse 1.5, on an NVIDIA card. Not tried here, and its state wasn't checked.
- **`shi3z/xemuseglimmer`:** Meta's own engine on SYCL, measured on one B60; no long-context check.

## History
- 2026-12-21: first written, to record the failure. Nothing run.
