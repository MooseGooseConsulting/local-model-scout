# d3 27B, a decision model, on one Arc Pro B70

**Status:** works
**In one line:** TurinTech's IQ4_XS GGUF on llama.cpp (SYCL), 91.6% on DecideBench v2 against 88.7% for Kev 27B, 1.6 s per decision, 16.1 GiB of one card.

A decision model (also called System 1) takes a situation, a question and a few options, and returns one option with probabilities. It isn't for chat or coding.

## What it is
| | Value | From |
|---|---|---|
| Checkpoint | `turintech/d3-27B-Artemis-GGUF`, `f5190161555e9296e381bb16e40bf753a27c39da`, `d3-27B-Artemis-IQ4_XS.gguf`, 14.95 GB | ran here |
| Engine | `ghcr.io/ggml-org/llama.cpp:server-intel` build b13597, `sha256:4066026eabdcc05182df7145037ef0529048cf0f3acc451c50cd2b9a5ba475d8` | ran here |
| License | Apache-2.0 | model card |
| Newest version seen | both, 2026-12-22 | |

## Command
The [publisher's](https://huggingface.co/turintech/d3-27B-Artemis-GGUF), measured by them on an RTX 5090:

```bash
llama-server -m d3-27B-Artemis-IQ4_XS.gguf --port 8080 -c 16384 -ub 4096 -b 4096 -np 1
```

As run here, on one card (`renderD129` is the second one):

```bash
docker run -d --name d3 --network host --device /dev/dri/renderD129 \
  --user "$(id -u):$(id -g)" --group-add "$(getent group render | cut -d: -f3)" \
  --cap-drop ALL --security-opt no-new-privileges -e HOME=/tmp \
  -v "$MODELS/d3-27B-Artemis-IQ4_XS.gguf:/weights/m.gguf:ro" \
  ghcr.io/ggml-org/llama.cpp:server-intel -m /weights/m.gguf --alias d3 --host 127.0.0.1 --port 8080 \
  -dev SYCL0 -ngl all -c 16384 -b 4096 -ub 4096 -np 1 --cache-ram 0 --ctx-checkpoints 0
```

**We changed:** named the card, and turned off two caches a one-shot model doesn't use. Requests go to `/v1/systemone`.

## Results
[DecideBench v2](https://github.com/choyiny/decidebench) `131542ea`, all 450 questions, twice, one at a time. Same engine and flags for both models, one on each card. Ran here 2026-12-22, no GPU faults.

| | d3 27B | Kev 27B |
|---|---|---|
| Correct | **91.6%** | 88.7% |
| Both of a matched pair correct | **84.9%** | 78.7% |
| Hard questions | **88.0%** | 84.6% |
| Median time per decision, about 1,450 tokens in | 1.59 s | 1.70 s |
| Card memory | 16.1 GiB | 18.4 GiB |
| Same answers on the second pass | 450 of 450 | 450 of 450 |

d3 alone was right on 16 questions and Kev alone on 8. That leans towards d3, but a gap that size can still be luck. Other boards split: 67.15 against 59.56 on the [Jev Decision Index](https://huggingface.co/spaces/multimodalart/jev-decision-index)'s private tests, and level on [AIMultiple](https://aimultiple.com/system-one) (54.82 and 55.18).

On the benchmark's own page, hosted Jev 1.16 gets 97.3% in 115 ms, and the best self-hosted model, pplx-decider, 92.2% on an RTX PRO 6000.

## Problems
- **One prompt can be at most 4,096 tokens** at these settings.
- **Slow for a decision model.** Most of the time is reading the prompt. A faster engine or a smaller model is the next thing to look for.
- The benchmark has no entry for either model. Both ran through its `kev-4b` slot with `KEV_BASE_URL` pointed at the server.

## Other routes
- **WeMM-Decision** (`Rover00/WeMM-Decision`): 69.39 on the private tests. No GGUF; 52 GB to download and convert.
- **karpo-decision 31B, Duumvir 31B, REAX 1.5:** about 74 on the private tests. No working route on this card was found: karpo needs a patched llama.cpp, Duumvir has its own engine, REAX is 93 GB.

## History
- 2026-12-22: first run, against Kev.
