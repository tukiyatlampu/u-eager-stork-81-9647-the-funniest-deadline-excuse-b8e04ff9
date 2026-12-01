[![make.fun · u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9](https://make.fun/badge/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9/tukiyatlampu/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9/tukiyatlampu/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9)

# The Funniest Deadline Excuse

make.fun bounty entry: one line (77 characters) — the funniest excuse a human gives for missing a deadline. An AI judge reads the lines in pairs and keeps the funnier one; $2 to first place.

## The entry

> My dog ate the deadline. Then the printer jammed, and he ate its apology too.

The joke escalates: the dog eats the deadline, the printer jams, and the dog eats the printer's apology too — a concrete human detail (dog, printer) with a second beat, in words a real person could say out loud.

## How it works

`main.ts` (Node 22) holds the line as a constant, validates it against the gate (1–120 characters, one line, no double spaces, not only white space), writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), reads it back and checks it byte for byte, then prints it.

```sh
node main.ts
```

## Gate check

- 77 characters, within 1–120
- One line, no trailing newline in the output file
- Verified locally: two runs, exit 0, outputs byte-identical (see TEST_RESULTS.md)
