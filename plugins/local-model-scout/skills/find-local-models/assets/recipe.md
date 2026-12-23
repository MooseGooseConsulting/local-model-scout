# <Model> on <machine>

**Status:** lead | not run yet | works | works, falls short | failed
**In one line:** <checkpoint> on <engine>, <weight quant>, <KV quant>, <who it can serve>, <memory>, <speed>
**Launch script:** <link to the published command or script>, <date it was published>, <who by>, <their hardware>
**We changed:** <each change and why, or nothing>

<Give every value a label or a link. "Not published" is an answer. The rows suit a language model. Delete what doesn't apply and add what this job needs. If the setup uses several models, repeat the first table for each, and say how they connect.>

## What it is
| | Value | From |
|---|---|---|
| Checkpoint | <repo and revision> | |
| Format | <quantization, bits, who made it, download size> | |
| Helper model for speed | <repo and revision, type, how far ahead it guesses, or none> | |
| Other files | <vision, audio, tables, chat template> | |
| Engine | <repo and commit, or image and digest> | |
| Patches | <what each one does, or none> | |
| Needs | <driver, system, tools> | |
| Licenses | | |
| Newest version seen | <version and date> | |

## Settings
| | Value | Flag | From |
|---|---|---|---|
| Longest input | | | |
| Users at once | <the limit, and how many fit at full length> | | |
| KV format and size | | | |
| Reusing earlier input | <off, or where it's kept and how much> | | |
| Split across cards, or kept off the card | | | |
| Sampling | | | |
| Every other flag | <what it does> | | |

## Memory
| | Card | System | From |
|---|---|---|---|
| Weights and helpers | | | |
| KV | | | |
| Everything else | | | |
| **Total, out of what's usable** | | | |

## Commands
<Install, start, check it's ready, stop. The author's, word for word, with a link. If a script hides the real command, show that too.>

<If the command you ran differs, put it here too. The changes and reasons go at the top.>

## Results
| | Author | Here |
|---|---|---|
| Hardware and power limit | | |
| Test, version and score | | |
| Reading input, at the lengths this job uses | | |
| Next turn in a long conversation | | |
| Writing, one user | | |
| Writing, as many users as this job has | | |
| Peak memory | | |

<What the test covered, what failed and why. Any setting the startup log shows was ignored or switched off. The exact test command, and where the raw output is kept.>

## Problems and fixes

## What's missing

## History
<Dated lines. Add, don't rewrite.>
