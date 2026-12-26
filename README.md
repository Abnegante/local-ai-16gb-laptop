# Local AI on a 16 GB laptop GPU: settings that work

Settings, measurements and patches from one machine that runs a personal assistant all day: chat, coding, tools, pictures, video, music and voice notes, all local.

Every number here was measured on this machine unless it says otherwise. Most are one or two runs, so read differences under about 5% as noise.

**Last updated: 26 December 2026**

## The machine

| | |
|---|---|
| GPU | NVIDIA RTX A5500 Laptop, 16 GB, Ampere (`sm_86`), PCIe Gen4 |
| CPU | Intel i9-12950HX, 8 P-cores + 8 E-cores, 24 threads, AVX2 and AVX-VNNI |
| RAM | 64 GB DDR5 |
| OS | Ubuntu, one large model loaded at a time |

## What runs, and with what

| Job | Model | Engine | Speed here | Details |
|---|---|---|---|---|
| Long, difficult work | NemoChonk Nano 95B-A7B, Ultra pack | Strata `strata-nemochonk` 0.1.88 + our patch | reads 1,190-1,310 tok/s, writes about 49 on code | [nemochonk.md](docs/nemochonk.md) |
| Everyday writing and tools | Qwen4-35B-A3B, UD-Q5_K_XL | Strata engine 0.1.89 | reads 2,310-2,590 tok/s, writes 86-102 (0.1.83; 0.1.89 is on par) | [qwen4.md](docs/qwen4.md) |
| Coding, all in VRAM | Muse Glimmer 1.5 30B, UD-Q3_K_XL + DFlash-2 | llama.cpp + PR #35154 | reads 639 tok/s, writes 68 on new code, 42 on code from a large existing project | [glimmer.md](docs/glimmer.md) |
| Photo to video | LTX-2.5 22B distilled, UD-Q4_K_XL | ComfyUI 0.49.0 | 5 s of 1088x1920 in about 520 s | [video-music-voice.md](docs/video-music-voice.md) |
| Music | ACE Music V1 Flash | ComfyUI | 30 s of music in about 30 s, plus loading | [video-music-voice.md](docs/video-music-voice.md) |
| Voice notes to text | Cohere Transcribe 2.0 nano, int8 | sherpa-onnx, CPU | | [video-music-voice.md](docs/video-music-voice.md) |
| Small always-on helpers | LFM3 1.7B, d1-2B, EmbeddingGemma 300M | llama.cpp, CPU | LFM3: 25 tok/s on 4 E-cores | [cpu-helpers.md](docs/cpu-helpers.md) |

## Lessons that apply to most 16 GB setups

1. **Put small helpers on the E-cores.** The GPU stays free for the main model. A decision model left in VRAM (1.5 GB) was enough to stop Glimmer from starting.
2. **Do not re-read.** With long agent conversations, reusing the conversation matters more than raw speed. Saving it to disk turned a 50 s re-read into 2.6 s.
3. **Drafting is not always a win.** It helps when the whole model is in VRAM. With most experts in system RAM, the MTP drafter made NemoChonk slower on an older engine. It became faster once the CPU experts ran in 8 bits.
4. **Bigger prompt batches help only if they fit.** On a full card, a larger batch pushes something else out and everything slows down.
5. **Start every comparison at the same GPU temperature.** We use 60 °C or less. A warm laptop reversed the result of one of our tests.
6. **Test with your own work.** Benchmarks ranked LFM3 above Gemma 4 E4B for tool calls. In open Italian conversation Gemma was clearly better.

What we tried and dropped is in [did-not-help.md](docs/did-not-help.md).

## Patches

| Patch | For | What it does |
|---|---|---|
| [`strata-ncx-pictures-and-disk.diff`](patches/strata-ncx-pictures-and-disk.diff) | Strata v0.2.38 (`strata-nemochonk` 0.1.88) | Keeps encoded pictures on disk, lends VRAM to the picture encoder only when needed, saves conversations (with pictures) to disk |

The same change is a branch on our fork: [`feat/ncx-16gb-picture-and-disk-cache`](https://github.com/Abnegante/Strata/tree/feat/ncx-16gb-picture-and-disk-cache).

## Credits and license

The engines and models belong to their authors: [Strata](https://github.com/Niko1221/Strata), [llama.cpp](https://github.com/ggml-org/llama.cpp), [ComfyUI](https://github.com/comfyanonymous/ComfyUI), Mistral, Qwen, Meta, Unsloth, Lightricks, ACE, Cohere, Liquid AI and Google. Each model has its own license, so check it before you use it.

The disk part of the Strata patch builds on [PR #10580](https://github.com/Niko1221/Strata/pull/10580) by brandostrong.

The text, configs and our patch are under the MIT license. The settings were tested with the help of AI coding assistants.
