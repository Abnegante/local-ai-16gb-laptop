# NemoChonk Nano 95B-A7B on 16 GB

Engine: `strata-nemochonk` 0.1.88 (Strata Control 0.1.87) with [our patch](../patches/strata-ncx-pictures-and-disk.diff).
Model: the official Ultra pack (50.7 GB) and the Vision pack. Config: [`configs/nemochonk-ultra-16gb.json`](../configs/nemochonk-ultra-16gb.json).

## Settings

| Setting | Value | Why |
|---|---|---|
| `--ctx` | 262144 | The K/V cache grows as needed, so a large limit costs little at the start |
| `--cpu-experts` | 16 | The CPU works on experts that are not on the card |
| `NCX_CPU_INT8` | 1 | About 5% faster writing, measured on 0.1.93 (see below) |
| `--spec` | 1 | Drafting on. On 0.1.88 we kept it at 0 |
| `--dmtp5`, `NCX_SPEC_MTP`, `NCX_MTP_DEPTH` | the DMTP5 pack, 1, 2 | Faster in most of our tests, on 0.1.93 with 8-bit CPU experts (see below) |
| `STRATA_RAM_KEEP_GIB`, `NCX_RAM_KEEP_GIB` | 15 | Leaves RAM for the desktop, the browser and the helpers |
| `NCX_TMAX` | 2048 | Base batch |
| `NCX_PP_CHUNK` | 4096 | Batch for reading long text |
| `--conversation-cache-mib` | 2048 | Conversations kept in RAM |

These need the patch:

| Setting | Value | Why |
|---|---|---|
| `--conversation-cache-dir`, `--conversation-cache-gb` | a folder, 12 | Conversations survive a restart |
| `NCX_IMG_DIR` | a folder | Each picture is encoded once |
| `NCX_VISION_BORROW_MIB` | 3712 | VRAM lent to the picture encoder while it works |
| `NCX_VISION_QUERY_TILE` | 1024 | Splits the encoder's attention so that it fits in the loan |

## Measured

| | tok/s |
|---|---:|
| Read, 4K prompt | 1,193 |
| Read, 16K prompt | 1,310 |
| Read, 55K prompt | 1,288 |
| Write, code | 49 |

Engine start: 23-24 s.

| With the patch | Before | After |
|---|---:|---:|
| Return to a 25.7K-token chat after the model was unloaded | 50 s | 2.6 s |
| Return to a 45K-token chat with 7 pictures after a full stop | 55.8 s | 4.8 s |
| Encode one new video frame | about 29 s (CPU) | 4.0-4.1 s (borrowed GPU) |
| Load a picture that was already encoded | encoded again | 2.5-5.4 ms |

Encoder tile on one large photo, best of two runs:

| `NCX_VISION_QUERY_TILE` | 128 | 256 | 512 | 1024 |
|---|---:|---:|---:|---:|
| Seconds | 16.19 | 10.85 | 8.12 | 6.67 |

On that photo the rows were bit-identical at both picture sizes we compared.

## CPU experts in 8 bits (26 December 2026)

`NCX_CPU_INT8=1` makes the CPU compute its experts with int8 activations instead of float. It is off by default. Measured on engine 0.1.93 with our local changes and `--spec 1`, so do not compare these numbers with the 0.1.88 table above.

| Same engine, 8 prompts x 800 tokens, temperature 1 | Runs, tok/s |
|---|---|
| Default (float) | 53.0, 53.0, 52.1, 52.8, 53.0 |
| `NCX_CPU_INT8=1` | 55.4, 55.7 |

- About 5% faster writing. Reading speed did not change.
- The CPU results are slightly rounded: about 0.65% relative error in the engine's own unit test. Hidden codes in a long prompt (3/3), tool calls, pictures and resuming from disk all still worked.
- Our CPU also has AVX-VNNI. With [Strata PR #10604](https://github.com/Niko1221/Strata/pull/10604) by SvenMeyer the unit test got faster, but writing did not: 56.5, 56.6, 55.9 tok/s with AVX-VNNI against 56.5, 55.8, 56.9 without it, on the same build.

### With the DMTP-5 drafter

Our earlier notes said drafting did not pay off with most experts in RAM. With the CPU experts in 8 bits it does, so we now run it: `--dmtp5 <DMTP5 pack> --spec 1`, `NCX_SPEC_MTP=1`, `NCX_MTP_DEPTH=2`. Same prompts as above, on the 0.1.93 build that also has Strata PRs #11142 and #10604:

| | Runs, tok/s |
|---|---|
| `NCX_CPU_INT8=1` | 56.5, 56.6, 55.9 |
| `NCX_CPU_INT8=1` + drafter, depth 2 | 58.8, 60.2 |

It is not a win everywhere: three 500-token texts at temperature 0 averaged 55.3 tok/s with the drafter and 56.7 without. The drafter takes about 0.35 GB of VRAM.

To see where the time goes, start the engine with `NCX_HT=1`: it logs the time of each step per layer. We should have done that before trying switches.

## Good to know

- Saved conversations belong to one exact engine build. A rebuild starts with an empty cache.
- A saved conversation resumes only if its pictures are the same ones.
- The saved files contain your conversations in a form that is not encrypted. Keep the folder private and out of backups you share.
- We built and use the patch on the 0.1.88 engine source, on Linux with one NVIDIA card (`sm_86`). It applies cleanly to Strata v0.2.38, where the five files it touches are unchanged. Other systems are untested.
