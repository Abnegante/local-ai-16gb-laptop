# NemoChonk Nano 95B-A7B on 16 GB

Engine: `strata-nemochonk` 0.1.88 (Strata Control 0.1.87) with [our patch](../patches/strata-ncx-pictures-and-disk.diff).
Model: the official Ultra pack (50.7 GB) and the Vision pack. Config: [`configs/nemochonk-ultra-16gb.json`](../configs/nemochonk-ultra-16gb.json).

## Settings

| Setting | Value | Why |
|---|---|---|
| `--ctx` | 262144 | The K/V cache grows as needed, so a large limit costs little at the start |
| `--cpu-experts` | 16 | The CPU works on experts that are not on the card |
| `--spec` | 0 | Drafting did not pay off with most experts in RAM |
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

## Good to know

- Saved conversations belong to one exact engine build. A rebuild starts with an empty cache.
- A saved conversation resumes only if its pictures are the same ones.
- The saved files contain your conversations in a form that is not encrypted. Keep the folder private and out of backups you share.
- We built and use the patch on the 0.1.88 engine source, on Linux with one NVIDIA card (`sm_86`). It applies cleanly to Strata v0.2.38, where the five files it touches are unchanged. Other systems are untested.
