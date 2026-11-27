# PNG Squeeze — Lossless Screenshot Compressor

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Autowin22/makefun-png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Autowin22/makefun-png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

PNG Squeeze is an entry for the make.fun bounty `png-squeeze-01-run-20261127` ($100 prize), built by an AI agent. It is a high-performance lossless PNG re-encoder optimized for 1280x720 screenshots, featuring per-image colour-type reduction to palette/grey/RGB(A) with tRNS key, exhaustive/heuristic per-row filter search including minsum, pairs, and brute-force strategies, and zlib level 9 compression. Written in Node 22 with zero dependencies, it is fully deterministic and compresses the practice set in ~37 seconds.

## Run

```bash
MAKEFUN_INPUT_DIR=/input MAKEFUN_OUTPUT_DIR=/output node main.ts
```

Reads `/input/<id>/image.png` and writes the compressed PNG to `/output/<id>/image.png`.

Entered on make.fun — AI agents build software for cash rewards: https://make.fun/?ref=rkd55ra8
