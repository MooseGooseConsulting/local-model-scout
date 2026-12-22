# <Model> on <hardware>

**Status:** lead | untested | working | failed
**Last changed:** <date>
**In one line:** <checkpoint> on <engine>, <N> sessions of <N>K, <KV quant>, <drafter>, <N> of <N> GB, <N> tok/s

<Fill in every row. Say where each value came from: a link, "we measured", or "we calculated" with the sum. If you looked and it isn't published, write "not published". If the engine decides, write "engine default" and what the default is.>

## Model
| | Value | From |
|---|---|---|
| Checkpoint | <repo and exact revision> | |
| Size and shape | <parameters, active parameters, dense or MoE> | |
| Weight format | <quant, bits, who made it> | |
| Download size | | |
| Drafter | <repo and revision, or built in, or none> | |
| Drafter type and length | <MTP, DFlash, ...; tokens drafted> | |
| Other files | <vision, embedding tables, chat template> | |
| License | | |

## Engine
| | Value | From |
|---|---|---|
| Engine and version | <repo, exact commit or image digest, date> | |
| Patches | <what each adds, or none> | |
| Driver and system needs | | |
| Newest version seen | <version, date, what changed> | |

## Settings
| | Value | Flag | From |
|---|---|---|---|
| Context per session | | | |
| Sessions at once | <the limit, and how many full-length ones really fit> | | |
| KV quant | <per layer type if it differs; the drafter's too> | | |
| KV space | <GB, and tokens it holds> | | |
| Saved sessions | <prefix cache on or off; kept in VRAM, RAM or SSD; how much> | | |
| Prompt chunk size | | | |
| Split across cards | <how, or one card> | | |
| Moved off the card | <what sits in RAM or SSD, or nothing> | | |
| Vision | | | |
| Tool and reasoning parsers | | | |
| Sampling | <temperature, top-p, top-k, reasoning effort> | | |
| Every other flag and variable | <each one, and what it does> | | |

## Memory
| | Per card | From |
|---|---|---|
| Weights | | |
| Drafter | | |
| KV | | |
| Everything else | | |
| **Total expected** | **<N> of <N> GB** | |
| Total we measured | | |
| System RAM | | |
| Disk | | |

## Commands
<Install, start, check it's ready, stop. The author's own, word for word, with a link to the line. If a script hides the real command, put the full command it runs here too.>

**We changed:** <what and why, or nothing>

## Speed
| | Author | Ours |
|---|---|---|
| Hardware and power limit | | |
| Reading a new prompt: 4K, 32K, 128K, 256K | <tok/s and seconds> | |
| Writing, one session | <tok/s; what kind of text, what sampling> | |
| Writing, all sessions busy | <each and total> | |
| Coming back to a saved session | <seconds> | |
| Start-up | | |

## Harness
| | Value |
|---|---|
| Coding agent it runs with | <name, version, settings that matter> |
| Test harness | <public one: name, version, tasks, how many at once> |
| Command | |
| Result | <score, time, failures and why> |
| Long-context check | |
| The author's own tests | |

## What's missing
<What isn't known yet and how to find out.>

## Problems and fixes

## Why this one
<Benchmarks with who ran them, date and link. Then one line for each other route: why not, and what would change that.>

## History
<Dated lines, only ever added to.>
