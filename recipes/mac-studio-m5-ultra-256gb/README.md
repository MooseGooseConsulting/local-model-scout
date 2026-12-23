# Mac Studio, M5 Ultra, 256 GB

**What it's for:** coding agents with long context.
**Searched through:** 2026-12-23, for Mistral 5 Flash only. Other models haven't been searched for this machine yet.

## Mistral 5 Flash, side by side
422B, about 24B active. Its Hugging Face name is NemoChonk-Flash-422B-A24B-Preview. All of these keep the model's own drafting head (MTP).

| Option | Weight quant and size on disk | Engine | Memory with the model loaded | Speed, one request | Measured by, on what |
|---|---|---|---|---|---|
| **[Sushi's own build](mistral-5-flash.md)** (in use) | experts in the maker's MXFP4, the rest about 6-bit, 180 GiB. KV 8-bit | Sushi 1.11.2 | 211 GB peak for the whole Mac | writes 67 to 71 tok/s, first token in 7 s at 14K | **ran here** |
| oQ4e on oMLX (fallback, also [ran here](mistral-5-flash.md#measured-here)) | experts in the maker's MXFP4, the rest mostly 8-bit, 226 GiB | oMLX 0.8.8 or newer | 197 GiB, 206 at its peak | writes 62 tok/s, reads 1,843 tok/s | [Hygaard](https://github.com/jundot/omlx/pull/6626), M5 Ultra 256 GB |
| The same weights on mlx-serve | the same | mlx-serve, main branch. The change came after its newest release, 26.12.6 | 187 GiB | writes 59 tok/s | [mlx-serve's author](https://github.com/ddalcu/mlx-serve/pull/1917), M5 Ultra 256 GB |
| oQ3.5e on oMLX | about half the weights at 3-bit, half MXFP4, 208 GiB | oMLX | not given | not given | [scottlowry](https://huggingface.co/scottlowry/NemoChonk-Flash-422B-A24B-Preview-oQ3.5e-mtp) |
| oQ3e on oMLX, uncensored | 3-bit experts, 191 GiB | oMLX 0.8.7 or newer | about 201 GB peak with a 128K prompt | not given | [ady0402](https://huggingface.co/ady0402/NemoChonk-Flash-422B-A24B-Preview-Uncensored-oQ3e-mtp), M5 Ultra 256 GB |
| Balanced GGUF on DwarfStar | calibrated Q2_K experts, 8-bit for the rest, 147 GiB | ds4 | not given for 256 GB | not given for 256 GB | [antirez](https://github.com/antirez/ds4/blob/main/docs/MISTRAL5.md), smaller machines |
| ggml-org GGUF on llama.cpp | MXFP4, or Q2_K for half of each expert | llama.cpp from build b13465 | not given | 10.9 tok/s, 17.8 with drafting. The Mac isn't named | [llama.cpp #35028](https://github.com/ggml-org/llama.cpp/pull/35028) |
| Ollama's default | 232 to 234 GB download | Ollama 0.40.25 or newer | not given | not given | [Ollama](https://ollama.com/library/mistral-5-flash/tags) |

**Why oMLX's 4-bit build fits now:** in 12 of the 36 expert layers, many channels are all zeros. oMLX 0.8.8 skips them when it loads the model, which saves about 30 GiB without changing the output. [It only works on M5 Macs](https://github.com/jundot/omlx/issues/6882). On an M3 Ultra the same model still takes 226 GiB.

**Why Sushi:** on the same prompts here it wrote 26 to 34% faster than oMLX and used 14 GB less at the peak. Some of that may come from its smaller KV and weights.

**The others:** the 3-bit builds give up quality for room that's no longer needed. Ollama's download is 232 GB or more, which leaves little room for context.

## The machine
- M5 Ultra with 256 GB shared by CPU and GPU. macOS [holds back about 13%](https://llmcheck.net/blog/mistral-5-nano-flash-mac/) unless you raise the limit.

## Names to search by
M5 Ultra, M5U, Mac Studio, Apple Silicon, Metal, MLX, NAX, oQ, oMLX. Add "256 GB": many results come from the 96 GB and 512 GB machines. For the model, search for both "Mistral 5 Flash" and "NemoChonk Flash".

## Passed over
- 2026-12-23 **[mlx-flash](https://github.com/szibis/MLX-Flash):** last commit October 29, and its README doesn't mention Mistral 5.
- 2026-12-23 **[Hygaard's 256 GB build](https://huggingface.co/Hygaard/NemoChonk-Flash-422B-A24B-Preview-MLX-256GB):** its author now recommends the oQ4e build above.
- 2026-12-23 **[NemoChonk Flash Coder 280B](https://huggingface.co/MrKingLollipop/NemoChonk-Flash-Coder-280B-A24B-MLX-oQh2):** 74 GiB, with a third of the experts removed and the rest at 2-bit. Made for 128 GB Macs.
