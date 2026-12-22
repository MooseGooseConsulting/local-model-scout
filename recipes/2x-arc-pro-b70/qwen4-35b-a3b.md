# Qwen4-35B-A3B on 2x Arc Pro B70

**Status:** working
**Date:** 2026-12-22

## Checkpoint
- `turboderp/Qwen4-35B-A3B-exl3`, branch `4.17bpw_h5_ng8`, revision `daa9b5fc34816312ed38e4e3602c59fc47a597d7`. 17.2 GiB without the bundled n-gram shard. Newest seen 2026-12-22: the same.
- `SergiioB/Qwen4-35B-A3B-PLE`, branch `main`, revision `7bccf9854a0c670cd7e57d70567c0c19d7538c52`, file `ngram_int8_row128.bin`. 19.4 GiB, read from disk while serving. Newest seen 2026-12-22: the same.
- Drafter: `RadixArk/Qwen4-35B-A3B-Dflash2`, revision `162f0a55c9d0649a91eaf7d4514df15f6c5c95c8`. 0.8 GB. It guesses ahead so the main model can check several words at once.

## Pieces
- Engine: `SergiioB/xe-serve`, release `v0.18.0` (`34e833078f`, 2026-12-20). Native server for these cards; loads EXL3 weights directly and splits one model across both. Published image: `ghcr.io/sergiiob/xe-serve@sha256:472c2b59bafd36fada6afb4c3f674bb00265adc7031ccd06875957eba393d7a0`.
- No patches.

## Build
Nothing to build. Download about 40 GB:

```bash
docker pull ghcr.io/sergiiob/xe-serve:v0.18.0

hf download turboderp/Qwen4-35B-A3B-exl3 --revision daa9b5fc34816312ed38e4e3602c59fc47a597d7 \
  --exclude ngram_embedding.safetensors --local-dir "$MODELS/qwen4-exl3-4.17"
hf download SergiioB/Qwen4-35B-A3B-PLE --revision 7bccf9854a0c670cd7e57d70567c0c19d7538c52 \
  --include ngram_int8_row128.bin --local-dir "$MODELS/qwen4-ple"
hf download RadixArk/Qwen4-35B-A3B-Dflash2 --revision 162f0a55c9d0649a91eaf7d4514df15f6c5c95c8 \
  --local-dir "$MODELS/qwen4-dflash2"
```

## Serve
Run `xe-serve doctor --model <folder>` first. It checks the machine and prints the command to use. On this machine, v0.18.0 printed:

```bash
xe-serve serve --model <model-dir> --tp 2 --tp-collective-dtype int8 --max-concurrent 4 --mtp-k 3 --max-seq 1048576
```

**Don't run it with this checkpoint.** `--mtp-k 3` does nothing here: v0.18.0 can't use the drafter packed inside these weights, switches drafting off at startup and carries on. The log says `Auto-disabled embedded EXL3 MTP weights`. It needs `--mtp-weights` with `qwen4_mtp_1207_xebit4.safetensors` from `SergiioB/Qwen4-35B-A3B-PLE`. The lookup table also filled system memory on this 30 GB machine, so nothing was kept between turns.

The [README](https://github.com/SergiioB/xe-serve/blob/v0.18.0/README.md) has two commands that suit these cards, and both name a drafter that works. The one for two B70s serves one request at a time unless told otherwise. The one for a single B70 serves four at 256K each:

```bash
# 1x Arc Pro B65 / B65 Super / B70 (32 GB VRAM) — low-latency coding
xe-serve serve --model ~/models/Qwen4-35B-A3B-exl3-4.17 --ngram-table $PLE/ngram_int8_row128.bin \
  --dflash --dflash-k 7 --max-concurrent 4 --kv-quant int8 --max-seq 262144 --prefill-layer-slice 2 --prefix-cache --port 8000
```

Our own mix:

Uses both cards. Stop anything else on them first. `$CACHE` is an empty folder on a fast SSD with 100 GB free, owned by you.

```bash
docker run --rm --name qwen4 --network host --device /dev/dri \
  --user "$(id -u):$(id -g)" \
  --group-add "$(getent group render | cut -d: -f3)" --group-add "$(getent group video | cut -d: -f3)" \
  --ulimit memlock=-1 -e HOME=/tmp \
  -v "$MODELS/qwen4-exl3-4.17:/model:ro" -v "$MODELS/qwen4-ple:/ple:ro" \
  -v "$MODELS/qwen4-dflash2:/dflash:ro" -v "$CACHE:/cache" \
  ghcr.io/sergiiob/xe-serve:v0.18.0 serve --model /model \
  --ngram-table /ple/ngram_int8_row128.bin --ngram-residency nvme \
  --tp 2 --tp-collective-dtype int8 --kv-quant int8 \
  --dflash /dflash --dflash-k 7 --max-seq 262144 --max-concurrent 8 \
  --prefix-cache --prefix-cache-nvme-dir /cache --prefix-cache-nvme-gb 100 \
  --host 127.0.0.1 --port 18990 --served-model-name qwen4-exl3-4.17 --no-update-check
```

Ready when `curl http://127.0.0.1:18990/health` succeeds, about 30 seconds. The two-card settings and the drafting are the author's. Eight sessions, and saving them to SSD, are our additions.

## Check it
Send this to `/v1/chat/completions` with no token limit: *What is the sum of all integers from 1 to 250 that are divisible by 3 or 5? End with the number.* Good: ends with **14793**, `finish_reason` is `stop`. This only shows that it's up.

## How it does
- **Coming back to a full session** (235K tokens): 3 to 7 seconds, over 16 tries.
- **Full sessions it can do that for:** all 8.
- **Speed per agent:** 131 tok/s with four busy. Not checked with eight.
- **Answers right with full windows:** not checked on this setup. The older one found every fact in four 253K-token prompts.
- **Reading a long new prompt:** 47 to 52 seconds for 235K tokens.

## Harness
Terminal-Bench 2.0 through Harbor 0.28.0, 8 tasks, 4 at a time.

## What we ran
- **2026-12-22, the README's one-B70 command, a server on each card:** running now. One change, `--ngram-residency nvme`, because the table and the cache for earlier turns don't both fit in 30 GB of system memory.
- **2026-12-22, the command `doctor` prints:** not a fair test. Drafting was off and no input was reused (0 tokens drafted, 0 of 1,477,251 input tokens from cache). Terminal-Bench 4 of 8 in 23 minutes, 83 tok/s per request with four busy, no GPU faults. `cobol-modernization`, `overfull-hbox` and `sanitize-git-repo` ran out of time, and `openssl-selfsigned-cert` was wrong. One try each.
- **2026-12-22, this setup:** Terminal-Bench 7 of 8 in 15 minutes, no GPU faults. `cobol-modernization` ran out of time. Filled all 8 sessions and went back to each twice. The filler was random text, so it tests memory, not understanding.
- **2026-12-22, old setup:** filled all 8 sessions. The first one gone back to had been forgotten and took 44 s to re-read, so we stopped.
- **2026-12-15, old setup** (commit `98d8694d24`, no drafting, sessions kept in system memory): Terminal-Bench 7 of 8 in 19 minutes, 95 tok/s per request with four busy. Coding tasks 4 of 4, long prompts 4 of 4, both from an in-house script.

## Problems and fixes
- **Sessions were forgotten between turns.** By default the engine keeps saved sessions in up to 4 GB of system memory, and one full session takes about 3 GB. Saving them to SSD fixed it. Filling all eight wrote about 49 GB; the 16 short follow-ups added a few more.
- **Splitting across two cards changes the output slightly.** Against one card, the top word matches 95% of the time (KL 0.0287). It is repeatable, and it did not show up as failures in the tasks above. Turning off the int8 options did not remove it.
- **No direct card-to-card transfer on this machine.** The engine falls back to host memory on its own and says `non-P2P` in the log. That's expected.
- **Drafting used to be refused** with more than one session when split across cards. Fixed upstream in v0.17.0.
- **A newer GPU runtime made no difference.** An image rebuilt on compute-runtime 26.44 gave byte-identical output to Ubuntu's 26.05, so the published image is fine. That was tested on the older version.

## Why this model
Good at long tool-using work for its size: about 3B of its 35B parameters are active per token, with a 1M-token context.
- Bendyline, independent, 43 tasks x 3, 2026-12-04 to 12-09: 124 of 129, against 127 for Qwen3.8-27B, in well under half the time. https://bendyline.com/posts/mediummodelsdecember.html
- Artificial Analysis Intelligence Index v5.0.2: 25, read 2026-12-12. https://isdept.ai/insights/open-weight-models/

## Try next
A separate copy on each card, four sessions each. The author's example for several sessions is a one-card setup like that, and it hasn't been compared with this one.

## Other routes
- **B-Line INT4 on one card:** also works, 4 sessions of 256K, and about twice as fast per request (163 to 214 tok/s). Compare again now that this one has drafting.
- **B-Line INT8 across both cards:** closer to the original model by its author's numbers. Started once, never finished testing.
- **XeBit 8.6 on xe-serve:** weights downloaded, never run.
- **B-Line v1.4.2** (`bded62d2f6`, 2026-12-21): newer than the trial on this page. Its author measured 16 users and a 1M-token prompt on two B70s.
- **CrocInfer** (`NoobBandi/CrocInfer`): two cards but one request at a time, so it doesn't meet the two-session need.

## History
- 2026-12-22: written from the 2026-12-15 trial. Checked upstream: engine moved a lot, both checkpoints unchanged.
- 2026-12-21: searched again for engines. xe-serve's newest release is v0.18.0 (`34e833078f`), `main` at `9982f33f38`. Both checkpoints unchanged. Nothing run; the recipe stays on `98d8694`.
- 2026-12-22: moved to v0.18.0 with drafting and sessions saved to SSD. 38% faster per request, and full sessions now survive between turns.
- 2026-12-22: corrected the entry for the `doctor` command. It had said the difference was a different drafter. There was no drafter running.
