---
name: find-local-models
description: "Finds which open model to run on hardware someone owns, and the setup somebody already proved there, then runs it, tests it on the real job and records it. Use for questions like \"what should I run on this GPU, Mac or server\", \"will this model run here\", \"what's the fastest way to run X on my card\", \"is there anything better than what I'm running now\", \"scout models for this machine\", \"run this recipe\" or \"are my recipes out of date\". Covers any kind of local model: language, code, vision, speech, embeddings. Not for choosing a hosted API model, for training or fine-tuning, or for writing an inference engine."
---

# Find local models

Somebody has usually worked out how to run a good model on hardware like this already. Find their setup, run it the way they wrote it, test it on the real job, and record what happened so the next search starts further ahead.

**You're finished when something has run on the machine and been tested, or you've said what stopped it.** Until then, everything you've found is a lead.

## Where to start

| You were asked | Start at |
|---|---|
| What should this machine run? Is there anything better now? | Step 1 |
| Will this model run here? What's the best way to run it? | Step 1, then skip to step 4 |
| Run this recipe | Step 6 |
| Are the recipes still current? | [keep-current.md](references/keep-current.md) |

## The steps

Open each file when you get there. Go in order, because each step uses what the last one found.

| | Question | You leave with |
|---|---|---|
| 1. [The job](references/1-the-job.md) | What is this machine, what's it for, and how will you judge a model on it? | A list of needs, and a test |
| 2. [New models](references/2-new-models.md) | What's come out? | A dated list |
| 3. [Judge them](references/3-judge-models.md) | Which are good at this job? | Up to three |
| 4. [Find recipes](references/4-find-recipes.md) | Who already runs these on this hardware? | Repos you've read |
| 5. [Compare](references/5-compare.md) | Which one meets the needs? | One table, and one to try first |
| 6. [Run it](references/6-run-it.md) | Does it really work here? | A test result |
| 7. [Record it](references/7-record-it.md) | What does the next person need to know? | A recipe and an updated machine page |

**Ways back:** if nothing in step 5 meets the needs, go back to step 3 for the next model. If step 6 fails and you can't fix it, go back to step 5 for the next option. If you can't reach the machine, skip step 6 and say so at the top of what you hand over.

## All the way through

**Ask one thing per search.** A search for new models that fit this card, score well and have a fast engine finds none of them properly.

**Read it yourself.** A search result tells you a repo exists. The settings are usually in its launch scripts and config.

**Judge the whole setup.** Some jobs need several models in a row. Compare complete setups, since the best parts don't always make the best whole.

**Name exact things.** A checkpoint is a repo and a revision. An engine is a repo and a commit or image. "The 4-bit one" can't be run.

**Label every number:**

| Label | Meaning |
|---|---|
| ran here | You or a recorded run measured it on this machine |
| author, same hardware | Whoever published it says so |
| others, same hardware | Someone independent says so |
| other hardware | Measured, but not on this |
| worked out | Your own sum, shown |
| not published | You looked, and it isn't there |

Only "ran here" earns "run this". Anything else is "try this first".

**Run it as published.** The author has already tried the settings you're about to think of. Change something only when it won't start or can't meet a need, change as little as possible, and write down why.
