# NemoChonk (Mistral 5 Nano) 95B-A7B on 2x Arc Pro B70

**Status:** untested. The model has passed here on xe-serve, but that setup wasn't recorded, and the commands below (B-Line) haven't been run here.
**Date:** 2026-12-21

**License:** Mistral 5 Ecosystem Open-Weight License, not plain MIT. If you or an affiliate run a Model-as-a-Service business, or have over US$1 billion in revenue over 12 months, you need a separate commercial license before any use. Temporary internal testing and evaluation are exempt. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md

## Checkpoint
- `nxtlvltech/NemoChonk-Nano-95B-A7B-B-Line-MXFP4-Q8`, branch `main`, revision `31049b1315bd941241a7b3afa489578dd1d066cb`. 51.3 GiB including the `mtp/` drafter. Seen 2026-12-21.
- Made from `mistralai/NemoChonk-Nano-95B-A7B-Preview`. Newest seen 2026-12-21: `001e8a39c5`. It is a preview release.

## Pieces
- Engine: `nxtlvlyt/b-line`, tag `v1.4.2`, commit `bded62d2f6cbaa009bc74de3fb8aa23fd5c86d2b` (released 2026-12-21). Fork of Xenithium with a NemoChonk GPU path and several session slots across two cards. Newest seen 2026-12-21: `71a9099cae`.
- Needs Intel compute-runtime 26.44 and oneAPI 2026.2 or later. Check what this machine has before building.

## Build
From `docs/nemo-gpu-preview.md` at `v1.4.2`. Not run here.

```bash
git clone https://github.com/nxtlvlyt/b-line && cd b-line
git checkout bded62d2f6cbaa009bc74de3fb8aa23fd5c86d2b
source scripts/oneapi-env.sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=icpx \
  -DXENITHIUM_NEMOCHONK=ON -DXENITHIUM_BUILD_TESTS=ON
cmake --build build --target xenithium-server xenithium-nemochonk xenithium-test-nemochonk-host -j8

hf download nxtlvltech/NemoChonk-Nano-95B-A7B-B-Line-MXFP4-Q8 \
  --revision 31049b1315bd941241a7b3afa489578dd1d066cb --local-dir "$MODELS/nemo-mxfp4-q8"
(cd "$MODELS/nemo-mxfp4-q8" && sha256sum -c SHA256SUMS && cd mtp && sha256sum -c SHA256SUMS)
```

## Serve
Two sessions of 256K. This is the guide's two-card command with `--context`, `--slots` and drafting changed. **The author doesn't publish this combination.**

```bash
export ONEAPI_DEVICE_SELECTOR="level_zero:0,1"
build/xenithium-server \
  --model "$MODELS/nemo-mxfp4-q8" \
  --host 127.0.0.1 --port 18992 \
  --tp 2 --kv int4 --context 262144 --slots 2 \
  --drafter 0 --graphs 1 --warmup 1
```

The guide gives no readiness check; wait for the log to say it is listening, then use the request under Check it. The guide also doesn't say whether `--context` is per slot or shared by all slots. **Confirm each session really gets 262,144**, and double it if it is shared. The authors measured 25.2 GiB per card for plain decoding on two B70s, at their own settings.

This machine has no direct card-to-card transfer. B-Line has a host-memory mode (`XEN_P2P_MODE=host`); whether it is picked automatically wasn't checked.

## Check it
Send to `/v1/chat/completions` with no token limit: *What is the sum of all integers from 1 to 250 that are divisible by 3 or 5? End with the number.* Good: ends with **14793**, `finish_reason` is `stop`.

## Harness
Terminal-Bench 2.0 through Harbor, as used for Qwen4. Not run with these commands.

## What we ran
- **2026-12-21** (from the machine page): on xe-serve, 2 of 2 terminal tasks and one 253K-token prompt passed. Also tried on B-Line; no result was recorded. Versions and commands weren't recorded.

## Problems and fixes
- **System memory, check first:** the pack is 51.3 GiB, this machine has 30 GB, and without direct card-to-card transfer data is relayed through system memory. These commands haven't been shown to work in 30 GB; watch it on the first load.

## Why this model
Independent scores are good for an open model of this size, with 6.7B of 95B parameters active per token and a 1M context. These are launch-week results. Qwen4's Artificial Analysis figure on its page is from an older index version, so don't compare the two.
- Artificial Analysis Intelligence Index v5.1: 33.3, read 2026-12-21. https://www.benchleader.com/models/mistral-5-nano
- Plotly, DataAnalyticsBench (private, 43 questions), 2026-12-17: 38/43. https://plotly.com/blog/mistral-5-nano-plotly-data-analytics-bench/
- ErwanLorteau, public benchmarks through Mistral's API, max effort: GPQA Diamond 91.9, LiveCodeBench v6 91.4, IFEval 94.8. https://github.com/ErwanLorteau/mistral-5-nano-benchmarks

API results are for Mistral's hosted model, not this packed copy.

## Other routes
- **xe-serve v0.18.0** (`34e833078f`): the model has passed here on xe-serve (version not recorded). Its guide's command is `--tp 2 --mtp-k 3 --max-seq 262144`, but its CLI reference allows `--max-concurrent` for NemoChonk on one card only, so across two cards it serves one session at a time. Use it if one session is enough, or if B-Line fails.
- **`wiesion/NemoChonkXe2`** (`dcbb3461e6`): asks for at least 64 GB of system memory, and wants AVX-512 for experts that don't fit in card memory. This machine has neither.
- **`NoobBandi/CrocInfer`:** one request at a time.
- **vLLM XPU** (`mdavidson83/Mistral-5-Nano-Intel-XPU-vLLM`): tested on four B60s, not two cards.

## History
- 2026-12-21: first written. Upstream pieces read today; nothing run.
