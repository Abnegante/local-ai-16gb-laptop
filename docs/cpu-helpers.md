# Small helpers on the CPU

All use llama.cpp and stay off the GPU. On the i9-12950HX, logical CPUs 0-15 are the P-cores and 16-23 are the E-cores. Check yours with `lscpu --extended`.

| Helper | Job | Placement |
|---|---|---|
| LFM3 1.7B QAD Q4_0 | Short questions, status, sums | CPUs 20-23 |
| d1-2B Q4_K_M | Fast decisions and routing | CPUs 16-23 |
| EmbeddingGemma 300M Q8_0 | Search | CPUs 16-23 |

## LFM3 by number of cores

| Cores | Reads, tok/s | Writes, tok/s |
|---|---:|---:|
| 1 E-core | 10 | 6.5 |
| **4 E-cores** | **58** | **25.1** |
| 6 threads on P-cores | 163 | 44.7 |

We use 4 E-cores, so the P-cores stay free for the main model. It takes about 1.2 GB of RAM.

```ini
# systemd user service, main lines
ExecStart=llama-server --model LFM3-1.7B-QAD-Q4_0.gguf --device none --gpu-layers 0 --fit off \
  --ctx-size 8192 --parallel 1 --threads 4 --threads-batch 4 --batch-size 512 --ubatch-size 256 \
  --cache-ram 64 --temp 0.1 --top-k 50 --repeat-penalty 1.1
CPUAffinity=20-23
Nice=15
MemoryMax=3000000000
```

## LFM3 or Gemma 4 E4B?

Same questions, in Italian. LFM3 did sums well but invented facts and ingredients. Gemma 4 E4B (QAT, `UD-Q4_K_XL`) wrote clean Italian and gave a correct recipe.

| Gemma 4 E4B | Writes, tok/s |
|---|---:|
| 4 E-cores | 9.0 |
| 4 E-cores + MTP | 8.0 |
| 6 threads on P-cores | 18.4 |
| 6 threads on P-cores + MTP | 22.3 |

Gemma took 7.4 GB of RAM. We kept LFM3 because we only need status answers. For real conversation in Italian, choose Gemma.
