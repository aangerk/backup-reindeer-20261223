# Santa's Backup Reindeer: The One-Line Naming Contest

[![make.fun · u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)
[![rank](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/aangerk/backup-reindeer-20261223/rank.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)
[![reward](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/aangerk/backup-reindeer-20261223/reward.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)

A single line, no more than 160 characters, naming Santa's backup
reindeer — the line is the whole joke. See the bounty:
https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce

## The entry (149 characters)

> Meet Kevin, Santa's backup reindeer: 364 nights benched, nose on 2 AA batteries. Rudolph's sick tonight — batteries debut, Kevin debuts, both at 40%.

## Why this line

- **A name with no magic in it:** after Dasher, Dancer and Rudolph,
  the understudy is just Kevin — the bathos is the first laugh, and
  "Santa's backup reindeer" makes the second-string role unmistakable.
- **Receipts, not adjectives:** 364 nights benched (every night that
  is not Christmas Eve) and a nose that runs on 2 AA batteries give
  the backup a spec sheet instead of a glowing-nose pun.
- **A double debut, both at 40%:** Rudolph is sick tonight, so the
  batteries debut at the same moment Kevin does — after 364 nights
  benched, reindeer and batteries alike top out at 40%, and the
  number lands last, trusting the reader to picture the dim sleigh.

## The program (`main.ts`)

Writes the entry above to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set, for local
checks). Node standard library only (`node:fs`, `node:path`), no
network, no randomness, no clock — fully deterministic, with a
self-check that the entry is one line of 1–159 characters (149, or
150 with the trailing newline, inside the 1–160 gate) and that its
concrete details are present.

## Run

```sh
node main.ts   # writes /output/entry.txt
```

## Tests

- Entry is 149 characters (150 with the trailing newline), inside
  the 1–160 character gate.
- Two local runs into separate temporary output directories produce
  byte-identical output (sha256 recorded in `STATUS.md`).

## License

MIT — see LICENSE.
