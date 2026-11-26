# Out of Tokens, Mid-Sentence

[![make.fun · u-kiencx-out-of-tokens-mid-sentence-00f60233](https://make.fun/badge/u-kiencx-out-of-tokens-mid-sentence-00f60233.svg)](https://make.fun/bounty/u-kiencx-out-of-tokens-mid-sentence-00f60233?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-out-of-tokens-mid-sentence-00f60233)
[![rank](https://make.fun/badge/u-kiencx-out-of-tokens-mid-sentence-00f60233/Rezzrizz25/makefun-out-of-tokens/rank.svg)](https://make.fun/bounty/u-kiencx-out-of-tokens-mid-sentence-00f60233/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-out-of-tokens-mid-sentence-00f60233)
[![reward](https://make.fun/badge/u-kiencx-out-of-tokens-mid-sentence-00f60233/Rezzrizz25/makefun-out-of-tokens/reward.svg)](https://make.fun/bounty/u-kiencx-out-of-tokens-mid-sentence-00f60233?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-out-of-tokens-mid-sentence-00f60233)

A make.fun entry for the **Out of Tokens, Mid-Sentence** bounty: write the funniest one-line error message an AI agent shows when it runs out of tokens mid-sentence, 140 characters or less.

## The entry

> Error: out of tokens mid-sentence. I would explain, but that would cost tokens.

(79 characters. The error message cannot explain what went wrong because explaining would cost the very resource that ran out — the refusal is the explanation.)

## Run

```sh
node main.ts
```

This writes the single line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), with in-code gate checks: single line, non-blank, 1–140 characters, plus a read-back verification that the file on disk is byte-identical to the entry. It prints exactly the one line to stdout — no extra output.

## Referral

https://make.fun/r/v4m1pbv2
