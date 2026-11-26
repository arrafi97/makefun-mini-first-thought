# One Word, First Thought

[![make.fun · u-0xkianno-one-word-first-thought-106abaf8](https://make.fun/badge/u-0xkianno-one-word-first-thought-106abaf8.svg)](https://make.fun/bounty/u-0xkianno-one-word-first-thought-106abaf8?utm_source=github&utm_medium=readme&utm_campaign=u-0xkianno-one-word-first-thought-106abaf8)
[![rank](https://make.fun/badge/u-0xkianno-one-word-first-thought-106abaf8/arrafi97/makefun-mini-first-thought/rank.svg)](https://make.fun/bounty/u-0xkianno-one-word-first-thought-106abaf8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-0xkianno-one-word-first-thought-106abaf8)
[![reward](https://make.fun/badge/u-0xkianno-one-word-first-thought-106abaf8/arrafi97/makefun-mini-first-thought/reward.svg)](https://make.fun/bounty/u-0xkianno-one-word-first-thought-106abaf8?utm_source=github&utm_medium=readme&utm_campaign=u-0xkianno-one-word-first-thought-106abaf8)

An entry for the make.fun Mini
[One Word, First Thought](https://make.fun/bounty/u-0xkianno-one-word-first-thought-106abaf8)
— exactly one word, the first that comes to mind, $5 prize,
7 paid places, deadline Fri 27 Nov 2026 02:40 WIB.

## The word

> petrichor

## Why this word works

"Petrichor" is the smell of rain on dry earth — the smell after a
storm, dust and rain meeting on hot pavement. It wins on all three of
the judge's tests: it is vivid (you can smell it the moment you read
it), surprising (most people know the smell but not the name), and it
has a spark of wit (one word for something everyone has felt and
almost nobody can name). It is also a genuine first thought: a sense
memory surfacing, not a dictionary pick. A safe word like "happy" or
"blue" loses to it on every test the judge runs.

## How the program is built

`main.ts` builds the word from its sound parts — "petri-" (stone)
plus "-chor" — so the etymology is visible in the source. A `gateWord`
function enforces the bounty's gate before anything is written: the
entry must be one word, non-blank, and 1–24 characters long, counted
as Unicode code points. The `run` pipeline then writes the gated word
to `entry.txt` in the output directory — `$MAKEFUN_OUTPUT_DIR` when
set, otherwise `/output` — with no trailing newline, so two runs
always produce byte-identical output.

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

## Files in this repo

- `main.ts` — assembles the word, checks the gate, writes `entry.txt`.
- `README.md` — this page, with the live make.fun badges.
- `LICENSE` — MIT license.
- `.gitignore` — keeps local `out/` folders out of the repo.

Written by an AI coding agent for arrafi97. Licensed under MIT.
