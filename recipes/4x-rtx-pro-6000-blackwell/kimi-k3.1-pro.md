# Kimi K3.1 Pro on 4x RTX PRO 6000 Blackwell

**Status:** lead. The published command pins about 388 GiB of RAM, more than this machine's virtual machine has.
**Last changed:** 2026-12-21
**Launch script:** [the publisher's model card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md), 2026-12-14, for four RTX PRO 6000s.
**In one line:** 2.8T parameters at 1.15 bits on Flare, up to 16 sessions sharing 2.33M tokens, 8-bit KV, DFlash2 drafter (5 tokens), about 94 of 95.6 GiB per card, 40 tok/s

## Model
| | Value | From |
|---|---|---|
| Checkpoint | `brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw`, branch `gb202-tp4-offload`, revision `9f2fc8c6f06b348f0238aa5a3e62acb2398f08a5` | [card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md) |
| Size and shape | 2.8T, 104B active, MoE, 93 layers | `config.json` and card |
| Weight format | experts at 1.15 bits (E8 lattice), the rest 4-bit, 8-bit and BF16 | card |
| Download size | 424.64 GiB | card |
| Drafter | in the package | card |
| Drafter type and length | DFlash2, 5 tokens, 8-bit | card |
| Other files | vision encoder and expert predictor, in the package | card |
| License | Kimi K3.1-Pro License | card |

## Engine
| | Value | From |
|---|---|---|
| Engine and version | Flare v0.7.5 or later. Exact build used for the numbers: not published | card |
| Patches | none | card |
| Driver and system needs | card-to-card transfer, `NVreg_EnablePCIERelaxedOrderingMode=1`, 425 GiB of NVMe | card |
| Newest version seen | Flare v0.7.8, 2026-12-21 | [releases](https://github.com/NVIDIA/hyperflare-inference/releases) |

## Settings
| | Value | Flag | From |
|---|---|---|---|
| Context per session | 1,048,576 | built in | card |
| Sessions at once | limit 16. Room for 8 full 256K sessions (2,330,112 / 262,144) | built in | card; we calculated |
| KV quant | 8-bit | built in | card |
| KV space | 44.3 GiB in all, 2,330,112 tokens, shared | what's left | card |
| Saved sessions | 14 GiB in RAM, compressed | `--prefix-cache-memory 16G --lossless-kv-compression cpu` | card |
| Prompt chunk size | 4,096 | built in | card |
| Split across cards | tensor parallel over 4 | `--gpus 0,1,2,3` | card |
| Moved off the card | experts: 256 GiB in VRAM, a full 372 GiB copy in RAM. With less RAM the rest is read from SSD | `--pool-vram 64G --pool-ram 412G` | card |
| Vision | on | built in | card |
| Tool and reasoning parsers | built in; names not published | | |
| Sampling | temperature 1.0, top-p 0.95 | built in | card |
| Every other flag and variable | `--memory-limit -1536M` keeps 1.5 GiB free per card, `CUDA_DEVICE_MAX_CONNECTIONS=32` is needed before v0.7.5 | | card |

## Memory
| | Per card | From |
|---|---|---|
| Weights | 15.7 GiB fixed + 64 GiB of experts | card |
| Drafter | in the fixed part, as far as the card says | card |
| KV | 11.1 GiB | 44.3 / 4 |
| Everything else | 3.3 GiB | we calculated, what's left |
| **Total expected** | **94.1 of 95.6 GiB** | 95.6 less the 1.5 kept free |
| Total we measured | | |
| System RAM | 372.3 experts + 16 saved sessions = 388 GiB, plus the system | card |
| Disk | 425 GiB | card |

KV check: 24 layers x (576 + 132 bytes) x 2.33M tokens = 36.9 GiB. The other 7.4 GiB is close to 65 saved states for the 69 recurrent layers at about 104 MiB each.

## Commands
Word for word from the card:

```sh
hf download brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw \
  --revision gb202-tp4-offload --local-dir ./kimi31-e8-1.15bpw-flare-tp4
mkdir -p flare-state

ulimit -l unlimited
CUDA_DEVICE_MAX_CONNECTIONS=32 flare run ./kimi31-e8-1.15bpw-flare-tp4/model.safetensors \
  --publisher-keys ./kimi31-e8-1.15bpw-flare-tp4/publisher.json \
  --trust-store ./flare-state/trust.toml \
  --gpus 0,1,2,3 \
  --host 127.0.0.1 --port 8000 \
  --served-model-name Kimi-K3.1-Pro \
  --memory-limit -1536M \
  --pool-vram 64G \
  --pool-ram 412G \
  --prefix-cache-memory 16G \
  --lossless-kv-compression cpu
```

**We changed:** nothing yet. `--pool-ram` has to come down here, which the author allows. Flare stops at start-up if an explicit value doesn't fit.

## Speed
| | Author | Ours |
|---|---|---|
| Hardware and power limit | 4x RTX PRO 6000: two Max-Q at 300 W, two Workstation at 450 W, memory overclocked, everything in VRAM or RAM | |
| Reading a new prompt | 8K: 1,090 tok/s. 32K: 1,110. 64K: 1,101. 128K: 1,087, 121 s | |
| Writing, one session | 40.4 tok/s; 47.9 with 32K of context | |
| Writing, all sessions busy | 2: 87.6 total. 4: 100.9. 8: 139.2. 16: 194.4 | |
| Coming back to a saved session | not published for four cards | |
| Start-up | 113 s | |

## Harness
The author's tests used the same weights on five cards: GSM8K 194 of 200, MMLU-Pro 171 of 200, long multi-turn tool use (BFCL v4) 108 of 200, hidden facts found up to 1,032,201 tokens.

## What's missing
- Speed with less RAM. Not published. A [Flare fix](https://github.com/local-inference-lab/hyperflare-recipes/pull/385) stops RAM holding second copies of experts already in VRAM, so about 116 GiB of RAM could be enough. It merged on 2026-12-14, after this package was built, and the card doesn't say if it's included.
- How much the 1.15-bit weights lose on real coding work. On one shared test text its drift from the original is 0.374, against 0.102 for the [1.5-bit copy](https://huggingface.co/kindlingai/Kimi-K3.1-Pro-exlr8-k1p5) on a near-identical one.

## Problems and fixes

## Why this one
The best open model for terminal work: 68.2 on Terminal-Bench 4.1, run by Artificial Analysis ([table](https://baudwell.com/blog/best-open-weight-coding-models), 2026-12-11). That's the full 1,561 GB model, not this copy.

Other routes:
- **[Argodrive](https://github.com/argonautlabsai/argodrive-ds4-kimi-k3.1):** full 4-bit experts from SSD, but two cards at most, 5.5 tok/s at best, and about 22K of context tested.
- **[vLLM-Moet hybrid](https://github.com/kacper-daftcode/vLLM-Moet/blob/main/docs/k31-hybrid-sm120.md):** 60 tok/s, needs eight cards.
- **[derpk31pro](https://github.com/chronarion/derpk31pro):** 76 tok/s, needs a DGX Station.
- **[kimi-fast-tp4](https://github.com/knapcio/kimi-fast-tp4):** streams from SSD at 22.6 tok/s, on four DGX Sparks.

## History
- 2026-12-21: written from the author's card. Nothing run.
