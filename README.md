# Tiny RLE Encoder

[![make.fun · u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/seviragrup45/tiny-rle-encoder/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/seviragrup45/tiny-rle-encoder/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

Entry for the make.fun competition
[u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e).

## What it does

`main.ts` run-length encodes lines of capital letters: `AAABBC` becomes
`3A2B1C`. It reads the single file in `/input` and writes the encoded lines
to `/output/<id>.out`.

## Run

```sh
node main.ts
```

Deterministic: every run writes the exact same output.
