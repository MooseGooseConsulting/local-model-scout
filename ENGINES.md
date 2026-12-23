# Engines

59 engines, what each is for, and whether anyone is still working on it. Start here when you need something to run a model on, then look for its launch script for your hardware.

**Checked:** 2026-12-22. **Activity** counts changes to the main branch over the last 30 days: *very active* is 100 or more, *active* is 10 to 99, *slow* is 1 to 9, *quiet* is none. It shows that people are working on it, not that it's good. The date is the newest release, previews included.

About half were already in our notes. The rest came from a search on the same day, and all we've read is how they describe themselves. Where we've run one, it says so.

## General engines

These run on most hardware and get new models first. An engine built for your chip is often faster.

| Engine | Runs on | Stars | Activity | What it is |
|---|---|---|---|---|
| [Ollama](https://github.com/ollama/ollama) | Almost anything | 191K | Very active, released Dec 19 | The easiest to install. Built around llama.cpp, with less control over settings. |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Almost anything | 140K | Very active, released Dec 22 | Runs GGUF files on any GPU or just a CPU. The fallback when nothing is tuned for your hardware. Our [d3 judge](recipes/2x-arc-pro-b70/d3-27b-decision.md) uses it. |
| [vLLM](https://github.com/vllm-project/vllm) | NVIDIA, AMD, Intel, CPU | 99.4K | Very active, released Dec 8 | The standard server for many users at once. Many of the specialist engines below are patches on it. [Glimmer on an RTX 5090](recipes/rtx-5090/muse-glimmer-1.5-30b.md) and [Inkling 2 Mini on a B70](recipes/2x-arc-pro-b70/inkling-2-mini.md) use it. |
| [SGLang](https://github.com/sgl-project/sglang) | NVIDIA, AMD, others | 40.1K | Very active, released Dec 22 | vLLM's main rival. Its docs have recipes for single RTX 5090 and RTX PRO 6000 cards and DGX Spark. |
| [MAX](https://github.com/modular/modular) | NVIDIA, AMD, Apple, CPU | 30.3K | Very active, released Dec 17 | Modular's server, with kernels written in its own language, Mojo. |
| [KoboldCpp](https://github.com/LostRuins/koboldcpp) | Almost anything | 12.6K | Very active, released Dec 21 | A llama.cpp fork in one file, with its own chat page. |
| [LMDeploy](https://github.com/InternLM/lmdeploy) | NVIDIA, others | 8.2K | Active, released Sep 28 | Compresses and serves models. From the InternLM team. |
| [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) | CPU, NVIDIA | 3.6K | Very active, released Jul 22 2025 | A llama.cpp fork with extra quant types and faster CPU work. |

## NVIDIA

| Engine | Runs on | Stars | Activity | What it is |
|---|---|---|---|---|
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | NVIDIA | 15.3K | Very active, released Dec 21 | NVIDIA's own engine for data-center GPUs. |
| [basalt](https://github.com/jesdga95/basalt) | Blackwell GPUs | 9.4K | Very active, released Dec 19 | Large mixture-of-experts models with the experts kept in system RAM. |
| [TokenSpeed](https://github.com/lightseekorg/tokenspeed) | NVIDIA | 3.1K | Very active, released Oct 6 | Built for agent workloads. Aims for TensorRT-LLM's speed with vLLM's ease of use. |
| [HyperQwen](https://github.com/syv-ai/HyperQwen) | 24 GB cards and up | 2.9K | Very active, no releases | Patched vLLM for large Qwen models. [Qwen4 on an RTX 3090](recipes/1x-rtx-3090/qwen4-35b-a3b.md) uses it. |
| [ExLlamaV3](https://github.com/turboderp-org/exllamav3) | Consumer NVIDIA | 2.0K | Very active, released Dec 19 | The home of the EXL3 quant format, which several other engines now load. |
| [TabbyAPI](https://github.com/theroyallab/tabbyAPI) | Consumer NVIDIA | 1.6K | Active, no releases | The official API server for ExLlama. |
| [Hyperflare](https://github.com/NVIDIA/hyperflare-inference) | Blackwell GPUs, DGX Spark | 1.1K | Very active, released Dec 22 | NVIDIA's local server for long conversations and coding agents. [Kimi K3.1 Pro](recipes/4x-rtx-pro-6000-blackwell/kimi-k3.1-pro.md) uses it. |
| [seppia](https://github.com/sfumato-ai/seppia) | 24 GB cards | 1.0K | Very active, released Dec 20 | C++ engine for just two models, Qwen4-35B and Inkling 2 Mini. |
| [vLLM-Moet](https://github.com/kacper-daftcode/vLLM-Moet) | Blackwell GPUs | 586 | Very active, released Nov 3 | vLLM with custom kernels for very large models. [DeepSeek V4.1 Flash](recipes/4x-rtx-pro-6000-blackwell/deepseek-v4.1-flash-1214.md) on four RTX PRO 6000s uses it. |
| [FLYX](https://github.com/enwove/flyx) | NVIDIA, CPU | 403 | Very active, released Dec 22 | One small program that tunes itself for each GPU. |
| [chonk.cpp](https://github.com/V3sr/chonk.cpp) | NVIDIA | 333 | Active, released Dec 22 | llama.cpp patches for models bigger than the card. Main target is Mistral 5 Nano. |
| [QEngine](https://github.com/bpx03/QEngine) | RTX 3000 to 5000 | 282 | Active, released Dec 22 | Seven models, tuned on an RTX 3090. Linux and Windows. |

## Intel Arc

| Engine | Runs on | Stars | Activity | What it is |
|---|---|---|---|---|
| [OpenVINO GenAI](https://github.com/openvinotoolkit/openvino.genai) | Intel GPU, NPU, CPU | 652 | Very active, released Dec 10 | Intel's general toolkit for laptops and desktops. |
| [LLM Scaler](https://github.com/intel/llm-scaler) | Arc Pro B60, B70 | 605 | Slow, released Oct 16 | Intel's packaged vLLM. Moves slower than the two specialists. |
| [xe-serve](https://github.com/SergiioB/xe-serve) | Arc B580 to Pro B70 | 155 | Very active, released Dec 22 | Written from scratch for these cards. Loads EXL3 weights directly. We've run Glimmer, Nano, Qwen4 and Swift on it: [our B70 recipes](recipes/2x-arc-pro-b70/README.md). |
| [B-Line](https://github.com/nxtlvlyt/b-line) | Arc Pro B60, B65, B70 | 116 | Very active, released Dec 22 | The other specialist for these cards, using its own weight packs. We've run Nano, Glimmer and Swift on it. |
| [Arcane](https://github.com/steveseguin/b70-optimization-lab) | Arc Pro B70 | 87 | Very active, released Dec 21 | A model runner with a command line and dashboard, plus the lab notes behind it. It timed out on our long Glimmer prompt, and a card needed a reset. |
| [CrocInfer](https://github.com/NoobBandi/CrocInfer) | 2x Arc Pro B70 | 0 | Very active, no releases | Splits one model over two cards. New, and one request at a time when we looked. |

## AMD

| Engine | Runs on | Stars | Activity | What it is |
|---|---|---|---|---|
| [Lemonade](https://github.com/lemonade-sdk/lemonade) | AMD GPU and NPU | 6.5K | Very active, released Dec 16 | Picks and runs an engine for you, behind one local server. |
| [FastFlowLM](https://github.com/ROCm/FastFlowLM) | Ryzen AI NPU | 2.2K | Very active, released Dec 21 | Runs models on the NPU and leaves the GPU free. |
| [Gufo](https://github.com/gufo-org/gufo) | Strix Halo and other Ryzen AI | 1.7K | Very active, released Dec 20 | One program for text, speech and images on Ryzen AI. [Swift on Strix Halo](recipes/strix-halo-64gb/swift-qwen4-35b-a3b.md) uses it. |
| [hipfire](https://github.com/warpfront/hipfire) | Radeon | 885 | Active, released Nov 25 | Rust engine tuned for Radeon cards. |
| [Radiance](https://codeberg.org/StillDeadcode/radiance) | AMD GPU, x86 CPU | 253 | Updated Dec 22 | Serves text, vision, speech and image models from one process. Hosted on Codeberg, so its stars don't compare. |
| [Loom](https://github.com/ROCm/hrx-system) | Ryzen AI and AMD GPUs, CPU | 239 | Very active, released Nov 21 | AMD's small compiler, runtime and server. [Ciru's Qwen4 build](recipes/strix-halo-64gb/README.md) for Strix Halo runs on it. |
| [Ocak](https://github.com/Mechres/ocak) | Consumer Radeon | 125 | Very active, released Dec 22 | Rust and Vulkan, for models bigger than the card. |
| [Saber](https://github.com/GGZ14/saber-engine) | Radeon AI PRO R9700 | 106 | Active, released Dec 18 | Rust engine for one card. |

## Apple

Most of these are built on MLX, Apple's array library.

| Engine | Runs on | Stars | Activity | What it is |
|---|---|---|---|---|
| [oMLX](https://github.com/jundot/omlx) | Apple | 26.1K | Very active, released Dec 21 | The best-known Mac server. Started from vllm-mlx and uses mlx-lm. Handles several requests at once and saves sessions to SSD. |
| [mlx-lm](https://github.com/ml-explore/mlx-lm) | Apple | 8.1K | Active, released Oct 16 | Apple's own way to run and serve models on [MLX](https://github.com/ml-explore/mlx). Many of the others build on it. |
| [Splash](https://github.com/incoai/splash) | Apple | 4.8K | Very active, released Dec 21 | C++ and Metal, built around fast drafting. |
| [Rapid-MLX](https://github.com/raullenchai/Rapid-MLX) | Apple | 4.3K | Very active, released Dec 21 | An MLX server focused on reliable tool calls for coding agents. |
| [MTPLX](https://github.com/youssofal/MTPLX) | Apple | 3.1K | Very active, released Dec 14 | Built around models' own drafting heads. App and command line. |
| [mlx-serve](https://github.com/ddalcu/mlx-serve) | Apple | 3.0K | Very active, released Dec 18 | A native server in Zig, no Python, with a Mac app. |
| [TensorFold](https://github.com/ashhart/TensorFold) | Apple, NVIDIA, AMD | 2.8K | Very active, released Dec 21 | One Zig program that runs kernels directly and loads EXL3. |
| [vllm-metal](https://github.com/vllm-project/vllm-metal) | Apple | 2.1K | Very active, released Dec 22 | The vLLM project's plugin for Macs. |
| [vllm-mlx](https://github.com/waybarrios/vllm-mlx) | Apple | 1.7K | Active, released Dec 20 | The MLX server oMLX started from. |
| [Kapitsa](https://github.com/nace-ai/kapitsa) | Apple | 1.1K | Active, released Dec 7 | Tuned for Qwen and Nemotron. Can use several Macs. |
| [SwiftLM](https://github.com/SharpAI/SwiftLM) | Apple | 814 | Very active, released Dec 21 | Native Swift server that streams large models from SSD. |
| [Sushi](https://github.com/beamivalice/sushi) | Apple | 750 | Very active, released Dec 21 | Fork of mlx-serve for very low-bit copies of large models. |
| [PMetal](https://github.com/Epistates/pmetal) | Apple | 349 | Very active, released Dec 16 | Rust framework for training as well as serving. |
| [BaseRT](https://github.com/basecompute/baseRT) | Apple | 294 | Active, released Dec 22 | A ready-built Metal engine. Its server is a separate project, [Superfluid](https://github.com/basecompute/superfluid). |
| [OXIL](https://github.com/zach0028/oxil) | Apple | 176 | Active, released Dec 22 | Rust on Metal, aimed at long coding sessions on 24 to 64 GB Macs. |
| [Saragossa](https://github.com/azerozero/saragossa) | Apple | 8 | Very active, released Dec 22 | Rust on Metal without MLX. Text and voice. |

## Models bigger than your card

These keep part of the model in system RAM or on SSD.

| Engine | Runs on | Stars | Activity | What it is |
|---|---|---|---|---|
| [Strata](https://github.com/Niko1221/Strata) | NVIDIA, AMD, Intel, Apple | 67.9K | Very active, released Dec 22 | One-click install. Keeps experts in RAM or on disk. We ran Qwen3.8 Flash-Next on it across two B70s. |
| [Colibri](https://github.com/JustVugg/colibri) | NVIDIA, AMD, Apple, CPU | 57.4K | Very active, released Dec 6 | Written in C. Hot experts on the GPU, warm ones in RAM, cold ones on SSD. |
| [DwarfStar (ds4)](https://github.com/antirez/ds4) | Apple, NVIDIA, AMD | 25.2K | Very active, no releases | C engine for a short list of very large models, mainly DeepSeek V4. |
| [Magnitude](https://github.com/magnitudedev/magnitude) | Almost anything | 24.4K | Very active, released Dec 22 | Spreads a model over GPU, RAM and SSD, and connects to coding agents. |
| [KTransformers](https://github.com/kvcache-ai/ktransformers) | NVIDIA plus CPU | 19.8K | Active, released Dec 22 | Splits big models between GPU and CPU. |
| [FreeToken](https://github.com/FlashML-org/FreeToken) | NVIDIA, AMD, CPU | 18.1K | Active, nightly builds | From a UC Berkeley team. Shares expert work between GPU and CPU. |
| [PolyStrata](https://github.com/simplexai-labs/PolyStrata) | NVIDIA, Apple | 3.1K | Very active, released Dec 17 | Uses Strata's engine for one model and its own for the rest. |
| [RustingStrata](https://github.com/RustingStudio/RustingStrata) | NVIDIA, AMD, Intel | 1.2K | Very active, released Dec 21 | Rust engine for GGUF files bigger than the card. |
| [Betelgeuse](https://github.com/Betelgeuse-AI/Betelgeuse) | NVIDIA | 1.1K | Very active, released Dec 21 | llama.cpp fork for 12 GB cards. |

## Don't start here

- **Archived:** [Text Generation Inference](https://github.com/huggingface/text-generation-inference) (Hugging Face) and [IPEX-LLM](https://github.com/intel/ipex-llm) (Intel).
- **No changes in 30 days:** [exo](https://github.com/exo-explore/exo) (several Macs as one), [PowerInfer](https://github.com/Tiiny-AI/PowerInfer), [lithos-metal](https://github.com/lithos-ai/lithos-metal).

## Seen, not looked at yet

[shale](https://github.com/2954-ly/shale), [tqllm](https://github.com/turbo-tan/tqllm), [warpgrid](https://github.com/cglab-public/warpgrid), [zse](https://github.com/Zyora-Dev/zse), [pegainfer](https://github.com/pegainfer-project/pegainfer), [TensorSharp](https://github.com/zhongkaifu/TensorSharp), [kinetic](https://github.com/Veloresearch/kinetic), [nanoattention](https://github.com/justrach/nanoattention), [ninfer-all-rtx4090](https://github.com/spk-c/ninfer-all-rtx4090), [1CatRT](https://github.com/1CatAI/1CatRT), [llm.asm](https://github.com/alesha-pro/llm.asm), [gmlx](https://github.com/asher/gmlx), [nuemac](https://github.com/TechGuardCoders/nuemac), [mistral.rs](https://github.com/EricLBuehler/mistral.rs), [zml](https://github.com/zml/zml).

[Better Engines](https://better-engines.online/) keeps a longer list of specialist engines. The speeds there are mostly the authors' own.

## Keeping this current

Refresh the stars and dates whenever you use this page to pick an engine. Add any engine you come across, with a link and one line on what it's for. If one goes quiet, move it down instead of deleting it.
