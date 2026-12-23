# Local model scout

New models come out every week. Whether one runs well on your hardware depends on engines, forks, patches and converted weights that change just as often. This is a skill that lets an agent work that out, and a set of recipes so the next agent doesn't start over.

Give it a machine. It looks at what's been tried there, finds newer models and the engines that serve them, and writes a recipe: which weights, which pieces from which repos, how to build it, how to serve it, what was run, and what broke.

## What to try first, by machine
As of 2026-12-23, for coding agents with two or more sessions of 256K tokens. Each page has the full side-by-side. Speeds are the authors' own unless it says otherwise.

| Machine | Run | Weight quant | Drafter | Engine | KV quant | Full 256K sessions | Memory | Writes | Status |
|---|---|---|---|---|---|---|---|---|---|
| [4x RTX PRO 6000](recipes/4x-rtx-pro-6000-blackwell/README.md) | DeepSeek V4.1 Flash, 763B | MXFP4 and FP8 | DSpark | Hyperflare | FP4 and FP8, the maker's own | limit 64, not tested full | cards full, lookup table in RAM | 567 tok/s alone, 220 each with 8, 149 each with 16 | **in use** |
| [RTX 5090](recipes/rtx-5090/README.md) | Muse Glimmer 1.5 30B | NVFP4 | DFlash-2 | vLLM, patched | 4-bit | 4 | 30.1 of 31.8 GiB | 256 to 296 tok/s on code | untested |
| [RTX 3090](recipes/1x-rtx-3090/README.md) | Qwen4-35B-A3B | NVFP4 and int8 | MTP | HyperQwen | FP8, in system RAM | 2 | 23.0 of 24 GiB | 234 tok/s after 300K | untested |
| [Strix Halo, 64 GB](recipes/strix-halo-64gb/README.md) | Swift Qwen4-35B-A3B | Q4_K_XL | MTP | Gufo | 16-bit | 2 | up to 58 of 64 GB as published | 34.5 tok/s each, four busy | untested |
| [2x Arc Pro B70](recipes/2x-arc-pro-b70/README.md) | Muse Glimmer 1.5 30B | Meta INT4 | DFlash-2 | xe-serve, one server per card | 4-bit | 1 per card | 19.5 of 30.3 GiB per card | 45 to 54 tok/s | **ran here** |
| | Mistral 5 Nano 95B | MXFP4 and Q8 | DBlaze V2 | B-Line, one server on both cards | 4-bit | 4 slots; two over 200K ran at once | 30.7 GiB per card, full | 113 tok/s, two busy; 19 with four long tasks | **ran here** |
| | Swift Qwen4-35B-A3B | EXL3 4.17-bit | DBlaze-FT | xe-serve, one server per card | 8-bit | 2 per card | 25.1 of 30.3 GiB per card | 149 tok/s | **ran here** |
| [Mac Studio, M5 Ultra, 256 GB](recipes/mac-studio-m5-ultra-256gb/README.md) | Mistral 5 Flash, 422B | MXFP4 and about 6-bit | MTP | Sushi | 8-bit | set for 4, not tested full | 211 GB peak, whole Mac | 67 to 71 tok/s, one request | **in use** |

"Ran here" means it works on this machine. Which model is better comes from published benchmarks, not from our test runs.

## Engines
[ENGINES.md](ENGINES.md) lists every engine we know of that is still being worked on, by hardware: a link, what it is, its stars and how active it is.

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
