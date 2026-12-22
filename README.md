# Local model scout

New models come out every week. Whether one runs well on your hardware depends on engines, forks, patches and converted weights that change just as often. This is a skill that lets an agent work that out, and a set of recipes so the next agent doesn't start over.

Give it a machine. It looks at what's been tried there, finds newer models and the engines that serve them, and writes a recipe: which weights, which pieces from which repos, how to build it, how to serve it, what was run, and what broke.

## What to try first, by machine
As of 2026-12-22, for coding agents with two or more sessions of 256K tokens. Each page has the full side-by-side. Speeds are the authors' own unless it says otherwise.

| Machine | Run | Weight quant | Drafter | Engine | KV quant | Full 256K sessions | Memory | Writes | Status |
|---|---|---|---|---|---|---|---|---|---|
| [4x RTX PRO 6000](recipes/4x-rtx-pro-6000-blackwell/README.md) | DeepSeek V4.1 Flash, 763B | maker's 4/8-bit | DSpark | vLLM-Moet | 4-bit | 8 (room for 24) | 89.9 of 95.6 GiB per card, 253 GiB RAM | 859 tok/s | untested |
| [RTX 5090](recipes/rtx-5090/README.md) | Muse Glimmer 1.5 30B | NVFP4 | DFlash-2 | vLLM, patched | 4-bit | 4 | 30.1 of 31.8 GiB | 256 to 296 tok/s on code | untested |
| [RTX 3090](recipes/1x-rtx-3090/README.md) | Qwen4-35B-A3B | NVFP4 and int8 | MTP | HyperQwen | FP8, in system RAM | 2 | 23.0 of 24 GiB | 234 tok/s after 300K | untested |
| [Strix Halo, 64 GB](recipes/strix-halo-64gb/README.md) | Swift Qwen4-35B-A3B | Q4_K_XL | MTP | Gufo | 16-bit | 2 | up to 58 of 64 GB as published | 34.5 tok/s each, four busy | untested |
| [2x Arc Pro B70](recipes/2x-arc-pro-b70/README.md) | Swift Qwen4-35B-A3B | EXL3 4.17-bit | DFlash-2 | xe-serve, one server per card | 8-bit | about 4 per card (worked out) | 30.3 of 30.3 GiB per card | 130 to 153 tok/s, two busy per card | **ran here:** 8 of 8 terminal tasks, twice |
| | Mistral 5 Nano 95B | 4-bit and 8-bit | DBlaze V2 | B-Line v1.4.4, one server on both cards | 4-bit | 4 slots; two over 200K ran at once | 30.7 GiB per card, nearly full | 113 tok/s, two busy; 19 with four long tasks | **ran here:** 6 of 7 terminal tasks, 2 of 4 long ones |

## Use it

**Claude Code**
```
claude plugin marketplace add MooseGooseConsulting/local-model-scout
claude plugin install local-model-scout@local-model-scout
```
Then ask: *"Run a search pass for my two Arc B70s"*, or *"What's the best way to serve Qwen4 on this machine?"*

**Codex and others:** clone the repo and start the agent inside it. The skill is linked at `.agents/skills/`.

Search works best with [Exa](https://exa.ai) connected. Without it, the agent uses its own web search.

## Add a recipe

Send a pull request with one file per model, in a folder named for the hardware. Failed attempts are welcome, since they save someone else the evening. Leave out hostnames, addresses and keys.

MIT licensed.
