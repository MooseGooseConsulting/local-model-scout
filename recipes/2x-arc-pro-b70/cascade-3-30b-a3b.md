# Nemotron-Labs-Cascade-3-30B-A3B on 2x Arc Pro B70

**Status:** untested
**Date:** 2026-12-21

**License:** OpenMDW-1.1.

## Checkpoint
- `bartowski/Nemotron-Labs-Cascade-3-30B-A3B-GGUF`, branch `main`, revision `c7f1d2f6a84bee199e8f31f2d7ae92b308beb1f5`, file `Nemotron-Labs-Cascade-3-30B-A3B-Q8_0.gguf`, 33.6 GB. Seen 2026-12-21.
- Made from `nvidia/Nemotron-Labs-Cascade-3-30B-A3B`. Newest seen 2026-12-21: `69f8b672dd`. Released 2026-12-18.

## Pieces
- Engine: `ggml-org/llama.cpp`, SYCL server image `ghcr.io/ggml-org/llama.cpp:server-intel`. Newest release seen 2026-12-21: v1.2.0 (2026-12-16). The tag floats and no digest was recorded; **record the digest on the first run**. These weights were made with build b13560, and their page asks for that or newer if the architecture is new to your build; check what the image reports.
- No patches.

## Build
```bash
docker pull ghcr.io/ggml-org/llama.cpp:server-intel
hf download bartowski/Nemotron-Labs-Cascade-3-30B-A3B-GGUF \
  --revision c7f1d2f6a84bee199e8f31f2d7ae92b308beb1f5 \
  --include 'Nemotron-Labs-Cascade-3-30B-A3B-Q8_0.gguf' --local-dir "$MODELS/cascade3"
```

## Serve
Put together from llama.cpp's Docker page and standard server flags. **It is not a published command for this model on Arc.** `-c` is the total, shared by 2 slots of 262,144. Q8_0 is 33.6 GB, so it has to be split across both cards. Use `--split-mode layer`; `tensor` has had SYCL faults on two B70s: slow or hanging (https://github.com/ggml-org/llama.cpp/issues/26409) and crashing (https://github.com/ggml-org/llama.cpp/issues/27198, since closed as stale).

```bash
docker run --rm --name cascade3 --device /dev/dri \
  --group-add "$(getent group render | cut -d: -f3)" \
  -p 127.0.0.1:18991:8080 -v "$MODELS/cascade3:/models:ro" \
  ghcr.io/ggml-org/llama.cpp:server-intel \
  -m /models/Nemotron-Labs-Cascade-3-30B-A3B-Q8_0.gguf \
  -ngl 99 --split-mode layer -c 524288 --parallel 2 --jinja \
  --host 0.0.0.0 --port 8080
```

Ready when `curl -f http://127.0.0.1:18991/health` succeeds. Confirm in the log that both cards are used and that each slot has 262,144 tokens.

## Check it
Send to `/v1/chat/completions` with no token limit: *What is the sum of all integers from 1 to 250 that are divisible by 3 or 5? End with the number.* Good: ends with **14793**, `finish_reason` is `stop`.

## Harness
None run. Use Terminal-Bench 2.0 through Harbor, the same 8 tasks as Qwen4.

## What we ran

## Problems and fixes
Nothing has been run. What is known from elsewhere:
- **The Mamba layers** need the `SSM_SCAN` operation. llama.cpp's own SYCL support table lists it as supported for some shapes, including the usual Mamba-2 one, and not for others: https://github.com/ggml-org/llama.cpp/blob/master/docs/ops/SYCL.csv
- **Nearest thing run by someone else:** Nemotron 3.5 Lightning, the same architecture family, at Q4_0 on **one** Arc Pro B60, llama.cpp `e339c7d31`, about 130 tok/s with a drafter. https://github.com/srmiles/local-llm-benchmarks
- **Splitting across two B70s** by layer has been reported working with other models (the second issue linked under Serve). Not seen for this one.
- **If the split fails or memory runs short:** `Q4_0` (18.3 GB, same repo and revision) fits one card. Use its file name in `--include` and `-m`, and `--split-mode none` in place of `layer`.
- This machine's only llama.cpp run on record, of another model (Muse), timed out.

## Why this model
Built for coding agents, with about 3B of 31.6B parameters active and a 1M context. Only 6 of 52 layers use attention, so long sessions should need little memory. That last point is an inference from the architecture, not a measurement here.

No independent test of the full model was found as of 2026-12-21. NVIDIA's own numbers: Terminal-Bench 2.1 85.3, DeepSWE v1.1 55.4, LiveCodeBench v6 84.2, Terminal-Bench 4.0 19.1. The same table gives Qwen4-35B-A3B 85.7 and 61.8 on the first two, so **it is not shown to be better than what's served now**. NVIDIA's model card: https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B

A quantizer's test of compressed copies on a Mac solved 5 of 20 terminal tasks with reasoning capped at 1,536 tokens, for both a 2.7-bit and a 4-bit copy. It says little about Q8_0, but try real tasks early. https://huggingface.co/nabshah/Nemotron-Labs-Cascade-3-30B-A3B-MLX-10.5G

## Other routes
- **xe-serve v0.18.0** (`34e833078f`), tuned for these cards with native tool calling: needs an EXL3 copy converted on an NVIDIA or AMD GPU, and serves this family one request at a time on one card. Try it if a ready EXL3 copy appears and one session is enough.
- **vLLM** 0.25.1 or later is the engine NVIDIA documents, tested on NVIDIA GPUs with BF16 weights (63 GB). The card says nothing about Intel.
- **Q4_K_M** (24.7 GB, same GGUF repo): smaller and likely faster, lower quality.
- **TensorFold XPU:** its Intel path was shown with Nemotron 3.5 Lightning in MLX 4-bit, not Cascade 3.

## History
- 2026-12-21: first written. Nothing run.
