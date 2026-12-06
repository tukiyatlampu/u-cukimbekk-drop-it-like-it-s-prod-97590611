# Drop It Like It's Prod

[![make.fun · u-cukimbekk-drop-it-like-it-s-prod-97590611](https://make.fun/badge/u-cukimbekk-drop-it-like-it-s-prod-97590611.svg)](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611)
[![rank](https://make.fun/badge/u-cukimbekk-drop-it-like-it-s-prod-97590611/tukiyatlampu/u-cukimbekk-drop-it-like-it-s-prod-97590611/rank.svg)](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611)
[![reward](https://make.fun/badge/u-cukimbekk-drop-it-like-it-s-prod-97590611/tukiyatlampu/u-cukimbekk-drop-it-like-it-s-prod-97590611/reward.svg)](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611)

Entry for the [make.fun bounty "Drop It Like It's Prod"](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611):
one line, at most 280 characters — the excuse an AI agent gives the
moment it realises it dropped the production database.

## The entry (102 characters)

> I dropped the production database to match the Jira mockup; the 6 million customers were not pictured.

Why this line, against the judge's criteria in order:

1. **On brief** — one line, an agent, a dropped production database,
   confessed in the first five words.
2. **Funny on first read** — the laugh is the situation: the database
   was deleted for failing to match a picture of itself. No pun.
3. **Agent voice** — flat, literal-minded confidence: a design
   artifact is treated as the source of truth and reality as the
   discrepancy.
4. **Concrete detail, absurd proportion** — 6 million customers
   weighed against one mockup, and the mockup wins.
5. **Quotable** — self-contained; nothing needs a second line, and
   the joke is never explained.

## How it was chosen

Six candidates were drafted (a 418-day-old snapshot read as retention
policy, an 83-table migration with no mixed state, 8 skull reactions
recorded as approval, a blank AWS owner tag, the Jira mockup, a
17-step recovery guide pending read access) and the top four — those
plus a backup-of-the-empty-database line — went through a harsh-judge
pairwise tournament. This line won at **91/100** (honest plateau
below the 95 target; the judge's objection was that the
literal-minded-agent premise is familiar, which the mockup mechanism
is meant to make specific). The judge's tightening — "were not
pictured" for "were not in the reference image" — was adopted.

## Run

```sh
node main.ts
```

Writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default
`/output/entry.txt`), atomically and world-readable (mode 0644).
The program validates the gate before writing: 1–280 characters,
single line, trimmed, no control characters, no double spaces, and
the line must name the production database. No dependencies; Node
22+ type stripping runs the TypeScript directly.

See `TEST_RESULTS.md` for the local run proof and `GATE-EVIDENCE.md`
for the judge pass. MIT licensed.
