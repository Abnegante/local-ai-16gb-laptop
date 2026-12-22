# Muse Glimmer 1.5 30B on 16 GB

A dense model that fits entirely in 16 GB with 150K context, if everything is tight.

Engine: llama.cpp `8f504ee` + [PR #35154](https://github.com/ggml-org/llama.cpp/pull/35154), which adds a separate K/V type for the sliding-window layers.
Files: Unsloth `UD-Q3_K_XL`, the DFlash-2 drafter `Q4_K_M`, the picture encoder `Q8_0`.

```sh
llama-server -m Muse-Glimmer-1.5-30B-UD-Q3_K_XL.gguf \
  -ngl 999 -fa on --jinja --temp 1.0 --top-p 0.95 --top-k 64 -t 16 \
  -c 153600 -np 1 -ub 256 \
  -ctk q4_0 -ctv q4_0 --cache-type-k-swa f16 --cache-type-v-swa f16 \
  --model-draft dflash-Muse-Glimmer-1.5-30B-Q4_K_M.gguf -ngld 999 \
  --spec-type draft-dflash --spec-draft-n-max 15 -ctkd q4_0 -ctvd q4_0 \
  --mmproj mmproj-Muse-Glimmer-1.5-30B-Q8_0.gguf --no-mmproj-offload --image-max-tokens 1024
```

- `-ub 256` matters. At 512 the drafter was about 260 MB short of VRAM and fell back to host copies. At 1024 the server did not start.
- `--image-max-tokens 1024` cut a large photo from 160 s to 58 s, with the encoder on the CPU.
- Set the reasoning level yourself. If you send none, the chat template uses `xhigh`.
- Nothing else can use the GPU. Move helper models to the CPU first.

## Compared at 150K context

Each run started at 60 °C, 450 tokens per answer, one round only.

| Setup | New code | Code from a large existing project | Read | VRAM |
|---|---:|---:|---:|---:|
| **UD-Q3_K_XL, settings above** | **68** | **42** | 639 | 15,994 MB |
| Same file, newer llama.cpp (`cbaade7`), `--spec-draft-p-min 0.5` | 57 | 28 | 636 | |
| ISTA GSQ-RCO IQ3_XXS, newer llama.cpp, K/V q8_0, `-ub 1024`, `p-min 0.5` | 55 | 36 | 697 | 14,378 MB |

Speeds in tok/s. The smaller file leaves 1.6 GB free and reads a little faster, so it may suit you better if you need room.

Strata 0.2.38 added its own Glimmer engine on 22 December. We have not tested it. We are waiting for [#10851](https://github.com/Niko1221/Strata/issues/10851) (answers mixed between simultaneous requests) and [#10887](https://github.com/Niko1221/Strata/issues/10887) (tool arguments).
