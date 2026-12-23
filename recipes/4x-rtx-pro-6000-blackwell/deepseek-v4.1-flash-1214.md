# DeepSeek-V4.1-Flash-1214 on 4x RTX PRO 6000 Blackwell

**Status:** untested. The same model is [in use here on Flare](README.md#in-use-here) instead
**Last changed:** 2026-12-21
**Launch script:** [vLLM-Moet's recipe for four RTX PRO 6000s](https://github.com/kacper-daftcode/vLLM-Moet/blob/55975e2edd33f2fbf87be9ce2b646dca0e86151a/recipes/deepseek-v41-4xpro6000.md), 2026-12-14, by the engine's author.
**We changed:** nothing yet. It hasn't run here.
**In one line:** the maker's own weights on vLLM-Moet r43, 8 sessions of up to 512K, 4-bit KV, DSpark drafter (7 tokens), about 90 of 95.6 GiB per card plus 253 GiB of RAM, 859 tok/s on code for one session (author's number)

## Model
| | Value | From |
|---|---|---|
| Checkpoint | `deepseek-ai/DeepSeek-V4.1-Flash-1214`, revision `1589ebaad349c28fa53ee02584ff0b48c1728522` | [Hugging Face](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214), read 2026-12-21. The author doesn't name a revision |
| Size and shape | 763B: a 552B MoE with 16B active when writing (8B when reading), plus a 196B lookup table (Engram) | [release tracker](https://nlp.com.ai/models/) |
| Weight format | the maker's own: 4-bit MXFP4 experts, 8-bit MXFP8 for the rest, 8-bit table. Not re-quantized | [guide](https://github.com/kacper-daftcode/vLLM-Moet/blob/55975e2edd33f2fbf87be9ce2b646dca0e86151a/docs/dsv41-sm120.md) |
| Download size | 510.31 GB (475.2 GiB) | Hugging Face file sizes |
| Drafter | built into the checkpoint, 7.4 GiB | we calculated, from the file headers |
| Drafter type and length | DSpark, 7 tokens | launch script, `SERVED=1` |
| Other files | vision encoder (0.9 GiB) and the table (188.8 GiB) are in the checkpoint | we calculated, from the file headers |
| License | MIT | model card |

## Engine
| | Value | From |
|---|---|---|
| Engine and version | `kacper-daftcode/vLLM-Moet`, image `ghcr.io/kacper-daftcode/vllm-moet:dsv41-r43`, digest `sha256:7d4d00d2fed4768efae7edc5ea3df982f141e0bf10f5a8da6944a3a4a75de713`, 2026-12-14. Launch script last changed in `1360f254db` | registry and git, read 2026-12-21 |
| Patches | all inside the image: a vLLM nightly (`df3bd094`) with faster kernels for these cards, 4-bit KV, and direct card-to-card transfer | [guide](https://github.com/kacper-daftcode/vLLM-Moet/blob/55975e2edd33f2fbf87be9ce2b646dca0e86151a/docs/dsv41-sm120.md) |
| Driver and system needs | CUDA 13 driver (author used 610.43.02), Docker with NVIDIA toolkit, card-to-card PCIe transfer working. A KVM guest with passed-through cards is said to work. 320 GiB of RAM or more with the RAM tier on, 600 GB of free disk | [recipe](https://github.com/kacper-daftcode/vLLM-Moet/blob/55975e2edd33f2fbf87be9ce2b646dca0e86151a/recipes/deepseek-v41-4xpro6000.md) |
| Newest version seen | r43 is the newest `dsv41` image; repo `main` at `55975e2edd` (2026-12-22 UTC) | registry and git, 2026-12-21 |

## Settings
| | Value | Flag | From |
|---|---|---|---|
| Context per session | 524,288 | `--max-model-len 524288` | launch script default |
| Sessions at once | limit 8. The KV space holds 24 full 256K sessions (6,298,777 / 262,144), and it's shared | `--max-num-seqs 8` | launch script; we calculated |
| KV quant | 4-bit NVFP4 for the main cache, 4-bit MXFP4 for the index keys. Sliding-window and drafter KV: not published | `--kv-cache-dtype nvfp4_ds_mla`, `--attention-config` | launch script |
| KV space | 10.81 GiB per card, 6,298,777 tokens in all | `--gpu-memory-utilization 0.94` | [r43 record](https://github.com/kacper-daftcode/vLLM-Moet/blob/55975e2edd33f2fbf87be9ce2b646dca0e86151a/docs/benchmarks/dsv41-sm120-r43-1214-2026-12-14.md), [r39 record](https://github.com/kacper-daftcode/vLLM-Moet/blob/55975e2edd33f2fbf87be9ce2b646dca0e86151a/docs/benchmarks/dsv41-sm120-r39-2026-12-06.md) for the GiB |
| Saved sessions | on, in three places: VRAM, 64 GiB of RAM, then SSD. 64 GiB holds about 76M tokens at 896 bytes each (we calculated). Nothing deletes the SSD files; the author ships a cleanup script | `--kv-offloading-size 64`, `--kv-transfer-config` | launch script |
| Prompt chunk size | 8,192 | `--max-num-batched-tokens 8192` | launch script, `SERVED=1` |
| Split across cards | tensor parallel over 4 | `--tensor-parallel-size 4` | launch script |
| Moved off the card | the 188.8 GiB table, in RAM | engine default | guide |
| Vision | on | `LANGUAGE_ONLY=1` turns it off | launch script |
| Tool and reasoning parsers | `deepseek_v41` for both, plus the matching tokenizer mode | `--tool-call-parser`, `--reasoning-parser`, `--tokenizer-mode`, `--enable-auto-tool-choice` | launch script |
| Sampling | not set by the launcher. DeepSeek's card says temperature 1.0, top-p 1.0. Thinking effort defaults to high | `reasoning_effort` in the request | launch script, model card |
| Every other flag and variable | `--moe-backend b12x` (expert kernels), `--max-cudagraph-capture-size 64`, `--compilation-config` replay graphs 128 and 256 (faster reading), `--enable-prompt-tokens-details`, `NCCL_P2P_LEVEL=SYS` and `NCCL_P2P_DISABLE=0` (card-to-card transfer), `CUDA_DEVICE_MAX_CONNECTIONS=32`, `PYTORCH_ALLOC_CONF=pinned_max_round_threshold_mb:256` (saves 75 GiB of RAM), `B12X_DYNAMIC_DETERMINISTIC_OUTPUT=1`, `VLLM_ENGINE_READY_TIMEOUT_S=3600`, and the `VLLM_MOET_*` switches | `SERVED_SWITCHES` in the script | [script](https://github.com/kacper-daftcode/vLLM-Moet/blob/55975e2edd33f2fbf87be9ce2b646dca0e86151a/docker/sm120/run-dsv41.sh); each switch is explained in the guide |

## Memory
| | Per card | From |
|---|---|---|
| Weights | 69.8 GiB | we calculated: (268.95 experts + 9.17 other + 0.90 vision) / 4 |
| Drafter | 1.8 GiB | we calculated: 7.39 / 4. The script's header says turning it off frees 2.4 |
| KV | 10.8 GiB | author measured |
| Everything else | 7.5 GiB | we calculated: what's left under the 0.94 limit |
| **Total expected** | **89.9 of 95.6 GiB** | 0.94 x 95.6. The author measured [92,329 MiB (90.2 GiB)](https://github.com/kacper-daftcode/vLLM-Moet/blob/55975e2edd33f2fbf87be9ce2b646dca0e86151a/docs/benchmarks/dsv41-sm120-p2p-m256-2026-12-08.md) on an earlier image with more graphs |
| Total we measured | | |
| System RAM | 253 GiB: 189.0 table + 64 saved sessions, plus the server processes | guide |
| Disk | 510 GB weights, about 30 GB image, a few GB of tuning cache, and the SSD session store | guide |

KV check: 2.5 stored rows per token (layers 2, 8 and 14 at half rate, layer 20 at full rate) x (288 + 68 bytes) = 890 bytes per card. The author's saved-session record is 896. The VRAM pool works out at 1,843 bytes per token, because the sliding-window and drafter caches share it. The 24 sessions use the larger figure.

## Commands
Word for word from [the recipe](https://github.com/kacper-daftcode/vLLM-Moet/blob/55975e2edd33f2fbf87be9ce2b646dca0e86151a/recipes/deepseek-v41-4xpro6000.md), run from a checkout of the repo:

```bash
export IMAGE=ghcr.io/kacper-daftcode/vllm-moet:dsv41-r43
docker pull "$IMAGE"

export MODEL_DIR=/srv/models/DeepSeek-V4.1-Flash-1214
export CACHE_DIR=/srv/cache/ds41
hf download deepseek-ai/DeepSeek-V4.1-Flash-1214 --local-dir "$MODEL_DIR"

# Step 4a — first start only (populates CACHE_DIR)
GPUS=0,1,2,3 GPU_MEM_UTIL=0.92 docker/sm120/run-dsv41.sh
# Wait until http://127.0.0.1:8001/health returns 200, then stop cleanly:
docker stop -t 60 ds41-flash

# Step 4b — served configuration (set KV_OFFLOAD_GIB=0 on 256 GB hosts without host-RAM tier)
GPUS=0,1,2,3 SERVED=1 GPU_MEM_UTIL=0.94 \
  KV_OFFLOAD_GIB=64 KV_OFFLOAD_FS_DIR=/srv/kvcache KV_OFFLOAD_PROMPT_ONLY=0 \
  INDEXER_TP_SHARD_MIN_ROWS=2048 \
  docker/sm120/run-dsv41.sh
```

Ready when `curl -s 127.0.0.1:8001/health` succeeds. Stop with `docker stop -t 60 ds41-flash`; the author warns against `docker kill`.

Step 4b runs this. We got it by running the script against a fake `docker` that only prints. The `VLLM_MOET_*` variables are left out here; they're the `SERVED_SWITCHES` list in the script.

```bash
docker run -d --name ds41-flash --restart no --gpus '"device=0,1,2,3"' --ipc host --shm-size 32g \
  -p 127.0.0.1:8001:8001 --ulimit memlock=-1:-1 --ulimit stack=67108864 \
  -v $MODEL_DIR:/model:ro -v $CACHE_DIR/dot-cache:/root/.cache -v $CACHE_DIR/deep_gemm:/root/.deep_gemm \
  -v /srv/kvcache:/srv/kvcache \
  -e VLLM_ENGINE_READY_TIMEOUT_S=3600 -e CUDA_DEVICE_MAX_CONNECTIONS=32 \
  -e NCCL_P2P_DISABLE=0 -e NCCL_P2P_LEVEL=SYS \
  -e B12X_DYNAMIC_DETERMINISTIC_OUTPUT=1 -e PYTORCH_ALLOC_CONF=pinned_max_round_threshold_mb:256 \
  <the VLLM_MOET_* list> \
  ghcr.io/kacper-daftcode/vllm-moet:dsv41-r43 \
  --model /model --served-model-name deepseek-ai/DeepSeek-V4.1-Flash --tensor-parallel-size 4 \
  --tokenizer-mode deepseek_v41 --reasoning-parser deepseek_v41 \
  --tool-call-parser deepseek_v41 --enable-auto-tool-choice \
  --kv-cache-dtype nvfp4_ds_mla --gpu-memory-utilization 0.94 \
  --max-model-len 524288 --max-num-seqs 8 --max-num-batched-tokens 8192 \
  --max-cudagraph-capture-size 64 --enable-prompt-tokens-details --moe-backend b12x \
  --speculative-config '{"method":"dspark","num_speculative_tokens":7,"draft_sample_method":"probabilistic","rejection_sample_method":"block","enable_adaptive_verification":false,"moe_backend":"b12x"}' \
  --compilation-config '{"decoder_replay_cudagraph_capture_sizes":[128,256]}' \
  --kv-offloading-size 64 \
  --kv-transfer-config '{"kv_connector":"OffloadingConnector","kv_role":"kv_both","kv_connector_extra_config":{"spec_name":"TieringOffloadingSpec","secondary_tiers":[{"type":"fs","root_dir":"/srv/kvcache/v41-interleaved","n_read_threads":16,"n_write_threads":16,"locality":"LOCAL"}],"offload_prompt_only":false}}' \
  --attention-config '{"indexer_kv_dtype":"mxfp4","indexer_tp_shard_min_rows":2048}' \
  --host 0.0.0.0 --port 8001
```

**We changed:** nothing.

## Speed
| | Author | Ours |
|---|---|---|
| Hardware and power limit | 4x RTX PRO 6000 Workstation Edition, 425 W, all PCIe 5.0 x16, memory overclocked by 5000 MHz, 128 GiB BAR, not described as a VM | |
| Reading a new prompt | 23K: 36,825 tok/s, 0.62 s. 74K: 36,326, 2.0 s. 147K: 34,362, 4.3 s. 196K: 33,748, 5.8 s. 367.5K: 34,500, 10.7 s | |
| Writing, one session | 859 tok/s median, code, temperature 1.0, thinking off. Prose about 293 on the October weights | |
| Writing, all sessions busy | 8 sessions, 65K prompts: 260 each, 2,078 total | |
| Coming back to a saved session | 221K tokens from SSD in 1.6 s, on the October weights | |
| Start-up | first start about 22 min, later about 9 | |

All from the [r43 record](https://github.com/kacper-daftcode/vLLM-Moet/blob/55975e2edd33f2fbf87be9ce2b646dca0e86151a/docs/benchmarks/dsv41-sm120-r43-1214-2026-12-14.md), the [speed run](https://github.com/kacper-daftcode/vLLM-Moet/blob/55975e2edd33f2fbf87be9ce2b646dca0e86151a/docs/benchmarks/brrr-dsv41-2026-12-14.md) and the guide. The author is the only source. Those runs also used settings the command above doesn't turn on: `VLLM_MOET_HOST_2M_PTE=vmm`, `VLLM_MOET_CE_COMM_V2_ARENA_MB=48` and a row limit of 256 for card-to-card transfers. Expect somewhat less.

## Harness
| | Value |
|---|---|
| Coding agent it runs with | not published |
| Test harness | not run |
| Command | |
| Result | |
| Long-context check | author: 6 of 6 hidden facts found, prompts up to 367.5K tokens |
| The author's own tests | GSM8K 198 of 200, same answer twice on 4 of 4 prompts |

## What's missing
- Whether card-to-card transfer works inside this machine's virtual machine. Run `nvidia-smi topo -p2p r` there first. Without it the author says it's about 10% slower.
- What one card at PCIe x8 costs. Every published run had all four at x16.
- Two full 256K sessions running together. The author tested 8 at 65K and one at 367K.
- A real coding agent run, with thinking on.

## Problems and fixes
None yet. The script refuses to start if `/dev/shm/vllm_moet_ab.json` is left over from an earlier run.

## Why this one
Terminal-Bench 4.1, run by Artificial Analysis: 53.0, against 49.0 for Amazon Ergo ([comparison](https://artificialanalysis.ai/models/comparisons/deepseek-v4-1-flash-vs-amazon-ergo), read 2026-12-21). Run by Vals AI: 44.95, against 43.94 and 48.99 for two Ergo runs ([Vals](https://www.vals.ai/benchmarks/terminal-bench-4-1), 2026-12-21). DeepSeek's own number is 61.1, in Claude Code. The weights here are the ones those tests used, not a smaller copy.

Other routes:
- **Flare, [ready-made package](https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-FLARE/tree/gb202):** the strongest rival. Reads prompts 2.5 times faster and has room for 85 full sessions. Lost because its longest published prompt test on these weights is 128K, an earlier build this month [failed mid-answer](https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-FLARE/discussions/1), and Claude Code's tool search [gets errors](https://github.com/NVIDIA/hyperflare-inference/issues/1176). Fix those and it probably wins.
- **[ixobert's Rust engine](https://github.com/ixobert/deepseek-v4.1-flash-sm120-rtx-pro-6000):** full-precision KV and four sessions measured at 256K (394 tok/s in all). Slower at reading, 12,800 tok/s. Its KV setting and total memory per card weren't worked out.
- **[ellswoau's SGLang setup](https://github.com/ellswoau/deepseek-v4.1-flash-1017-tp-4-rtx-pro-6000):** the October weights, and about 400 GB of RAM.

## History
- 2026-12-21: written from the author's repo. Nothing run.
