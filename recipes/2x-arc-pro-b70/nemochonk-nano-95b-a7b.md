# NemoChonk (Mistral 5 Nano) 95B-A7B on 2x Arc Pro B70

**Status:** works. On B-Line v1.4.4 it serves several agents at once, but with four long coding tasks running it slowed to about 19 tok/s each and solved fewer than [Swift](swift-qwen4-35b-a3b.md). Use Swift on this machine.
**Date:** 2026-12-22

**License:** Mistral 5 Ecosystem Open-Weight License, not plain MIT. If you or an affiliate run a Model-as-a-Service business, or have over US$1 billion in revenue over 12 months, you need a separate commercial license before any use. Temporary internal testing and evaluation are exempt. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md

## On B-Line v1.4.4: several agents at once
The better way to run Nano here. [B-Line's](https://github.com/nxtlvlyt/b-line) command for two B70s, from its [Nano guide](https://github.com/nxtlvlyt/b-line/blob/v1.4.4/docs/nemo-gpu-preview.md):

```bash
export ONEAPI_DEVICE_SELECTOR="level_zero:0,1"
build/bline-server --model ~/models/nemo-mxfp4-q8 --host 127.0.0.1 --port 8000 \
  --tp 2 --kv int4 --context 131072 --slots 4 \
  --drafter 1 --drafter-model ~/models/nemochonk-dblaze2-v2 \
  --lookup 0 --graphs 1 --warmup 1
```

**We changed:** `--context 262144`, `--prefix-cache 1` and `XEN_P2P_MODE=host`. Those come from an owner of two B70s with no direct link between the cards, who [reports it running well](https://github.com/nxtlvlyt/b-line/issues/72).

- **Weights:** `nxtlvltech/NemoChonk-Nano-95B-A7B-B-Line-MXFP4-Q8`, 51.3 GiB. **Drafter:** `nxtlvltech/NemoChonk-Nano-95B-A7B-B-Line-DBlaze-V2`, the `hf-dflash2-v2-step4000` folder.
- **Build:** no published image had Nano support when this was built. `docker/Dockerfile` with `-DXENITHIUM_NEMOCHONK=ON`, OpenSSL headers added, and compute-runtime 26.44, which the guide asks for. In that image the program is `build/xenithium-server`; `bline-server` is only an alias.

Ran here 2026-12-22, both cards, traffic between them through system memory, no GPU faults:

| | Here | Author, two B70s |
|---|---|---|
| Terminal-Bench 2.0, two at a time | 6 of 7 | not published |
| Writing, two agents busy | 113 tok/s each | 147 tok/s each |
| Reading one new 220K prompt | 84 s to the first word | 52 s at 256K |
| Reading two new 212K to 232K prompts at once | 162 to 183 s | not published |
| Next turn of a conversation over 200K | 0.8 to 2.5 s | not published |
| Memory per card | 30.7 GiB, nearly full | 27.4 to 27.9 GiB |

`overfull-hbox` failed. `cobol-modernization` isn't counted: its terminal session never started.

**System memory is the tight spot.** The server grew to 20.6 GiB on long prompts and left 4.3 GiB free of 30. Use `--prefix-cache-gib 4` (the default is 8).

### Long tasks: DeepSWE 1.1, four at a time
The same eight tasks, agent and four-at-once load as on [Swift's page](swift-qwen4-35b-a3b.md#long-tasks-deepswe-11), with `--prefix-cache-gib 4` and the server held to 24 GB of system memory. Ran here 2026-12-22, no GPU faults. We stopped it after 2 hours 7 minutes.

| Task | Nano | Agent time, Nano | Agent time, Swift |
|---|---|---|---|
| `abs-stepped-slices` | passed | 34 min | 13 min (failed) |
| `mnamer-daemon-watch-lifecycle` | passed | 53 min | 11 min |
| `kombu-virtual-queue-dead-lettering` | failed, 73 of 76 new tests | 46 min | 21 min |
| `helm-unified-manifest-stream` | failed, hit the 90-minute limit | 90 min | 16 min, run alone |
| `opa`, `oxvg`, `query-persist`, `sqlite-utils` | cut off by our stop, not counted | | |

**2 of 4 finished, and about three times Swift's agent time** on the three tasks that ran to the end on both.

- **Writing:** 19 tok/s per request, against 113 with two short tasks running.
- **Input reused from the cache:** 86%, against 98% for Swift. We halved the cache to fit system memory, which may be part of this.
- **Largest input in a finished task:** 107K to 184K tokens.

`helm` ran out of time, so it says more about speed here than about the model. A machine with a direct link between the cards, or more system memory, could do much better.

## On xe-serve: one request at a time

## Checkpoint
`mistralai/NemoChonk-Nano-95B-A7B-Preview`, Mistral's own 4-bit weights, revision `8b1fcd46eae2`. 59 GB. Newest seen 2026-12-21: `001e8a39c5`.

## Pieces
Engine: `SergiioB/xe-serve`, release `v0.18.0`, image `ghcr.io/sergiiob/xe-serve:v0.18.0`. No patches.

## Serve
The author's command for two Arc Pro B70s, word for word, from [`docs/AGENT-UPGRADE-v0.16.1.md`](https://github.com/SergiioB/xe-serve/blob/v0.18.0/docs/AGENT-UPGRADE-v0.16.1.md) lines 30 to 32:

```bash
# Nano 95B — 2x Arc Pro B70 (64 GiB VRAM, 100% resident: 6,791 tok/s 4K prefill, 163–172 tok/s MTP-K3)
xe-serve serve --model ~/models/NemoChonk.2026.Nano.95BA7B.MXFP4-MiSTRAL \
  --tp 2 --mtp-k 3 --max-seq 262144 --port 8000
```

Run `xe-serve doctor --model <folder>` first. It checks the machine and prints the command to use. On this machine, v0.18.0 printed:

```bash
xe-serve serve --model <model-dir> --tp 2 --mtp-k 3 --max-seq 262144
```

## Changes
None to the settings. We added an address and a model name.

## Speed and size
The author measured, on two B70s: 163 to 172 tok/s, reading prompts at 6,791 tok/s at 4K tokens down to 1,912 at 256K, and 26.2 GiB used on each card.

**Ran here:** 71 tok/s, averaged over 153,982 tokens. 27.5 of 30.3 GiB used per card. That's less than half the author's speed. The likely reason is that this machine's cards sit at PCIe 3.0 x8 with no direct transfer between them, so splitting a model goes through system memory. We haven't proved that.

It serves one request at a time across two cards.

## Harness
Terminal-Bench 2.0 through Harbor 0.28.0, 8 tasks, one at a time: **8 of 8** in 43 minutes, no GPU faults. One try each. These tasks don't use long inputs.

## What we ran
- **2026-12-22:** the published command on v0.18.0. 8 of 8 tasks passed.
- **2026-12-21** (from the machine page): on xe-serve, 2 of 2 terminal tasks and one 253K-token prompt passed. Also tried on B-Line. Versions and commands weren't recorded.

## Problems and fixes
- **Two requests at once fail on the newer, unreleased engine.** xe-serve `main` at `faaa045` lets Nano take several requests split across two cards. With `XE_NC_KV_POOL_TOKENS=524288` and `--max-concurrent 2 --tp 2 --max-seq 262144` it starts, then the first shared step fails with `NemoChonk: shared step is out of step with its sequence`, and every request after it gets `EP peer rank aborted` until the server is restarted. Same with `--mtp-k 0`. No GPU faults (2026-12-22).

## Why this model
Independent scores are good for an open model of this size, with 6.7B of 95B parameters active per token and a 1M context. These are launch-week results. Qwen4's Artificial Analysis figure on its page is from an older index version, so don't compare the two.
- Artificial Analysis Intelligence Index v5.1: 33.3, read 2026-12-21. https://www.benchleader.com/models/mistral-5-nano
- Plotly, DataAnalyticsBench (private, 43 questions), 2026-12-17: 38/43. https://plotly.com/blog/mistral-5-nano-plotly-data-analytics-bench/
- ErwanLorteau, public benchmarks through Mistral's API, max effort: GPQA Diamond 91.9, LiveCodeBench v6 91.4, IFEval 94.8. https://github.com/ErwanLorteau/mistral-5-nano-benchmarks

API results are for Mistral's hosted model, not this packed copy.

## Other routes
- **`wiesion/NemoChonkXe2`** (`dcbb3461e6`): asks for at least 64 GB of system memory, and wants AVX-512 for experts that don't fit in card memory. This machine has neither.
- **`NoobBandi/CrocInfer`:** one request at a time.
- **vLLM XPU** (`mdavidson83/Mistral-5-Nano-Intel-XPU-vLLM`): tested on four B60s, not two cards.

## History
- 2026-12-21: first written. Upstream pieces read today; nothing run.
- 2026-12-22: replaced our own B-Line command with xe-serve's published one.
- 2026-12-22: tried two requests at once on `faaa045`, built locally with `BUILD_KERNELS=local`. Failed on the first shared step, with and without MTP.
- 2026-12-22: B-Line v1.4.4, released the same day. Two agents at once works: 6 of 7.
- 2026-12-22: DeepSWE 1.1 on B-Line v1.4.4, four at once. 2 of 4 finished tasks passed, four cut off, 19 tok/s per request.
