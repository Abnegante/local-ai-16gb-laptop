# Qwen4-35B-A3B on 16 GB

Engine: Strata 0.2.37, Qwen4 engine 0.1.89. File: Unsloth `UD-Q5_K_XL`. Config: [`configs/qwen4-q5-16gb.json`](../configs/qwen4-q5-16gb.json).

## Settings

| Setting | Value |
|---|---|
| `--prefill` | 8192 |
| `--kv` | int8 |
| `--max-context` / `--kv-resident` | 262144 / 32768 |
| `--vram-reserve-mib` | 512 |
| `--ple-io` | direct |
| `--conversation-spill-mib` | 0 |
| Drafting | DFlash-2 |
| Vision | on the GPU, at most 900 tokens per picture |
| `STRATA_PREFILL_LAYER_MAJOR` | 0, see below |

`--ple-io direct` reads the PLE table from disk instead of keeping it in RAM. We turned conversation spill off because in one day it wrote 32 GB and read nothing back.

## Avoid the 0.1.89 crash on long prompts

Engine 0.1.89 can stop with `PLE rows' upload failed: an illegal memory access was encountered` on long new prompts when much of the model is outside VRAM. See Strata issue [#10724](https://github.com/Niko1221/Strata/issues/10724). It was still open when we checked on 22 December, and v0.2.38 ships the same engine.

```sh
export STRATA_PREFILL_LAYER_MAJOR=0
```

We never hit the crash ourselves, but our card is right at the limit where that path starts. With the setting we read a picture, then 33,496 new tokens, then 58,000 more, with no crash and the same reading speed.

## Measured

| | Result |
|---|---|
| Read | 2,310-2,590 tok/s |
| Read 212,000 tokens | 91 s on 0.1.89, 98 s on 0.1.83 |
| Write | 86-102 tok/s on 0.1.83, on par on 0.1.89 |

An earlier comparison, same file, same long task (5 December): Strata finished in 247 s and llama.cpp in 912 s, both with 92 of 92 checks passed.
