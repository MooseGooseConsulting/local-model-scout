# Qwen4-35B-A3B on 2x Arc Pro B70

**Status:** working
**Date:** 2026-12-22

## Checkpoint
- `turboderp/Qwen4-35B-A3B-exl3`, branch `4.17bpw_h5_ng8`, revision `daa9b5fc34816312ed38e4e3602c59fc47a597d7`. 17.2 GiB without the bundled n-gram shard. Newest seen 2026-12-22: the same.
- `SergiioB/Qwen4-35B-A3B-PLE`, branch `main`, revision `7bccf9854a0c670cd7e57d70567c0c19d7538c52`, file `ngram_int8_row128.bin`. 19.4 GiB, read from disk while serving. Newest seen 2026-12-22: the same.

## Pieces
- Engine: `SergiioB/xe-serve`, branch `main`, commit `98d8694d249a0f0f5cc8a112a5e3aff8d7e440b6` (2026-12-14). Native Level Zero server for Intel Xe2 cards; loads EXL3 weights directly and splits one model across both cards. Newest seen 2026-12-22: `9982f33f38`, 462 commits later. Newest release: v0.18.0. Neither has been tried here.
- No patches. Its own Dockerfile, unchanged.

## Build
Needs Docker, the `xe` kernel driver, and about 40 GB of disk for weights. The build compiles the GPU kernels, which took about 12 minutes on an 8-core desktop CPU.

```bash
git clone https://github.com/SergiioB/xe-serve && cd xe-serve
git checkout 98d8694d249a0f0f5cc8a112a5e3aff8d7e440b6
docker build --build-arg XE_SERVE_VERSION=98d8694 -t xe-serve:98d8694 .

hf download turboderp/Qwen4-35B-A3B-exl3 --revision daa9b5fc34816312ed38e4e3602c59fc47a597d7 \
  --exclude ngram_embedding.safetensors --local-dir "$MODELS/qwen4-exl3-4.17"
hf download SergiioB/Qwen4-35B-A3B-PLE --revision 7bccf9854a0c670cd7e57d70567c0c19d7538c52 \
  --include ngram_int8_row128.bin --local-dir "$MODELS/qwen4-ple"
```

## Serve
Uses both cards. Stop anything else on them first.

```bash
docker run --rm --name qwen4 --network host --device /dev/dri \
  --user "$(id -u):$(id -g)" \
  --group-add "$(getent group render | cut -d: -f3)" --group-add "$(getent group video | cut -d: -f3)" \
  --ulimit memlock=-1 -e HOME=/tmp \
  -v "$MODELS/qwen4-exl3-4.17:/model:ro" -v "$MODELS/qwen4-ple:/ple:ro" \
  xe-serve:98d8694 serve --model /model \
  --ngram-table /ple/ngram_int8_row128.bin --ngram-residency nvme \
  --tp 2 --tp-collective-dtype int8 --kv-quant int8 \
  --max-seq 262144 --max-concurrent 8 \
  --host 127.0.0.1 --port 18990 --served-model-name qwen4-exl3-4.17 --no-update-check
```

Ready when `curl http://127.0.0.1:18990/health` succeeds, about 25 seconds. The log should say `Unified paged KV pool ready: 8 slots` once per card.

## Check it
Send this to `/v1/chat/completions` with no token limit: *What is the sum of all integers from 1 to 250 that are divisible by 3 or 5? End with the number.*

Good: ends with **14793**, `finish_reason` is `stop`, roughly 150 tok/s.

## Harness
Terminal-Bench 2.0 through Harbor 0.28.0, 8 tasks. Also four small graded coding tasks at once, and four different 253K-token prompts at once with facts to find in each; those two came from an in-house script.

## What we ran
- **2026-12-22:** started from xe-serve's own image. Ready in 24 s, right answer, 157 tok/s, no GPU faults.
- **2026-12-15:** Terminal-Bench 7 of 8. Coding tasks 4 of 4. Long prompts 4 of 4. With four requests at once, 82 to 95 tok/s each on the coding and terminal tasks. Results are in the team's results database as `b70-shootout-C3-20261215T065922Z`.
- **2026-12-15:** memory is reserved for 8 sessions of 262,144 tokens, 24.6 and 23.8 of 31.25 GiB. Only 4 have ever been filled at once.

## Problems and fixes
- **Splitting across two cards changes the output slightly.** Against one card, the top word matches 95% of the time (KL 0.0287). It is repeatable, and it did not show up as failures in the tasks above. Turning off the int8 options did not remove it.
- **No direct card-to-card transfer on this machine.** The engine falls back to host memory on its own and says `non-P2P` in the log. That's expected.
- **DFlash drafting can't be used** with more than one session when split across cards. Leave it off.
- **A newer GPU runtime made no difference.** An image rebuilt on compute-runtime 26.44 gave byte-identical output to Ubuntu's 26.05, so use the plain Dockerfile.

## Why this model
Good at long tool-using work for its size: about 3B of its 35B parameters are active per token, with a 1M-token context.
- Bendyline, independent, 43 tasks x 3, 2026-12-04 to 12-09: 124 of 129, against 127 for Qwen3.8-27B, in well under half the time. https://bendyline.com/posts/mediummodelsdecember.html
- Artificial Analysis Intelligence Index v5.0.2: 25, read 2026-12-12. https://isdept.ai/insights/open-weight-models/

## Other routes
- **B-Line INT4 on one card:** also works, 4 sessions of 256K, and about twice as fast per request (163 to 214 tok/s). Better when 4 sessions are enough; this recipe is for 8.
- **B-Line INT8 across both cards:** closer to the original model by its author's numbers. Started once, never finished testing.
- **XeBit 8.6 on xe-serve:** weights downloaded, never run.
- **Newer xe-serve:** v0.18.0 is out and may be faster. Try it next.
- **B-Line v1.4.2** (`bded62d2f6`, 2026-12-21): newer than the trial on this page. Its author measured 16 users and a 1M-token prompt on two B70s.
- **CrocInfer** (`NoobBandi/CrocInfer`): two cards but one request at a time, so it doesn't meet the two-session need.

## History
- 2026-12-22: written from the 2026-12-15 trial. Checked upstream: engine moved a lot, both checkpoints unchanged.
- 2026-12-21: searched again for engines. xe-serve's newest release is v0.18.0 (`34e833078f`), `main` at `9982f33f38`. Both checkpoints unchanged. Nothing run; the recipe stays on `98d8694`.
