# Mistral 5 Flash on a 256 GB Mac Studio (M5 Ultra)

**Status:** untested
**Last changed:** 2026-12-23
**Launch script:** [oMLX's README](https://github.com/jundot/omlx#readme), read 2026-12-23. The weights and measurements are from [oMLX #6626](https://github.com/jundot/omlx/pull/6626), merged 2026-12-21, on a 256 GB M5 Ultra.
**In one line:** NemoChonk-Flash-422B oQ4e on oMLX, MTP drafting, 197 GiB loaded, writes 62 tok/s and reads 1,843 tok/s with one request

## Run it
```bash
brew tap jundot/omlx https://github.com/jundot/omlx
brew install jundot/omlx/omlx --with-custom-kernel   # needs full Xcode; the Mac app is the other way to install

hf download mlx-community/NemoChonk-Flash-422B-A24B-Preview-oQ4e-mtp \
  --revision c01ffa8780a21de45346f751bc9891bbb5cd7842 \
  --local-dir ~/models/NemoChonk-Flash-422B-A24B-Preview-oQ4e-mtp

omlx serve --model-dir ~/models
```
It serves an OpenAI-style API at `http://localhost:8000/v1`.

**Changes from the published command:** none.

**Check that it worked:** the log should say `Compacted exact-zero MXFP4 experts in 12 layers`. Without that line it's using about 227 GiB, not 197.

## Model
| | Value | From |
|---|---|---|
| Checkpoint | `mlx-community/NemoChonk-Flash-422B-A24B-Preview-oQ4e-mtp`, revision `c01ffa8780a21de45346f751bc9891bbb5cd7842` | #6626 |
| Weight quant | experts in the maker's MXFP4, other layers 8-bit, small parts BF16. 4.46 bits on average | model card |
| Download size | 242.9 GB (226.2 GiB) | model card |
| Drafter | the model's own MTP head, included, up to 3 tokens | #6626 |
| License | Mistral 5 Ecosystem Open-Weight License. [One guide's reading](https://llmcheck.net/blog/mistral-5-nano-flash-mac/): companies above US$1B in revenue and anyone selling it as a hosted service need a separate license | model card |

## Engine and settings
| | Value | From |
|---|---|---|
| Engine | oMLX 0.8.8 or newer. 0.8.9 came out 2026-12-23 and also stops sessions with many images from running out of memory | release notes |
| Context | up to 1M tokens | config.json |
| KV quant | 16-bit unless you choose otherwise. We didn't find a published setting for this model | not confirmed |
| Requests at once | 8 by default | oMLX README |
| Sampling | temperature 1.0, top-p 1.0, min-p 0.005 | [ady0402's card](https://huggingface.co/ady0402/NemoChonk-Flash-422B-A24B-Preview-Uncensored-oQ3e-mtp), citing Mistral |

## Memory
| | GiB | From |
|---|---|---|
| Loaded and idle | 197 | #6626 |
| Peak, up to two requests of 4K in and 2K out | 206 | #6626 |
| One full 256K session, 16-bit KV | about 3, plus the model's search index | our sum: 12 layers x 512 values x 2 bytes x 262,144 |
| What macOS allows the GPU by default | about 222 | 13% held back |

By that sum, two full 256K sessions should fit without raising the limit. Nobody has published that test. If it's tight, the oQ3e author raises the limit with `sudo sysctl iogpu.wired_limit_mb=221184` (216 GiB, resets on reboot). That's lower than the default we worked out, so check what the Mac reports before changing it.

## Speed
All from #6626, with 4,096 tokens in and 2,048 out.

| | One request | Two at once |
|---|---|---|
| Reading | 1,843 tok/s | 1,364 tok/s together |
| Writing | 62 tok/s | 60 tok/s together, 30 each |
| First token | 2.2 s | 2.8 s and 6.0 s |

One run each. Without the memory change it wrote 52 to 54 tok/s, but the author says not to read that as a speedup. Two agents at once share the same speed, so each one gets about half.

## Not checked yet
- Nothing has run on our Mac.
- A long agent session. The longest prompt in the published test was 32K.
