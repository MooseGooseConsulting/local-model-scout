# Swift Qwen4-35B-A3B on 2x Arc Pro B70

**Status:** works
**In one line:** a Qwen4 fine-tune that writes less, EXL3 4.17-bit weights and 8-bit KV on xe-serve v0.18.0, one server on each card, 2 agents per card, 25.1 GiB per card, 149 tok/s per agent.

**Launch script:** [`serve-b70.sh`](https://huggingface.co/SharkQuant/Swift-Qwen4-35B-A3B-EXL3-4.17bpw/blob/c7150aa81672e161e6a2af3f5652d74a8b8b7b7e/serve-b70.sh), 2026-12-14, by the checkpoint's publisher, for one Arc Pro B70.
**We changed:**
- **Prefix cache on** (`--prefix-cache-mb 2048` in place of `--no-prefix-cache`). Agents send the whole conversation every turn, and this is the setting the [model card](https://huggingface.co/SharkQuant/Swift-Qwen4-35B-A3B-EXL3-4.17bpw/blob/c7150aa81672e161e6a2af3f5652d74a8b8b7b7e/README.md) gives for caching.
- **No default reply limit** (left out `--default-max-tokens 16384`), so long answers aren't cut.
- **Engine v0.18.0** instead of the v0.15.0-rc.2 it was written for.
- **One server per card**, because there are two cards.
- **Left out `XE_DFLASH_ROUND_LOG=1`**, which only adds logging. No reason was recorded.

It has never been run here exactly as published.

"Ran here" means measured on this machine on 2026-12-22.

## What it is
| | Value | From |
|---|---|---|
| Checkpoint | `SharkQuant/Swift-Qwen4-35B-A3B-EXL3-4.17bpw`, `c7150aa81672e161e6a2af3f5652d74a8b8b7b7e`. About 19 GiB without its copy of the lookup table | ran here |
| Original model | [`ukisai/Swift-Qwen4-35B-A3B`](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B), Apache-2.0 | model card |
| Lookup table | `SergiioB/Qwen4-35B-A3B-PLE` `7bccf985`, `ngram_int8_row128.bin`. The checkpoint's own table is byte-for-byte the one Qwen4 ships | file hashes |
| Drafter | `nxtlvltech/DBlaze-FT-Qwen4-35B-A3B` in the main command, the same file the publisher's script checks for; `RadixArk/Qwen4-35B-A3B-Dflash2` `162f0a55` in the four-session one | ran here |
| Engine | `ghcr.io/sergiiob/xe-serve:v0.18.0`, `sha256:472c2b59bafd36fada6afb4c3f674bb00265adc7031ccd06875957eba393d7a0` | ran here |

## Commands
Download, skipping the 19 GB table you already have from the Qwen4 recipe:

```bash
hf download SharkQuant/Swift-Qwen4-35B-A3B-EXL3-4.17bpw --revision c7150aa81672e161e6a2af3f5652d74a8b8b7b7e \
  --exclude ngram_embedding.safetensors --local-dir "$MODELS/swift-qwen4-exl3-4.17"
```

You also need the lookup table (from the Qwen4 recipe) and the publisher's drafter and vision file:

```bash
hf download nxtlvltech/DBlaze-FT-Qwen4-35B-A3B --exclude "*.gguf" --local-dir "$MODELS/dblaze-ft"
hf download SharkQuant/Swift-Qwen4-35B-A3B-XeBit4.9 qwen4_vision.safetensors --revision 8718441be0bdf303c1a4483ae7f6de93db93c7a1 --local-dir "$MODELS/swift-vision"
```

**Start one server on each card.** The publisher's settings, with the changes listed at the top:

```bash
for d in 0 1; do
docker run -d --name swift-card$d --network host --device /dev/dri \
  --user "$(id -u):$(id -g)" \
  --group-add "$(getent group render | cut -d: -f3)" --group-add "$(getent group video | cut -d: -f3)" \
  --cap-drop ALL --security-opt no-new-privileges --ulimit memlock=-1 -e HOME=/tmp \
  -e XE_GDN_FUSED_M8=1 -e XE_DFLASH_ADAPTIVE_K=1 -e XE_DFLASH_TREE=0 \
  -v "$MODELS/swift-qwen4-exl3-4.17:/model:ro" -v "$MODELS/qwen4-ple:/ple:ro" \
  -v "$MODELS/dblaze-ft:/draft:ro" -v "$MODELS/swift-vision:/vision:ro" \
  ghcr.io/sergiiob/xe-serve:v0.18.0 serve --model /model --no-mtp --dflash /draft --dflash-k 7 \
  --vision /vision/qwen4_vision.safetensors --vision-residency ram \
  --ngram-table /ple/ngram_int8_row128.bin --ngram-residency nvme \
  --prefill-chunk 4096 --prefill-layer-slice 2 --max-concurrent 2 --max-seq 524288 --kv-quant int8 \
  --prefix-cache-mb 2048 --no-update-check --device $d --host 127.0.0.1 --port 1830$d --served-model-name swift
done
```

**Our other command, which nobody published.** Before finding this script we ran Swift with the [stock Qwen4 command](qwen4-35b-a3b.md#serve), made for a different checkpoint and drafter. It opens four slots per card, but nobody has shown that four full 256K sessions fit. Several results below come from it, and they're marked **our mix**.

## Results
Ran here 2026-12-22, a server on each card.

| | Publisher's script, with our changes | Our mix | Stock Qwen4 on its own command |
|---|---|---|---|
| Terminal-Bench 2.0, 8 tasks, two at a time per card | 8 of 8 | 8 of 8, 8 of 8 | 7 of 8, 7 of 8 |
| Writing, per request on those tasks | 149 tok/s | 153, 130 tok/s | 131, 127 tok/s |
| Tokens written for the 8 tasks | 195K | 196K, 226K | 230K, 260K |
| A new 246K prompt | 44 to 51 s | 49 to 52 s | 51 to 52 s |
| The next turn of a conversation over 200K | 0.1 s | 0.1 s | 0.1 s |
| Slots per card | 2, sharing 524K tokens | 4, not tested full | 4, not tested full |
| Peak memory per card | **25.1 GiB** | 30.3 GiB, full | 30.3 GiB, full |

These runs show that it works and how fast it is. They don't show that Swift is better than Qwen4: the scores differ by one task that ran up against the clock.

## Other coding agents
The first three rows and the two Qwen4 rows are on our mix. Same 8 tasks, two at a time on one card each. Harbor 0.28.0 with the agent installed inside the task container; these agents send no sampling settings, and replies were limited to 65,536 tokens.

| Agent | Passed | Tokens written | Input reused | Writing, per request |
|---|---|---|---|---|
| terminus-2 (above) | 8 of 8, 8 of 8 | 196K, 226K | about 70% | 153, 130 tok/s |
| [pi](https://github.com/badlogic/pi-mono) | 8 of 8 | 149K | 97% | 138 tok/s |
| mini-swe-agent | 8 of 8 | 130K | 98% | 147 tok/s |
| OpenHands SDK, publisher's script with our changes | 6 of 8 | 191K | 99% | 175 tok/s |
| Qwen Code, publisher's script with our changes | 6 of 7 | 200K | 94% | 110 tok/s |
| pi, on stock Qwen4 | 7 of 8 | see the Qwen4 page | | |
| mini-swe-agent, on stock Qwen4 | 8 of 8 | see the Qwen4 page | | |

On Swift, pi and mini-swe-agent both finished all eight in about 15 minutes, `cobol-modernization` with time to spare. On Qwen4, pi failed `sanitize-git-repo` (wrong answer, not the clock). One try each.

Every agent connected and finished tasks. OpenHands failed `regex-log` and `overfull-hbox`, both wrong answers. Qwen Code ran out of time on `overfull-hbox`; its `regex-log` isn't counted because we stopped the run. The server settings differ between rows, so this doesn't show which agent is best.

The server listens on Docker's bridge address (`--host 172.17.0.1`) so agents inside the task containers can reach it without giving them the machine's own network.

## Long tasks: DeepSWE 1.1
**On our mix, not the publisher's script.** Real changes to real repos, graded by tests, on the two per-card servers, two tasks at a time per card. [DeepSWE 1.1](https://huggingface.co/datasets/datacurve/deep-swe) through Harbor 0.28.0 with [opencode](https://github.com/sst/opencode) v2 (window set to 262,144, replies to 65,536). Eight tasks drawn at random (seed 1222): `opa-template-string-reconstruction`, `kombu-virtual-queue-dead-lettering`, `oxvg-structural-selector-preservation`, `abs-stepped-slices`, `mnamer-daemon-watch-lifecycle`, `query-persist-restored-query-state`, `sqlite-utils-safe-import-checkpoints`, `helm-unified-manifest-stream`. Ran here 2026-12-22:

| | Swift | Stock Qwen4 |
|---|---|---|
| Passed | **7 of 8** | 6 of 7 |
| Failed | `abs-stepped-slices` | `kombu-virtual-queue-dead-lettering` |
| Not counted | none | `oxvg`: the agent didn't install in time |
| Tokens written, the 7 tasks both ran | **658K** | 1,145K |
| Agent time, the 6 of those run under the same load | **113 min** | 183 min |
| Largest input in a task | 93K to 223K tokens | 144K to 223K tokens |
| Input reused from the cache | 98% | 98% |
| Writing, per request, two busy per card | 125 tok/s | 116 tok/s |

On these seven tasks Swift wrote 43% less than Qwen4 and took about 40% less time. One try each, and not yet repeated on the publisher's script. Swift's `helm` run was redone alone on a card, after a clash while building a test image stopped the first one.

The server has to listen where the task containers can reach it (`--host` on Docker's bridge address) and Harbor needs `--allow-agent-host` for it, because these tasks have no network. Harbor also needs Docker's buildx for its network-control image.

## On the B-Line engine
[`derikn/Swift-Qwen4-35B-A3B-B-Line-int4`](https://huggingface.co/derikn/Swift-Qwen4-35B-A3B-B-Line-int4) `d0bedbfd`, a pack published by a two-B70 owner, on [B-Line](https://github.com/nxtlvlyt/b-line) `1f22c08` built with compute-runtime 26.44. The pack's one-card command, once per card:

```bash
CARD=0 MODEL=~/models/swift-qwen4-w4 DRAFTER=~/models-src/Qwen4-35B-A3B-Dflash2 scripts/b70/serve-1card.sh
```

Changes: `XEN_PLE_RESIDENT=0` (two servers don't fit in 30 GB with the lookup table in memory), `XEN_CONTEXT=262144`, `XEN_PREFIX_CACHE_GIB=4`. Ran here 2026-12-22:
- **Terminal-Bench 2.0** with terminus-2: 7 of 8. `cobol-modernization` ran out of time.
- **Writing:** 212 tok/s per request, against 130 to 153 on xe-serve. One run.
- **A new long prompt:** 178K to 245K tokens in 35 to 50 s, about the same.
- **Memory:** 16 slots of 256K sharing a pool of 1,048,576 tokens per card. System memory never dropped below 9 GiB free.
- **Over the window:** a request whose input plus reply limit passes 262,144 tokens is refused with HTTP 400. A 246K prompt with a 16K reply limit was refused.

It writes faster than the xe-serve copy. One run each, so that says nothing about quality.

## What's missing
- A run of the publisher's script with nothing changed, on the current engine.
- A second B-Line run.
- Long tasks on the publisher's script.

## History
- 2026-12-22: first run. 8 of 8 tasks, no GPU faults.
- 2026-12-22: second run of both. Same scores; the speed difference seen in the first run did not repeat.
- 2026-12-22: pi and mini-swe-agent, 8 of 8 each, no GPU faults.
- 2026-12-22: B-Line pack, 7 of 8, no GPU faults.
- 2026-12-22: DeepSWE 1.1, 7 of 8 against stock Qwen4's 6 of 7, contexts to 223K, no GPU faults.
- 2026-12-22: OpenHands SDK 6 of 8 and Qwen Code 6 of 7, on the publisher's script with our changes, no GPU faults.
- 2026-12-22: ran the publisher's script with the changes listed at the top, 8 of 8. Now the main command: less memory, and published for this model on this card.
- 2026-12-22: corrected this page. It had said 8 of 8 on every run, which the OpenHands, Qwen Code and B-Line runs contradict, and it hadn't said which results came from our own mix.
