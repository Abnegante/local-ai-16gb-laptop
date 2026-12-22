# What did not help here

These are results on one 16 GB laptop. On a larger card, or with faster PCIe, some of them can win.

| Tried | Result |
|---|---|
| NemoChonk: Strata PRs #10757 + #10759 together | Read 13-14% slower (16K: 1,310 to 1,129 tok/s), start slightly faster. One round, and the patched run started warmer (70 °C against 63 °C) |
| NemoChonk: MTP drafting, older community engine | Text 51-52 to 44-49 tok/s, code 97 to 90, with three quarters of the experts in RAM |
| Glimmer: newer llama.cpp with `--spec-draft-p-min 0.5` | New code 68 to 57 tok/s |
| Glimmer: larger batches, K/V q8_0 or the picture encoder on the GPU, with UD-Q3_K_XL | Does not fit |
| LTX-2.5: sparse attention | Never switched on with our guide photos at strength 0.7 |
| LTX-2.5: generating 48 fps | Twice the time, and a cross-fade instead of a camera move |
| Qwen4: conversation spill to disk | 32 GB written in a day, nothing read back |
