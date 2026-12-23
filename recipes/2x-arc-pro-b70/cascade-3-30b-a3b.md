# Nemotron-Labs-Cascade-3-30B-A3B on 2x Arc Pro B70

**Status:** lead. There's a published launch command for this card, but we haven't found the weights it uses. Nothing has run.
**Date:** 2026-12-22

**Launch script:** [xe-serve's Cascade 3 guide](https://github.com/SergiioB/xe-serve/blob/v0.19.0/skills/xe-serve-model-playbooks/nemotronh/cascade-3.md), 2026-12-22, by the engine's author, for one Arc Pro B70.

**License:** OpenMDW-1.1.

## Checkpoint
The command uses a 4-bit copy called `Nemotron-Labs-Cascade-3-30B-A3B-XeBit4`, plus a drafter called `nemotron-h-dflash`. The guide doesn't link to either, and we haven't found a download. Made from `nvidia/Nemotron-Labs-Cascade-3-30B-A3B`, released 2026-12-18.

## Serve
The author's commands, word for word:

```bash
# Multi-user serving (up to 8 concurrent users / agents — 2.89x throughput, 8/8 exact)
xe-serve serve --model ~/models/Nemotron-Labs-Cascade-3-30B-A3B-XeBit4 --max-concurrent 8 --port 8000

# Single-user low-latency with DFlash K=7 + default-ON SSM prefix cache
xe-serve serve --model ~/models/Nemotron-Labs-Cascade-3-30B-A3B-XeBit4 \
  --dflash ~/models/nemotron-h-dflash --dflash-k 7 --port 8000
```

The author measured 125 tok/s for one user and 361 tok/s in total for eight, on one B70. A 64K prompt read at 9,081 tok/s. Their eight-user memory figures are for 33,000 tokens each, so how many 256K sessions fit isn't known.

## What's missing
- A download for the weights and the drafter.
- The KV quant. The commands don't set one.
- How many 256K sessions fit.

## Why this model
Built for coding agents, with about 3B of 31.6B parameters active and a 1M context. Only 6 of 52 layers use attention, so long sessions should need little memory. That last point is an inference from the architecture, not a measurement here.

No independent test of the full model was found as of 2026-12-21. NVIDIA's own numbers: Terminal-Bench 2.1 85.3, DeepSWE v1.1 55.4, LiveCodeBench v6 84.2, Terminal-Bench 4.0 19.1. The same table gives Qwen4-35B-A3B 85.7 and 61.8 on the first two, so **it is not shown to be better than what's served now**. NVIDIA's model card: https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B

A quantizer's test of compressed copies on a Mac solved 5 of 20 terminal tasks with reasoning capped at 1,536 tokens, for both a 2.7-bit and a 4-bit copy. It says little about Q8_0, but try real tasks early. https://huggingface.co/nabshah/Nemotron-Labs-Cascade-3-30B-A3B-MLX-10.5G

## Other routes
- **llama.cpp (SYCL)** with [`bartowski`'s GGUF copies](https://huggingface.co/bartowski/Nemotron-Labs-Cascade-3-30B-A3B-GGUF). We found no published command for this model on an Arc card. Splitting a model across two B70s with `--split-mode tensor` has been slow, hung or crashed for others ([1](https://github.com/ggml-org/llama.cpp/issues/26409), [2](https://github.com/ggml-org/llama.cpp/issues/27198)).
- **vLLM** 0.25.1 or later is the engine NVIDIA documents, on NVIDIA GPUs with BF16 weights (63 GB). The card says nothing about Intel.

## History
- 2026-12-21: first written. Nothing run.
- 2026-12-22: took out the llama.cpp command that was here, because we had put it together ourselves. Replaced it with xe-serve's published one.
