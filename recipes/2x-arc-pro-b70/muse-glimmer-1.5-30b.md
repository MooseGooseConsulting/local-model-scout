# Muse Glimmer 1.5 30B on 2x Arc Pro B70

**Status:** works, slow to read long inputs
**In one line:** Meta's INT4 weights on xe-serve v0.18.0, one server per card, two 254K-token sessions at once, 19.5 GiB used per card, 45 to 54 tok/s per agent on terminal tasks, about 6 minutes to read a new 254K-token prompt, 1 second for the next turn.

**Launch script:** [xe-serve's Muse guide](https://github.com/SergiioB/xe-serve/blob/v0.18.0/skills/xe-serve-model-playbooks/meta/muse-glimmer-15.md), 2026-12-19, by the engine's author, for one Arc Pro B70. The [v0.19.0 guide](https://github.com/SergiioB/xe-serve/blob/v0.19.0/skills/xe-serve-model-playbooks/meta/muse-glimmer-15.md), 2026-12-22, gives the same command.
**We changed:** nothing in the settings. We ran it once on each card.

"Ran here" means measured on this machine on 2026-12-21 and 22. "Author" is the engine's author, on one B70 at 180 W unless it says otherwise.

## What it is
| | Value | From |
|---|---|---|
| Checkpoint | `meta-models/Muse-Glimmer-1.5-30B-INT4`, `a40eef960bfbb0afd41ced4ba1fc168f46d968bf` | ran here |
| Format | Meta's own 4-bit weights, trained at 4 bits (group 256) with 8-bit activations. 15 GB on disk | [model card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4) |
| Helper model for speed | `meta-models/Muse-Glimmer-1.5-30B-INT4-assistant`, `1966a87abdb368b106ae19d1382667ecf6d0b928`. DFlash-2, guesses 15 tokens ahead. 1.7 GB | ran here |
| Other files | Vision is inside the checkpoint and loads by default, 1.57 GiB. Images weren't tested | server log |
| Engine | `ghcr.io/sergiiob/xe-serve:v0.18.0`, `sha256:472c2b59bafd36fada6afb4c3f674bb00265adc7031ccd06875957eba393d7a0` (commit `34e833078f`) | ran here |
| Patches | none | |
| Needs | Linux `xe` driver (kernel 7.0 here) and Docker. The GPU runtime is in the image | ran here |
| Licenses | Weights, drafter and engine: Apache-2.0 | model cards, repo |
| Newest version seen | Engine v0.18.0 and both checkpoints, 2026-12-21. `main` has a fix v0.18.0 lacks, see Problems | |

## Settings
| | Value | Flag | From |
|---|---|---|---|
| Longest input | 262,144 tokens, input and answer together | `--max-seq 262144` | author's one-B70 command. 253,840 ran here |
| Users at once | 1 per server, so 2 with a server on each card | default | ran here |
| KV format and size | INT4 on the 13 layers that keep the whole input, 1.28 GiB in all | `--kv-quant int4` | server log |
| Reusing earlier input | On. Keeps one conversation per server, and up to 1 GB of restore points in system memory | `--prefix-cache` | server log |
| Split across cards | No. Each card holds a full copy | `--device 0`, `--device 1` | ours |
| Sampling | temperature 1.0, top-p 0.95, top-k 64 | sent with each request | model card |
| Thinking | `xhigh`, the default for this model | none | model card, engine source |
| Guessing ahead | 15 tokens | `--dflash-k 15` | author's one-B70 command. The [CLI page](https://github.com/SergiioB/xe-serve/blob/v0.18.0/docs/CLI-REFERENCE.md) recommends 11 for one card, which wasn't tried |

## Memory
| | Each card | System | From |
|---|---|---|---|
| Weights and drafter | 14.8 GiB | | server log |
| Vision | 1.6 GiB | | server log |
| KV | 1.3 GiB | | server log |
| Everything else | about 1.8 GiB at the longest inputs | | worked out |
| **Total, out of about 31 GiB** | **18.3 GiB at start, 19.5 GiB after 254K tokens** | about 6 GB at most for both servers and the test containers | ran here |

About 11 GiB per card is left over.

## Commands
Download, about 17 GB:

```bash
docker pull ghcr.io/sergiiob/xe-serve:v0.18.0
hf download meta-models/Muse-Glimmer-1.5-30B-INT4 --revision a40eef960bfbb0afd41ced4ba1fc168f46d968bf --local-dir "$MODELS/glimmer15-int4"
hf download meta-models/Muse-Glimmer-1.5-30B-INT4-assistant --revision 1966a87abdb368b106ae19d1382667ecf6d0b928 --local-dir "$MODELS/glimmer15-int4-draft"
```

Start one server on each card. Stop anything else on the cards first:

```bash
for d in 0 1; do
docker run -d --name glimmer-$d --network host --device /dev/dri \
  --user "$(id -u):$(id -g)" \
  --group-add "$(getent group render | cut -d: -f3)" --group-add "$(getent group video | cut -d: -f3)" \
  --cap-drop ALL --security-opt no-new-privileges --ulimit memlock=-1 -e HOME=/tmp \
  -v "$MODELS/glimmer15-int4:/model:ro" -v "$MODELS/glimmer15-int4-draft:/draft:ro" \
  ghcr.io/sergiiob/xe-serve:v0.18.0 serve --model /model --dflash /draft --dflash-k 15 \
  --kv-quant int4 --max-seq 262144 --prefix-cache --device $d \
  --host 127.0.0.1 --port 1810$d --served-model-name glimmer
done
```

Ready when `curl http://127.0.0.1:18100/health` and the same on `18101` both succeed, in under 40 seconds. Stop with `docker rm -f glimmer-0 glimmer-1`.

The author's command for one B70, word for word, from the [Muse playbook](https://github.com/SergiioB/xe-serve/blob/v0.18.0/skills/xe-serve-model-playbooks/meta/muse-glimmer-15.md) in v0.18.0:

```bash
xe-serve serve --model ~/models/Muse-Glimmer-1.5-30B-INT4 \
  --dflash ~/models/Muse-Glimmer-1.5-30B-INT4-assistant --dflash-k 15 \
  --kv-quant int4 --max-seq 262144 --prefix-cache --port 8000
```

**We changed:** nothing in the model settings. We ran it once per card, because `xe-serve doctor` recommends one server split over both cards (`--tp 2`) and that serves one request at a time. Give each agent its own server. Nothing here shares work between them.

## Results
| | Author | Here |
|---|---|---|
| Hardware and power limit | one B70, 180 W | two B70, 180 W each, PCIe 3.0 x8 |
| Terminal-Bench 2.0, 8 tasks | not published | 6 of 8, two at a time. Both misses ran out of time |
| Two inputs of 254K tokens at once | not published for one card | both facts right in both prompts |
| LongCodeQA 256K, 6 of its 65 questions | not published | 3 of 6, and 3 of 6 with the repo left out, so it shows nothing either way |
| Reading, no cache | 725 tok/s at 256K, 1,202 at 128K | 676 to 687 tok/s at 254K, 744 to 777 at 208K to 227K |
| Wait before the first word, no cache | | 370 to 376 s at 254K, 269 to 306 s at 208K to 227K |
| Next turn in a long conversation | 2.3 s after 1M tokens, [on a B65](https://github.com/SergiioB/xe-serve/issues/216) | 1.0 s, three times, at 212K to 229K |
| Writing, two agents busy | 59 to 137 tok/s below 64K, one user | 45 and 54 tok/s each, on the terminal tasks |
| Writing at 208K to 254K | 36 tok/s at 256K | 12 to 24 tok/s each |
| Peak memory | 19.2 GiB, with room for 1M tokens and no vision | 19.5 GiB per card |

**Writing is slower than the author's, and we don't know why.** Their published speeds used `--dflash-k 11` and their command says 15, which is what ran here, so the two aren't directly comparable. Each step takes as long as theirs: 72 to 78 ms on the terminal tasks (theirs is 74 ms at 32K) and about 250 ms at 227K (theirs is 234 ms at 256K). Their 32K and 256K tests got 8.5 tokens from each step. Our agents' thinking got 3 to 5.

**Long inputs.** Two prompts of 253,780 and 253,840 tokens ran at the same time, one per card. Each is Python's standard library with two questions, one about a line 15% of the way in and one 90% in. All four answers were right. Python's source is well known, so a model could know those lines already. Better proof is a made-up note 5% of the way in, which both answers' thinking quoted exactly. The token counts the server reported match the prompts, so nothing was cut.

**LongCodeQA** ([`Steefano/LCB`](https://huggingface.co/datasets/Steefano/LCB), `989d5eff75`, 256K set) asks multiple-choice questions about real repos. Six of the 65 ran before time was up, over three repos of 208K to 227K tokens. Scoring is the benchmark's own. It got 3 of 6. Asked the same six without the repo, it also got 3, so the score says nothing about long inputs. The questions come from GitHub issue threads, and some answers aren't in the files: one is about who updates Paramiko on Anaconda, and `conda` isn't in that prompt once. In the Flask miss, the model found the one relevant line, 53% of the way into 208K tokens, and answered from it. The key follows the issue thread instead. Don't use this test here again without that control.

**Terminal-Bench 2.0** ran through Harbor 0.28.0 with `terminus-2`, four tasks on each card, one at a time per card. Six passed: `fix-git`, `overfull-hbox`, `prove-plus-comm`, `regex-log`, `openssl-selfsigned-cert` and `log-summary-date-ranges`. `cobol-modernization` and `sanitize-git-repo` hit the task's 900 s limit with the work unfinished. These tasks stay under 55K tokens, so they say nothing about long inputs. About 89% of the input was reused between turns.

## Problems and fixes
- **The earlier "lost facts in long prompts" was wrong.** That check planted a note in the files telling the model to start its answer with a code, and failed any answer without it. In all four failures both real questions were answered correctly. The model's thinking quotes the note, calls it a prompt injection and refuses it. Of seven such prompts so far, it followed the note in two and refused it in five. Meta scored it on resisting exactly that (1.3% of attacks got through on Siren AgentDojo). Score the two questions and ignore the note.
- **Changing the end of a long prompt re-reads all of it.** A second question on the same 227K-token repo, sent as a new prompt, matched 227,270 tokens and still took 306 s. Adding a turn to the same conversation reuses it and starts answering in 1.0 s. Each server keeps one conversation, so an agent that changes server or shares one pays the full read again.
- **v0.18.0 has a small error in how it reads prompts** over about 700 tokens: the same prompt can give slightly different numbers each time ([#215](https://github.com/SergiioB/xe-serve/issues/215)). Fixed in `main` by [#249](https://github.com/SergiioB/xe-serve/pull/249) on 2026-12-21, after v0.18.0. v0.19.0 came out on 2026-12-22. Not run here yet.
- **Avoid for now:** Arcane v2.4, on a GGUF copy of these weights, timed out on a 254K prompt, and a card needed resetting afterwards. B-Line split over two B70s has an open report of GPU resets on kernel 7.0 ([#73](https://github.com/nxtlvlyt/b-line/issues/73)).

## What's missing
- Quality on long coding work. Nothing here graded a real coding task with a long input, and nothing late in a prompt was something the model couldn't have known already.
- The other 59 LongCodeQA questions.
- `--dflash-k 11`, which the author's own speeds used.
- xe-serve v0.19.0, which adds several agents per server for this model (`--max-concurrent`).
- More than one session per card. There's memory for it, but in v0.18.0 this engine only does that with EXL3 weights and the prefix cache off, and agents need that cache.
- Images.

## Why this model
- Artificial Analysis Intelligence Index v5.1: 31 (xhigh), read 2026-12-19. https://isdept.ai/insights/open-weight-models/
- Maker's own run: Terminal-Bench 4.1 34.9 (Artificial Analysis got 34.8) against 21.2 for Qwen4-35B-A3B. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B

## Other routes
- **Same engine split over both cards** (`--tp 2 --max-seq 1048576`, what `doctor` prints): one request at a time. Ran here on 2026-12-21: read 253K tokens at 1,043 tok/s and wrote at 32 tok/s, so one agent alone is quicker this way.
- **B-Line `1f22c08`** (`nxtlvlyt/b-line`), run here 2026-12-22 with the [Muse doc](https://github.com/nxtlvlyt/b-line/blob/1f22c08cc511cdcb94e56d068218390f777fedd3/docs/muse-gpu-preview.md)'s one-card command on each card at 256K (`nxtlvltech/Muse-Glimmer-1.5-30B-B-Line-W4-g32`, the QAT overlay and the DBlaze-P8 drafter). **The doc's command doesn't turn the drafter on in this build:** it passes the folder to `--drafter`, which is an on/off switch. Use `--drafter 1 --drafter-model <folder>`, and check the startup log says `DFlash-2 drafter`. Card 1 needs `ZE_AFFINITY_MASK=1`; `ONEAPI_DEVICE_SELECTOR=level_zero:1` fails. With the drafter on:
  - Terminal-Bench 2.0, two at a time per card: 5 of 8 (6 of 8 with the drafter off, and on xe-serve).
  - Writing: 80 tok/s per request (32 with the drafter off, 45 to 54 on xe-serve). The author measures 165 on one card.
  - A new 218K to 227K prompt: 210 to 215 s (xe-serve: 270 to 375 s). The next turn: 2 to 4 s.
- **vLLM XPU** ([`munikor/glimmer-b70-cookbook`](https://github.com/munikor/glimmer-b70-cookbook)): for Glimmer 1.0. Its author's 248K prompts crashed the card 3 times out of 3.
- **`shi3z/xemuseglimmer`:** Meta's own engine on SYCL, measured on one B60. No long-input check.
- **llama.cpp** (Vulkan, Q8 weights, split over both cards): on 2026-12-21 the first try lost a card (`device lost`) 51K tokens into a prompt. The second timed out on 253K.

## History
- 2026-12-21: first written, to record the failure. Nothing run.
- 2026-12-21: about to run `ghcr.io/sergiiob/xe-serve:v0.18.0` (`sha256:472c2b59bafd`), one server on each card, with
  `meta-models/Muse-Glimmer-1.5-30B-INT4` `a40eef960b` and `meta-models/Muse-Glimmer-1.5-30B-INT4-assistant` `1966a87abd`:
  `serve --model /model --dflash /draft --dflash-k 15 --kv-quant int4 --max-seq 262144 --prefix-cache --device 0` (and `--device 1`).
  Tests: LongCodeQA 256K, two prompts of about 253K tokens at once, then 8 Terminal-Bench 2.0 tasks.
- 2026-12-22: ran it. Two 254K-token prompts at once, 6 LongCodeQA questions with and without the repo, 8 Terminal-Bench 2.0 tasks, and two conversations grown past 212K tokens. No GPU faults. Status moved from failed to works, after reading the answers behind the old failure.
- 2026-12-22: corrected the note on writing speed. It had ruled out the machine as the cause, but the author's figures used a different drafter setting.
