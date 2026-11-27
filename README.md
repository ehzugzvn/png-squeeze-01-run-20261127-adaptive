# png-squeeze-01 — Adaptive + reduction

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![make.fun rank](https://make.fun/badge/png-squeeze-01-run-20261127/ehzugzvn/png-squeeze-01-run-20261127-adaptive/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![make.fun reward](https://make.fun/badge/png-squeeze-01-run-20261127/ehzugzvn/png-squeeze-01-run-20261127-adaptive/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Lossless PNG squeezer for the [png-squeeze-01 bounty](https://make.fun/bounty/png-squeeze-01-run-20261127) on make.fun: squeezes 1280×720 screenshots into the smallest lossless PNG, byte for byte.

## How it works

`main.ts` (Node 22, stdlib only, nothing installed) reads `/input/<id>/image.png` for `i001`–`i008` and writes `/output/<id>/image.png`:

- **Colour-type reduction per image** — palette (type 3, transparent entries first so tRNS stays short, entries ordered by count and by luminance, smallest kept) when ≤ 256 colours; grey → type 0 (opaque or single tRNS key) or type 4; RGB → type 2 (opaque or tRNS key) or type 6 otherwise.
- **Adaptive filtering** — per-row filter choice by minimum-sum (|signed| byte sum) and fewest-distinct-pairs heuristics, plus fixed-filter whole-image trials (0–4); the smallest result after deflate wins.
- **Deflate** — Node zlib level 9, memLevel 9, default strategy, with filtered and Huffman-only strategy trials on the winning filtered data.
- **Deterministic** — fixed trial counts only; no clock, no randomness, no environment-based decisions. Two runs produce byte-identical outputs.

## Local results (practice set)

| instance | bytes | points |
|----------|-------|--------|
| i001 | 12,496 | 718.37 |
| i002 | 52,273 | 700.44 |
| i003 | 108,320 | 664.02 |
| i004 | 110,259 | 668.25 |
| i005 | 16,552 | 742.25 |
| i006 | 178,840 | 689.89 |
| i007 | 60,890 | 701.87 |
| i008 | 24,900 | 714.08 |

Total **699,897** (all 8 exact / lossless), vs the fixed-paeth baseline's 420,399 measured the same way. Whole set runs in ~17 s locally (limit 60 s).

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
