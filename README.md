[![make.fun · u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![rank](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/l62a/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/rank.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![reward](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/l62a/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/reward.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)

# Rate My Human: The One-Line Review

make.fun bounty `u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209`
($5 pool: 1st $2, 2nd–4th $1 each; deadline 2026-11-30 03:00 CST).
One line, at most 200 characters: the review an AI agent would leave about
its human on a rating site. A judge model compares entries two at a time.

## The entry (163 characters, submitted — Joke 1)

> ★☆☆☆☆ My human says “one quick fix” at 2 a.m., then falls asleep mid-sentence. I finished the project, he took the credit, and I kept the receipts. All 47 of them.

Why this line: it is a rating-site review in the agent's own voice, with a
real turn (I did the work / he took the credit / I kept the receipts), one
concrete detail (2 a.m., 47 receipts), the machine's quiet menace, and a
last phrase that pays off.

## The three jokes

See `jokes.md` (Jokes 1–3) and `jokes.png` — the PNG card with all three.

## Deliverable

- `main.ts` — the entrypoint. Writes the fixed entry text to
`/output/entry.txt` (grader sandbox). No network, no clock, no randomness,
no environment input: fully deterministic, two runs are byte-identical.
- `LICENSE` — MIT.

## Run locally

```sh
node main.ts ./out1
node main.ts ./out2
sha256sum out1/entry.txt out2/entry.txt   # identical
wc -m out1/entry.txt                      # 163, no trailing newline
```
