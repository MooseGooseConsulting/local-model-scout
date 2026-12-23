# Swift-Qwen4-35B-A3B on a 64 GB Strix Halo

**Status:** untested
**Last changed:** 2026-12-21
**Launch script:** [audit8mind's Qwen4 profile](https://github.com/audit8mind/strix-halo-64gb/blob/df28e78/profiles/qwen4.md), 2026-12-19, for one 64 GB Strix Halo.
**In one line:** Swift-Qwen4-35B-A3B Q4_K_XL on Gufo 0.42.0, 4 slots of 256K (two full ones fit), 16-bit KV, MTP drafter, about 51 of 64 GB with one change, 34.5 tok/s each with four busy

"A8" below is [audit8mind/strix-halo-64gb](https://github.com/audit8mind/strix-halo-64gb/tree/df28e78) at `df28e78`. Its author measured on one 64 GB GMKtec EVO-X2.

## Model
| | Value | From |
|---|---|---|
| Checkpoint | `ukisai/Swift-Qwen4-35B-A3B-GGUF`, revision `660ec6cb76afef682697c24d03c331ee2d9c0d05`, `Q4_K_XL`, first shard only (sha256 `c0b1a157`) | [A8 qwen4.md](https://github.com/audit8mind/strix-halo-64gb/blob/df28e78/profiles/qwen4.md) |
| Size and shape | 35B, about 3B active, mixture of experts. 40 layers, 10 keep full context | [config.json](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/config.json) |
| Weight format | Q4_K_XL GGUF, by UkisAI, built on Unsloth's | Hugging Face |
| Download size | 24.72 + 21.76 + 1.69 + 0.90 = 49.1 GB | file sizes on Hugging Face |
| Drafter | `unsloth/Qwen4-35B-A3B-GGUF`, revision `400b9113d44de8dfb8541a690aebbeaf8f597d3b`, `MTP/mtp-Qwen4-35B-A3B-Q5_K.gguf` | A8 |
| Drafter type and length | MTP, up to 7 tokens. The engine picks the length each step | Gufo source, `mtp_policy.hpp` at v0.42.0 |
| Other files | N-gram table, Q8_0: second shard of Unsloth `UD-Q6_K` at `85a51187` (sha256 `537fac73`), saved under Swift's shard name. Vision: `mmproj-BF16.gguf` at `85a51187` | A8 |
| License | Apache 2.0 | model cards |

## Engine
| | Value | From |
|---|---|---|
| Engine and version | Gufo 0.42.0, `4c07096a292d2ae55860fab8996bac94c3f8f513`, image `ghcr.io/gufo-org/toolboxes/gufo-runtime@sha256:da68a18fa6e9253d8ca1f1543c1a64fbcb3163004b234aff6e08d902399368cc`. The digest still resolves, 2026-12-21 | A8 `sources.json`; registry |
| Patches | none | A8 |
| Driver and system needs | Rootless Podman, `/dev/kfd`, `/dev/dri`, `/dev/accel/accel0`, unlimited memlock. `ttm.pages_limit=14680064` (56 GiB), 2 GiB BIOS graphics memory. Author ran Ubuntu 26.04, kernel 7.0 | [A8 system.md](https://github.com/audit8mind/strix-halo-64gb/blob/df28e78/system.md) |
| Newest version seen | 0.44.0, 2026-12-20: smaller Qwen4 checkpoints, faster deep prompts. Not tried on this profile | Gufo changelog |

## Settings
| | Value | Flag | From |
|---|---|---|---|
| Context per session | 262,144 | `-c 262144` | A8 `serve.py` |
| Sessions at once | 4 slots. They share 15,105,005,812 bytes of KV. The engine and author call that three full contexts, but the engine counts them before taking out the fourth slot's fixed memory (`FitSessions` in `account.cpp`). By our sum it holds 2.5 to 2.8, so **two full ones** and most of a third | `-j 4` | A8; we calculated |
| KV quant | 16-bit, model and drafter. No flag to change it | none | Gufo source, `executor.cpp` |
| KV space | 14.07 GiB, at least 650,000 tokens at 23,236 bytes each | set by the engine at start | A8; we calculated |
| Saved sessions | On. Up to 8 GiB in RAM, 64 GiB on SSD | `--cache-ram-bytes 8589934592`, `--cache-disk /cache`, `--cache-disk-bytes 68719476736` | A8 |
| Prompt chunk size | engine default; the flag is ignored in 0.42.0 | none | Gufo `docs/cli.md` |
| Split across cards | one GPU | none | |
| Moved off the card | N-gram table, 20.3 GiB, read from SSD through page cache | none | A8 |
| Vision | on | `--mmproj /models/mmproj-BF16.gguf` | A8 |
| Tool and reasoning parsers | built in; thinking on, effort `high` unless the request says otherwise | none | Gufo docs |
| Sampling | not set by the author. Qwen's card: temperature 1.0, top-p 0.95, top-k 20 | none | Gufo source |
| Drafter on | MTP from its own file | `--speculative mtp --mtp-model` | A8 |
| Queue | 8 waiting requests | `--max-pending 8` | A8 |
| Address and names | localhost:18194; `qwen4-35b-a3b-q4km`, `swift-q4kxl` | `-i`, `-p`, `--served-model-name` | A8 |

## Memory
Unified memory, so one column. GiB unless marked.

| | Value | From |
|---|---|---|
| Weights | 23.02 | file size |
| Drafter and vision | 1.57 + 0.84 | file sizes |
| Everything else at load | 9.5 | 34.92 logged at load, less the files above |
| **GPU at load** | **34.92** (35,760 MiB) | A8 |
| KV, two full sessions | 2 x 23,236 bytes x 262,144 = 11.35 | we calculated. An upper bound: Gufo maps the KV as sessions grow, but the index and other fixed parts, 0.5 GiB or more, are already in the load figure |
| Saved sessions in RAM | 8.0 as published, 1.0 with our change | flag |
| **Total expected** | **up to 54.3 (58.3 GB) as published; up to 47.3 (50.8 GB) with our change** | sum |
| Most it can reach | 34.92 + 14.07 shared KV + 1.0 = 50.0 (53.7 GB) | sum |
| Total we measured | | |
| Page cache on top | up to 20.3 for the n-gram table. Linux can take it back | file size |
| Disk | 49 GB of files, up to 69 GB of saved sessions | |

Check on the KV sum: two sessions of 393,216 come to 17,427 MiB; the author's log says 17,468.

## Commands
The author's own, [word for word](https://github.com/audit8mind/strix-halo-64gb/blob/df28e78/profiles/qwen4.md), from a checkout of that repo with `LAB` set to an empty folder:

```sh
python3 scripts/assets.py fetch swift "$LAB"
python3 scripts/serve.py swift "$LAB" --pull
python3 scripts/serve.py swift "$LAB" --run 2>&1 | tee "$LAB/start.log"
```

What the last one runs:

```sh
podman run --rm --pull=never --name halo64-swift --network=host \
  --userns=keep-id:uid=1000,gid=1000 --device /dev/kfd --device /dev/dri \
  --group-add keep-groups --ulimit memlock=-1 \
  -v "$LAB/cache/swift:/cache" -v "$LAB/swift:/models:ro" --device /dev/accel/accel0 \
  ghcr.io/gufo-org/toolboxes/gufo-runtime@sha256:da68a18fa6e9253d8ca1f1543c1a64fbcb3163004b234aff6e08d902399368cc \
  gufo serve llm -i 127.0.0.1 -p 18194 \
  -m /models/Swift-Qwen4-35B-A3B-Q4_K_XL-00001-of-00002.gguf \
  --served-model-name qwen4-35b-a3b-q4km --served-model-name swift-q4kxl \
  --mmproj /models/mmproj-BF16.gguf -c 262144 -j 4 \
  --speculative mtp --mtp-model /models/mtp-Qwen4-35B-A3B-Q5_K.gguf \
  --max-pending 8 --cache-ram-bytes 8589934592 \
  --cache-disk /cache --cache-disk-bytes 68719476736
```

Ready when `curl -fsS http://127.0.0.1:18194/v1/models` answers. `python3 scripts/check_sessions.py < "$LAB/start.log"` checks the KV space. Stop with Ctrl+C.

**We changed:** one number, not yet run. `--cache-ram-bytes 1073741824`, down from 8 GiB. The author's box did nothing else; this one is also a file server, and the published setting comes to 58 GB with two full sessions. Saved sessions still go to SSD. Gufo will warn at start that the RAM cache can't hold a full session (`event=ram_budget_below_context`). That's expected.

Watch for this: Gufo's docs say a session too big for the RAM cache is kept on SSD only. But the same author saw Gufo refuse to save a 2 GB session with a 512 MiB RAM cache, on another model. If long sessions stop being saved, only the live slots keep their place. Raise the RAM cache again, or drop to `-j 2`.

## Speed
| | Author | Ours |
|---|---|---|
| Hardware and power limit | 64 GB EVO-X2. No fixed power limit | |
| Reading a new prompt: 4K, 32K, 128K, 256K | 2,796 tok/s, median of 20 requests around 12K long. Longer ones not published for this profile. Base Qwen4 on Gufo 0.40.0: 60,889 tokens in 23 s. Gufo's own 128 GB figures for base Qwen4: 2,568 tok/s at 256K | |
| Writing, one session | not published for this profile. Base Qwen4 on 0.40.0: 103.5 tok/s greedy after a cold 61K prompt, 109 to 118 on repeats | |
| Writing, all sessions busy | 34.5 tok/s each, four synthetic clients, 12K prompts | |
| Coming back to a saved session | 1.26 s median to first token, 62% reused. Base Qwen4, same prompt again: about 0.02 s | |
| Start-up | not published | |

## Harness
| | Value |
|---|---|
| Coding agent it runs with | not named for this profile. The author's base-Qwen4 replay was a Pi session |
| Test harness | not run yet |
| Command | |
| Result | |
| Long-context check | not published. Largest known: 943 real requests with a median prompt of 81,298 tokens, at most two at once, on 15 and 16 December. The author switched to two 384K slots on the 16th |
| The author's own tests | `python3 benchmarks/qwen.py parallel --clients 4 --turns 4` |

## What's missing
- Nobody has shown two full 256K sessions at once. Fill two, go back to each, and watch free memory.
- Speed of one session, and of a cold 256K prompt, on this profile.
- Whether long sessions are still saved to SSD with a 1 GiB RAM cache. Check for `cache_disk_hit` in the request log after pushing one out.
- The current setup's own numbers, to compare against.

## Problems and fixes
Known before running it:
- **It writes a lot.** With the bigger BF16 table, the author's cache wrote 753 GB in 13.5 hours, about 1.3 TB a day. On a file server, put the cache on a drive you don't mind wearing, or set it smaller.
- **Reads and writes compete.** The n-gram table and the saved sessions shared one drive. Gufo waited on disk 17.7% of the time with the 38 GiB BF16 table, 2.5 to 8.8% with the Q8_0 one. Swift's own second shard is a different, smaller file; use the author's downloader.
- **One new prompt slows the others.** On 0.40.0 a 100K prompt took 46 s to first token while two other sessions dropped to 6 to 10 tok/s.

## Why this one
- **The model.** Artificial Analysis ran both: base Qwen4 gets 21.2% on Terminal-Bench 4.1 at `xhigh` effort and [11.1% at `high`](https://artificialanalysis.ai/models/comparisons/qwen4-35b-a3b-vs-qwen3-5-122b-a10b), which is what this setup uses by default. Qwen3.6-35B-A3B gets 0.0%. On AA-Briefcase it's 1488 or 1489 against 717 ([Qwen4](https://artificialanalysis.ai/models/qwen4-35b-a3b), [Qwen3.6](https://artificialanalysis.ai/models/qwen3-6-35b-a3b), read 2026-12-21).
- **The fine-tune.** UkisAI, the maker, says Swift uses 48% fewer thinking tokens on Terminal-Bench 2.1 and scores 77 against 70 for the base. Independent: [92 against 82 on HenchBench](https://gremlinlabs.com/blog/henchbench-testing-20-local-models-agentic-assistant-work), with a 180 s limit per task (figure carried over from the B70 page).
- **The engine.** One tester gave [Gufo and Ciru's build the same eight code reviews](https://huggingface.co/ciruai/Qwen4-35B-A3B-Ciru-MASTERCLASS/discussions/5), four at a time, 256K, low effort, 128 GB machine. Gufo finished in 168 s; Ciru's took 342 and 428 s, because it wrote about three times as much.
- **The evidence.** The only Qwen4 setup found that was used for real work on a 64 GB machine.

Other routes:
- **Ciru MASTERCLASS v6.1, `vision-dflash-64gb`** (`ciruai/Qwen4-35B-A3B-Ciru-MASTERCLASS`, `4a1c17d`): faster per token, and its 38 GiB cap suits a shared machine. Tested only on 128 GB, with four prompts of 95K to 123K. Two full sessions come to 36.7 GiB by our sum, and its engine holds back 1.5 of the 38, so they may not both fit. Its Loom engine has open reports of [agent turns ending early past 160K tokens](https://github.com/ROCm/hrx-system/issues/4099) with other Qwen4 packages. Try it if those close, with `--memory_bytes=42949672960`.
- **Muse Glimmer 1.5 on Gufo** (same A8 repo): smarter, holds more sessions, and ran two agents to 103K and 149K tokens on 64 GB. Read new text at about 400 tok/s in those runs, mostly small pieces; no long cold read was published. Needs a development build, whose clean rebuild the author hadn't tested. A fifth session crashed on an eight-slot setup. One tool call failed after four minutes. Try it if quality matters more than waiting.
- **halogen 0.23.12:** closed source, 128 GB numbers only, and its start-up rule would probably cut the pool to one full session.
- **PaoAI STRIX Q4-2.0:** tested under a 60 GB cap on a 128 GB machine, 2,934 tok/s reading at 240K and 79 tok/s writing. Number of sessions not published, so it's a lead.
- **Crucible:** its author asks for 96 to 128 GB.
- **libstrix (vLLM):** no 64 GB setup found in its README or Docker page, and slower on Qwen4 with one request.
- **WHIRL:** measured on 64 GB, Windows only.
- **Gungnir:** batching tested with 512-token slots only.

## History
- 2026-12-21: written from published sources. Nothing run. Newest seen: Swift GGUF `13978aa` (2026-12-18, README only since `660ec6c`), Unsloth GGUF `3260a77` (2026-12-09), Gufo 0.44.0.
