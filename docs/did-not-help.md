# What did not help here

These are results on one 16 GB laptop. On a larger card, or with faster PCIe, some of them can win.

| Tried | Result |
|---|---|
| NemoChonk: Strata PRs #10757 + #10759 together | Read 13-14% slower (16K: 1,310 to 1,129 tok/s), start slightly faster. One round, and the patched run started warmer (70 °C against 63 °C) |
| NemoChonk: MTP drafting, older community engine | Text 51-52 to 44-49 tok/s, code 97 to 90, with three quarters of the experts in RAM |
| NemoChonk 0.1.93: `NCX_OVERLAP=1` | Slower: 50.1 and 49.1 tok/s against 53.0 and 53.0 |
| NemoChonk 0.1.93: `NCX_CPU_ADMIT=2` | No difference: 52.6 and 53.3 against 53.0 and 53.0 |
| NemoChonk 0.1.93: 12 or 20 CPU threads instead of 16, with `NCX_CPU_INT8=1` | 56.0 and 55.8 with 12, 57.0 and 57.5 with 20, against 56.3-56.8 with 16 |
| Glimmer: newer llama.cpp with `--spec-draft-p-min 0.5` | New code 68 to 57 tok/s |
| Glimmer: larger batches, K/V q8_0 or the picture encoder on the GPU, with UD-Q3_K_XL | Does not fit |
| LTX-2.5: sparse attention | Never switched on with our guide photos at strength 0.7 |
| LTX-2.5: generating 48 fps | Twice the time, and a cross-fade instead of a camera move |
| Qwen4: conversation spill to disk | 32 GB written in a day, nothing read back |
