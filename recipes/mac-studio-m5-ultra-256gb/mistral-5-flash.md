# Mistral 5 Flash on a 256 GB Mac Studio (M5 Ultra)

**Status:** in use here since 2026-12-22, on trial
**Last changed:** 2026-12-23
**Launch script:** [Sushi's README](https://github.com/beamivalice/sushi#readme), for Sushi 1.11.2, 2026-12-21, by the engine's author. The [weights](https://huggingface.co/beamster/NemoChonk-Flash-422B-A24B-Preview-Sushi) are the ones it recommends for a 256 GB Mac.
**In one line:** NemoChonk-Flash-422B, 4-bit experts, on Sushi 1.11.2, 8-bit KV, four requests at a time with 262K of context, wrote 67 to 71 tok/s here with one request

## Run it
As published:
```bash
sushi pull nemochonk-flash
sushi serve --model <pack> --host 0.0.0.0 --api-key-env SUSHI_KEY
```
What runs here, without the parts that are only about our network:
```bash
sudo sysctl iogpu.wired_limit_mb=229376

sushi serve --model ~/models/NemoChonk-Flash-422B-A24B-Preview-Sushi \
  --ctx-size 262144 --max-concurrent 4 --max-tokens 65536 --timeout 1800 --no-vision \
  --kv-quant 8 --prefix-cache-disk 64GB --prefix-cache-mem off \
  --wired on --idle-evict-secs 300 --no-update-check
```

**What we changed, and why:**
- **Four requests at a time, 262K of context:** the default is one request with 1M. This is for several agents at once. Four full sessions haven't been tested.
- **8-bit KV, written out:** it's already the default.
- **Images off:** saves memory.
- **Saved sessions on SSD, none in RAM:** leaves the memory for the model.
- **Unloads after 5 idle minutes:** other jobs need the memory. The next request waits about 25 seconds.

## Precision
| | Sushi (in use) | oMLX (fallback) |
|---|---|---|
| Experts, over 90% of the model | MXFP4, the maker's own 4-bit | MXFP4 |
| Rest of the model | about 6-bit | mostly 8-bit |
| Input and output layers | 8-bit | 8-bit |
| KV | 8-bit | 16-bit |
| Size on disk | 180 GiB | 226 GiB |

Sushi's author calls its copy practically lossless: it picks the same next token as the original 98% of the time. That's the author's own test.

## Measured here
2026-12-22, one short run each, one request at a time. The answers weren't checked.

| | Sushi 1.11.2 | oMLX 0.8.8 |
|---|---|---|
| Writing, prompts of 14K to 86K | 67 to 71 tok/s | 52 to 53 tok/s |
| First token at 14K | 7.0 s | 7.9 s |
| First token at 48K | 24.1 s | 26.8 s |
| First token at 86K | 45.0 s | 49.5 s |
| Peak memory, whole Mac | 211 GB | 225 GB |

Not like for like: Sushi's KV and some of its weights are smaller, so part of its lead may come from that.

## The fallback
oMLX 0.8.8 with [`mlx-community/NemoChonk-Flash-422B-A24B-Preview-oQ4e-mtp`](https://huggingface.co/mlx-community/NemoChonk-Flash-422B-A24B-Preview-oQ4e-mtp), already on the machine. Drafting up to 3 tokens, 262K context, temperature 1.0, top-p 1.0, min-p 0.005.
```bash
sudo sysctl iogpu.wired_limit_mb=249036
omlx serve --model-dir ~/models --memory-guard aggressive --max-concurrent-requests 4 \
  --paged-ssd-cache-max-size 100GB --hot-cache-max-size 0
```

## Good to know
- Thinking can't be turned off. Sushi takes `low`, `high` or `max`, and refuses `none`.
- License: Mistral 5 Ecosystem Open-Weight License. [One guide's reading](https://llmcheck.net/blog/mistral-5-nano-flash-mac/): companies above US$1B in revenue and anyone selling it as a hosted service need a separate license.
