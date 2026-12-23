# Qwen4-35B-A3B on one RTX 3090

**Status:** untested. Complete, but nobody has run it on this machine.
**Last changed:** 2026-12-21
**Launch script:** [HyperQwen's long-context guide](https://github.com/syv-ai/HyperQwen/blob/5db33c8/qwen4/docs/long-contexts.md?plain=1#L118), 2026-12-11, by the engine's authors. It runs [`serve.sh`](https://github.com/syv-ai/HyperQwen/blob/5db33c8/qwen4/serve.sh), 2026-12-14.
**We changed:** nothing yet. It hasn't run here.
**In one line:** `syvai/Qwen4-35B-A3B-HyperQwen` on HyperQwen (patched vLLM), 2 sessions of 256K, fp8 KV in system RAM, built-in MTP drafter, about 23 of 24 GiB, 216 to 234 tok/s for one session at 300K to 500K tokens.

Links to files are at commit `5db33c8` unless they say otherwise. "Field run" is a user's test on their own RTX 3090, in [issue 578](https://github.com/syv-ai/HyperQwen/issues/578) and [issue 536](https://github.com/syv-ai/HyperQwen/issues/536).

## Model
| | Value | From |
|---|---|---|
| Checkpoint | `syvai/Qwen4-35B-A3B-HyperQwen`. The launcher pins `945a4c20f0fb1aeb0bf1be1557318544d7946e82`. Newest seen `e47f8a1d68745189fb6e724be4e21a5b5afb5292` (2026-12-08); its commit title says model card only | [docker-entrypoint.sh](https://github.com/syv-ai/HyperQwen/blob/5db33c8/qwen4/docker-entrypoint.sh), Hugging Face API |
| Size and shape | 35B mixture of experts, about 3B active, plus a 20.5B n-gram lookup table. 40 layers: 10 with attention, 30 recurrent | `config.json`; sizes from the ChriZzn README |
| Weight format | Experts NVFP4 (from `RadixArk/Qwen4-35B-A3B-NVFP4`), dense layers and head int8, recurrent projections int4. Converted by the engine's authors. NVFP4 is decoded by their own kernels, so a 3090 is fine | [checkpoint.md](https://github.com/syv-ai/HyperQwen/blob/5db33c8/qwen4/docs/checkpoint.md) |
| Download size | 43.2 GB, plus a 5 GB image | file sizes on Hugging Face; engine README |
| Drafter | Built in: the model's MTP head, Qwen's 2026-12-07 weights | checkpoint.md |
| Drafter type and length | MTP, 1 to 6 tokens a step, set by how many were accepted | [serve.sh](https://github.com/syv-ai/HyperQwen/blob/5db33c8/qwen4/serve.sh), `adapt 0.15 6 2 22` |
| Other files | N-gram table, 19.1 GiB, inside the checkpoint. Vision tower is not included | file sizes; [serving.md](https://github.com/syv-ai/HyperQwen/blob/5db33c8/qwen4/docs/serving.md#images) |
| License | Apache-2.0, engine and weights | GitHub and Hugging Face |

## Engine
| | Value | From |
|---|---|---|
| Engine and version | `syv-ai/HyperQwen`, `qwen4/` track, `5db33c8` (2026-12-14, head of `main`) **plus PR 579** at `e538d0bff2dfa0eb3d63d69835b42d1edd0b5446` | [PR 579](https://github.com/syv-ai/HyperQwen/pull/579) |
| Patches | vLLM `0.35.0rc1.dev241+g3a3294feb`, Qwen4 support from vLLM PR 71659, then 62 of their own. PR 579 adds a 63rd, which stops a crash seen after 6 hours of two-agent use | [stack.md](https://github.com/syv-ai/HyperQwen/blob/5db33c8/qwen4/docs/stack.md), issue 578 |
| Driver and system needs | Driver for CUDA 13 (615 tested by the authors, 595 in the field run), Docker, NVIDIA Container Toolkit | engine README, issue 578 |
| Newest version seen | `main` still at `5db33c8`, PR 579 still open, both 2026-12-21. The `latest` image is `sha256:a13f7bb8df34...`, not the `sha256:7839cab6381c...` of the field run | GitHub, ghcr.io |

## Settings
| | Value | Flag | From |
|---|---|---|---|
| Context per session | Up to 524,288 | `--max-model-len 524288`, set by `HOST_KV=6` | serve.sh |
| Sessions at once | 2 answered together. The pool holds 571,950 tokens **shared by all sessions**, so 2 full 256K ones (2.18) | `SEQS=2` | field run; we calculated |
| KV quant | fp8, the MTP head's too. Recurrent state bf16 | `--kv-cache-dtype fp8 --mamba-ssm-cache-dtype bfloat16` | serve.sh |
| KV space | 6 GiB in system RAM, 11,264 bytes a token. 1.2 GB on the card for the index and the rows in use | `HOST_KV=6`, `--kv-cache-memory 1200000000` | serve.sh |
| Saved sessions | On, in system RAM. Up to 12 sessions, as long as their tokens fit the same pool | `HOST_CHATS=12`, which adds `--enable-prefix-caching` | [long-contexts.md](https://github.com/syv-ai/HyperQwen/blob/5db33c8/qwen4/docs/long-contexts.md) |
| Prompt chunk size | 4,096 | `--max-num-batched-tokens 4096` | serve.sh |
| Split across cards | One card | | |
| Moved off the card | KV, token embedding, saved sessions, and the n-gram table (RAM, or read from SSD) | `HOST_KV`, `HQ_EMBED_HOST=1`, `HOST_CHATS`, `LOW_RAM` | serve.sh |
| Vision | Off | `--language-model-only` | serve.sh |
| Tool and reasoning parsers | `qwen4` for both; tool calls held to their schema | `--tool-call-parser qwen4 --reasoning-parser qwen4 --tool-strict-level parameter` | serve.sh, issue 578 |
| Sampling | temperature 1.0, top-p 0.95, top-k 20. Reasoning effort: not set by the launcher, so the model's own default | none; vLLM reads the checkpoint's file | `generation_config.json` on Hugging Face |
| n-gram table | In RAM if 52 GiB is free at start (42 + 6 + 4), else read from SSD. Same answers, about 10% slower for one session, long prompts a quarter to a third slower | `LOW_RAM`, unset is automatic | serve.sh |

Every other variable and flag the launcher sets:

| | What it does |
|---|---|
| `VLLM_KV_CACHE_LAYOUT=BLNHC` | KV order the RAM tier needs |
| `HQ_GDN_GROUP=2`, `HQ_ATTN_BLOCK=240` | how KV pages are packed; 240 is our sum from the script |
| `HQ_GDN_REPLAY=1` | keeps recurrent updates, so rejected drafts can be undone |
| `HQ_SPEC_ADAPT=0.15`, `HQ_MTP_VOCAB` | draft length rule; shorter word list for drafting |
| `HQ_HC_INT8=1`, `HQ_W4`, `HQ_W4_SIDECAR` | int8 hyper-connections, int4 recurrent projections |
| `HQ_LM_SCREEN=0` | off here, to leave 0.5 GB for long prompts |
| `HQ_PROMPT_LOGPROBS_CHUNK=128`, `VLLM_SPARSE_INDEXER_MAX_LOGITS_MB=64` | smaller working buffers |
| `HQ_MOE_SHARE=17:0.9` | only acts with 17 or more requests |
| `--moe-backend marlin --async-scheduling --no-enable-extensible-kv-cache --trust-remote-code` | engine choices |
| `--compilation-config` | decode graphs for 1 to 256 rows |
| `--kv-transfer-config` | HiSparse pool of 6 GiB, plus saved sessions: 629,142 index tokens, 24 recurrent states |

## Memory
| | Per card | From |
|---|---|---|
| Weights, with the drafter | 20.2 GiB | author; the six weight files add up to 20.17 GiB |
| Drafter | in the line above | |
| KV | 1.1 GiB | 1,200,000,000 bytes |
| Everything else | 1.7 GiB | we calculated: 23.0 - 20.2 - 1.1 |
| **Total expected** | **23.0 of 24 GiB** | author: 23,566 MiB behind 500K tokens, one request at a time. Not published for `SEQS=2` |
| Total we measured | not run | |
| System RAM | About 15 GiB with the n-gram table on SSD: 5 server, 6 pool, up to 4 saved sessions. About 47 GiB with it in RAM (37 server) | we calculated from serve.sh and serving.md |
| Disk | About 60 GB | engine README |

KV sum: (10 attention layers + 1 in the drafter) x 2 x 2 heads x 256 x 1 byte = 11,264 bytes a token. x 262,144 = 2.75 GiB a session. 6 GiB / 11,264 = 571,950 tokens = 2.18 sessions.

## Commands
The author's line, [long-contexts.md line 118](https://github.com/syv-ai/HyperQwen/blob/5db33c8/qwen4/docs/long-contexts.md?plain=1#L118):

```bash
HOST_KV=6 HOST_CHATS=12 MODE=mtp MODEL=<checkpoint> bash qwen4/serve.sh
```

The field run's settings, which its reporter and the PR's author both wrote as `MODE=mtp HOST_KV=6 HOST_CHATS=12 SEQS=2`. In Docker, with the fix:

```bash
git clone https://github.com/syv-ai/HyperQwen && cd HyperQwen
git fetch origin pull/579/head && git checkout e538d0bff2dfa0eb3d63d69835b42d1edd0b5446
cd qwen4
MODE=mtp HOST_KV=6 HOST_CHATS=12 SEQS=2 docker compose up -d --build
docker compose logs -f     # ready at "Application startup complete."
docker compose down        # stop
```

What the script then runs, put together by reading it:

```bash
vllm serve /models/Qwen4-35B-A3B-HyperQwen --served-model-name qwen4 --trust-remote-code \
  --reasoning-parser qwen4 --host 127.0.0.1 --port 8000 --kv-cache-dtype fp8 \
  --mamba-ssm-cache-dtype bfloat16 --no-enable-prefix-caching --no-enable-extensible-kv-cache \
  --async-scheduling --moe-backend marlin --language-model-only \
  --enable-auto-tool-choice --tool-call-parser qwen4 --tool-strict-level parameter \
  --max-num-batched-tokens 4096 --max-model-len 524288 --max-num-seqs 2 --kv-cache-memory 1200000000 \
  --enable-prefix-caching \
  --kv-transfer-config '{"kv_connector":"MultiConnector","kv_role":"kv_both","kv_connector_extra_config":{"connectors":[{"kv_connector":"HiSparseConnector","kv_role":"kv_both","kv_connector_extra_config":{"host_pool_gib":6}},{"kv_connector":"OffloadingConnector","kv_role":"kv_both","kv_connector_extra_config":{"spec_name":"PerGroupCPUOffloadingSpec","index_tokens":629142,"window_states":24}}]}}' \
  --speculative-config '{"method":"mtp","num_speculative_tokens":6}' \
  --compilation-config '{"cudagraph_capture_sizes":[1,2,4,8,16,24,32,48,64,96,128,192,256]}'
```

In Docker the entrypoint adds `--host 0.0.0.0`, and Compose publishes the port on this computer only. `--engram-config.disk_offload=true` is added when RAM is short.

**We changed:** `SEQS=2` instead of the author's 1, because this machine needs two sessions. It comes from the field run. PR 579 is added because the same settings crashed once without it.

## Speed
| | Author | Ours |
|---|---|---|
| Hardware and power limit | RTX 3090, 270 W | |
| Reading a new prompt | 40K in 7.0 s, 300K in 63 s, 500K in 124 s. Field run: 200K in 32 s. 4K, 32K, 128K and 256K: not published for this mode | |
| Writing, one session | 234 tok/s behind 300K tokens, 216 behind 500K, greedy summaries. Behind 90K: 239 prose, 322 programs | |
| Writing, both sessions busy | Not published. While one new prompt is being read, the other session drops to about 1 tok/s (author, 4 requests in `MODE=conc`) | |
| Coming back to a saved session | 0.34 s at 40K tokens. Field run: 0.99 s at 200K, against 35 s without `HOST_CHATS` | |
| Start-up | About 3 minutes; 11 more on the first start | |

## Harness
| | Value |
|---|---|
| Coding agent it runs with | OpenAI-compatible. The field run used the `omp` agent, two at a time |
| Test harness | None run. Use Terminal-Bench 2.0 through Harbor, 2 at a time |
| Command | |
| Result | |
| Long-context check | Not run here. Author: 12 of 12 planted codes at 300K and 400K, 11 of 12 at 500K. Field run: 12 of 12 from 63K to 507K, with `SEQS=2` |
| The author's own tests | Arithmetic 65 of 65 with KV in RAM. HumanEval 152 of 164 in plain `MODE=mtp`. Field run with PR 579: 8,674 requests over 7 h 36 min, no errors, 132 of 137 coding attempts passed, longest prompt 253,528 tokens |

## What's missing
- **Speed over this machine's link.** KV crosses it. A 3090 Ti on PCIe 3.0 x8, about the same as 4.0 x4, read a 345K prompt in 89 s with the link 85% full and still came back to a saved session in about 1.2 s ([PR 520](https://github.com/syv-ai/HyperQwen/pull/520)). USB4 or Thunderbolt is slower than that and nobody has reported it. Measure the link first.
- **Two sessions both at 256K, writing together.** The parts are measured, not that exact case.
- **Card memory with `SEQS=2`.** Only the one-request figure is published.
- **The field-run machine loaded a third-party driver change** (`gpu-unlock`). The author's 3090 doesn't use it, and the author's numbers are the ones above.

## Problems and fixes
Nothing has been run here. Known from elsewhere:
- **`Chunk ... not found in cache` after hours of use:** fixed by PR 579.
- **`index out of bounds` past 64K tokens:** traced to one card with faulty memory. Run a memory test on a second-hand 3090 before trusting it.
- **WSL2:** set `HQ_HOST_ALLOC=1` if the first request fails with an illegal memory access; newer builds do it themselves.
- **The model stops thinking or loops in long agent runs.** Reported on several engines, so it's likely the model. Keep earlier thinking in the history. https://github.com/vllm-project/vllm/issues/72149

## Why this one
Qwen4-35B-A3B scored 124 of 129 on Bendyline's independent tests, against 127 for Qwen3.8-27B in well under half the time (2026-12-04 to 12-09). https://bendyline.com/posts/mediummodelsdecember.html

The choice depends on the link speed. It is the only route found where someone ran two long coding agents on one 3090 for hours, and coming back to a long session takes about a second. The memory comparison is on the [machine page](README.md).

- **TensorFold, Morrowmake's 3.2-bit copy:** two full windows on the card, so the best fallback if the link is slow. Lost because it keeps saved sessions only in spare card memory, and two big windows leave less than one session's worth. We read this in its code (`qwen4/engine.zig`: a request starts from an empty slot unless a saved copy exists); nobody has published a test. So a long session would be read again each turn, about 40 s at 256K. Its docs say saving sessions to disk works for other models on NVIDIA cards and is refused for the rest, and Qwen4 isn't listed. That changing would make this the pick.
- **ChriZzn's vLLM build:** both sessions on the card, but they share 505K tokens and admission keeps 10% free, so about two of 227K to 250K. One user [reports](https://github.com/ChriZzn/Qwen4-35B-A3B-RTX3090/issues/1) that the same request gives different answers. No commits since 2026-12-08.
- **seppia:** a user ran [three 262K prompts at once](https://github.com/sfumato-ai/seppia/issues/437) on a 3090. Lost because recent releases keep breaking things: [reading long prompts stalled other sessions](https://github.com/sfumato-ai/seppia/issues/437) until v0.8.2, and with one slot, [switching sessions throws away the saved one](https://github.com/sfumato-ai/seppia/issues/516). Whether that also happens with two slots isn't established. Not free above US$1M revenue.
- **QEngine:** well kept and fast. By default one card holds a single 262K pool, so two long sessions take turns, moving to RAM and back. `FLASH_KV=ram` puts a pool of 1M tokens in RAM by default, which would hold two, but for Qwen4 its author has only tested that on an 8 GB card. If it works on 24 GB it could replace the pick, with no unmerged fix.
- **Mia-AiLab EXL3 kit:** the best quality found, and a user runs it daily on a 3090 in an external dock. It answers one request at a time.
- **ExLlamaV3 with TabbyAPI, NInfer, Strata:** NInfer's sessions share one pool. TabbyAPI and Strata were not checked for two full sessions.

## History
- 2026-12-21: first written. Nothing run.
