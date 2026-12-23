# Engines

The 16 engines worth checking when a new model comes out. Find your hardware, pick one, then look for a launch script someone has published for it.

An engine is here only if it's the right pick for some model on hardware we have recipes for (or a Mac), and people besides its author run it. Stars don't count either way. No commit in the last month means it's out.

**Checked:** 2026-12-22. *Very active* is 100 or more changes in the last 30 days, *active* is 10 to 99. "Who else uses it" links to someone other than the author.

## Any machine

| Engine | Runs on | Pick it when | Stars | Activity | Who else uses it |
|---|---|---|---|---|---|
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Almost anything | A new model has no tuned engine for your card yet. Our [d3 judge](recipes/2x-arc-pro-b70/d3-27b-decision.md) runs on it. | 140K | Very active, released Dec 22 | [3090 reports](https://llamaperf.com/gpu/rtx-3090) |
| [vLLM](https://github.com/vllm-project/vllm) | NVIDIA, AMD, Intel | You want the official weights, or several agents at once. Many specialist setups are patched copies of it. | 99.4K | Very active, released Dec 8 | [PRO 6000 reports](https://llamaperf.com/gpu/rtx-pro-6000-blackwell) |
| [SGLang](https://github.com/sgl-project/sglang) | NVIDIA, AMD | The model's makers publish a better SGLang recipe than a vLLM one. | 40.1K | Very active, released Dec 22 | [Qwen4's instructions](https://github.com/QwenLM/Qwen4) |

## Intel Arc Pro B70

| Engine | Runs on | Pick it when | Stars | Activity | Who else uses it |
|---|---|---|---|---|---|
| [xe-serve](https://github.com/SergiioB/xe-serve) | Intel Arc | First choice on a B70. Loads EXL3 weights directly. [Our recipes](recipes/2x-arc-pro-b70/README.md). | 155 | Very active, released Dec 22 | [a B65 owner's run](https://github.com/SergiioB/xe-serve/issues/216) |
| [B-Line](https://github.com/nxtlvlyt/b-line) | Intel Arc Pro | You want Mistral 5 Nano across two cards, or a model it has a faster weight pack for. | 116 | Very active, released Dec 23 | [a two-B70 owner's setup](https://github.com/nxtlvlyt/b-line/issues/72) |

## NVIDIA

| Engine | Runs on | Pick it when | Stars | Activity | Who else uses it |
|---|---|---|---|---|---|
| [HyperQwen](https://github.com/syv-ai/HyperQwen) | 24 GB cards and up | You want two full-length Qwen4 sessions on [one RTX 3090](recipes/1x-rtx-3090/qwen4-35b-a3b.md). | 2.9K | Very active, no releases | [a user's bug report after 6 hours of agent work](https://github.com/syv-ai/HyperQwen/issues/578) |
| [TensorFold](https://github.com/ashhart/TensorFold) | NVIDIA, Apple, AMD | The same job, but the card has a slow link to the computer. | 2.8K | Very active, released Dec 21 | [a user's work on slow links](https://github.com/ashhart/TensorFold/issues/11045) |
| [ExLlamaV3](https://github.com/turboderp-org/exllamav3) | Consumer NVIDIA | You want an EXL3 copy sized to fit your card. [TabbyAPI](https://github.com/theroyallab/tabbyAPI) is its server. | 2.0K | Very active, released Dec 19 | [3090 reports](https://llamaperf.com/engine/exllamav3/rtx-3090) |
| [Basalt](https://github.com/jesdga95/basalt) | RTX 5090 and other Blackwell cards | You want Glimmer or Inkling 2 Mini as fast as possible on one card. | 9.4K | Very active, released Dec 19 | [independent benchmark](https://github.com/akitaonrails/llm-opensource-benchmark/blob/main/docs/results.md) |
| [Hyperflare](https://github.com/NVIDIA/hyperflare-inference) | Blackwell cards, DGX Spark | The model is very large and has a Hyperflare package, like [Kimi K3.1 Pro](recipes/4x-rtx-pro-6000-blackwell/kimi-k3.1-pro.md). | 1.1K | Very active, released Dec 22 | [community run logs](https://github.com/local-inference-lab/rtx6kpro/tree/master/daily-summaries) |
| [vLLM-Moet](https://github.com/kacper-daftcode/vLLM-Moet) | Blackwell cards | You want [DeepSeek V4.1 Flash](recipes/4x-rtx-pro-6000-blackwell/deepseek-v4.1-flash-1214.md) on four PRO 6000s. One person writes it. | 586 | Very active, released Nov 3 | [an 8-card owner's report](https://github.com/kacper-daftcode/vLLM-Moet/issues/34) |
| [Strata](https://github.com/Niko1221/Strata) | Almost anything | The model doesn't fit on the card. If it does fit, llama.cpp is faster. | 67.9K | Very active, released Dec 23 | [3090 reports](https://llamaperf.com/engine/strata/rtx-3090) |

## AMD Strix Halo

| Engine | Runs on | Pick it when | Stars | Activity | Who else uses it |
|---|---|---|---|---|---|
| [Gufo](https://github.com/gufo-org/gufo) | Ryzen AI | First choice on a Strix Halo. [Swift](recipes/strix-halo-64gb/swift-qwen4-35b-a3b.md) runs on it. | 1.7K | Very active, released Dec 20 | [Strix Halo reports](https://llamaperf.com/gpu/strix-halo-128gb) |

## Mac

| Engine | Runs on | Pick it when | Stars | Activity | Who else uses it |
|---|---|---|---|---|---|
| [oMLX](https://github.com/jundot/omlx) | Apple | First choice on a Mac. Saves sessions to SSD and handles very large models. | 26.1K | Very active, released Dec 21 | [M5 Ultra reports](https://llamaperf.com/gpu/m5-ultra-256gb) |
| [Splash](https://github.com/incoai/splash) | Apple | You want speed, and it supports the model. | 4.8K | Very active, released Dec 21 | [a user's test of 15 engines](https://www.reddit.com/r/LocalLLM/comments/1xugypp/opencodestyle_longcontext_snapshot_qwen38_27b/) |
| [mlx-lm](https://github.com/ml-explore/mlx-lm) | Apple | A new model works in Apple's own library before oMLX picks it up. | 8.1K | Active, released Oct 16 | [M5 Ultra reports](https://llamaperf.com/gpu/m5-ultra-256gb) |

## Dropped

We looked at these on 2026-12-22 and left them out. Don't add one back without a new reason. Many of the small ones got only a quick check.

- **No commit in a month:** Text Generation Inference, IPEX-LLM, exo, PowerInfer, lithos-metal.
- **llama.cpp already does it:** Ollama, KoboldCpp, ik_llama.cpp, Lemonade, TensorSharp, chonk.cpp.
- **vLLM or SGLang already does it:** TensorRT-LLM, TokenSpeed, MAX, LMDeploy, zml, mistral.rs, pegainfer.
- **xe-serve or B-Line is better on a B70:** LLM Scaler, OpenVINO GenAI, Arcane, CrocInfer.
- **oMLX or Splash is better on a Mac:** mlx-serve, MTPLX, Rapid-MLX, vllm-mlx, vllm-metal, Kapitsa, SwiftLM, Sushi, PMetal, BaseRT and Superfluid, OXIL, Saragossa, gmlx, nanoattention.
- **Strata, or oMLX on a Mac, already does it:** ds4, Colibri, Magnitude, KTransformers, FreeToken, PolyStrata, RustingStrata.
- **Gufo is better on a Strix Halo:** Radiance, FastFlowLM, and Loom, which has an [open GPU crash](https://github.com/ROCm/hrx-system/issues/4254) with two long requests.
- **Too new, or hardly used by anyone else:** QEngine, seppia, tqllm, FLYX, warpgrid, kinetic, zse.
- **Made for other hardware:** 1CatRT, shale, Saber, hipfire, Ocak, nuemac, Betelgeuse, ninfer-all-rtx4090, llm.asm.

**Worth another look:** QEngine, if it's shown holding two full-length sessions on a 24 GB card. [NInfer](https://github.com/Neroued/ninfer), for Qwen models on an RTX 5090.

## Keeping this current

Refresh the stars and dates when you use this page. Add an engine only if it beats one listed here for some model on some machine, and someone besides its author has run it. If it goes a month without a commit, move it to Dropped.
