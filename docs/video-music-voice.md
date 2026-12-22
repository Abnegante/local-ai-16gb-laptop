# Video, music and voice

## Photo to video: LTX-2.5

ComfyUI 0.49.0, PyTorch 2.14.1 (cu130), `ltx-2.5-22b-distilled-UD-Q4_K_XL.gguf`. We unload the language model first.

| Setting | Value |
|---|---|
| ComfyUI | `--reserve-vram 1.2` (0.6 ran out of memory) |
| CFG | 1.0 |
| Sampler | `euler_ancestral` |
| First pass sigmas | `1.0, 0.99375, 0.9875, 0.98125, 0.975, 0.909375, 0.725, 0.421875, 0.0` |
| Second pass sigmas, after 2x latent upscale | `0.85, 0.7250, 0.4219, 0.0` |
| Guide photo strength | 0.7 |
| VAE decode | tiled: 512, overlap 64, temporal 64, temporal overlap 16 |

1088x1920, 121 frames:

| Output | Time |
|---|---:|
| 24 fps | 518 s (549 s on ComfyUI 0.43.0) |
| **24 fps, then RIFE 4.26 to 48 fps** | **578 s** |
| 30 fps generated | 668 s |
| 48 fps generated | 1,188 s |

We use 24 fps plus RIFE. When we generated 30 or 48 fps between two photos, the camera move turned into a cross-fade. That was one shot and one seed.

Two photos (start and end) keep a camera move faithful to a real place. With one photo, the model invented a swimming pool and a house. Write the motion in English and in the present tense, and describe how the camera moves, not what is in the photo.

## Music: ACE Music V1 Flash

About 30 s of work for 30 s of music, plus 1-2 minutes to load.

- Describe how the piece *sounds*: genre, instruments and what they play, mood, recording.
- Give tempo, key and metre as values, not as words in the description.
- For short videos, start the first section with "Full Ensemble from the First Beat" and leave out the intro.

## Voice notes: Cohere Transcribe 2.0 nano

int8 with sherpa-onnx, on the CPU, for Italian voice notes. It loses words in recordings longer than about 35 s. We cut long ones into pieces of at most 28 s, at the quietest point, and join the text.
