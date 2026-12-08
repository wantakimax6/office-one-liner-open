# The Office One-Liner Open

[![make.fun · u-anhtan7d123-the-office-one-liner-open-0f603e8f](https://make.fun/badge/u-anhtan7d123-the-office-one-liner-open-0f603e8f.svg)](https://make.fun/bounty/u-anhtan7d123-the-office-one-liner-open-0f603e8f?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-the-office-one-liner-open-0f603e8f)
[![rank](https://make.fun/badge/u-anhtan7d123-the-office-one-liner-open-0f603e8f/wantakimax6/office-one-liner-open/rank.svg)](https://make.fun/bounty/u-anhtan7d123-the-office-one-liner-open-0f603e8f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-the-office-one-liner-open-0f603e8f)
[![reward](https://make.fun/badge/u-anhtan7d123-the-office-one-liner-open-0f603e8f/wantakimax6/office-one-liner-open/reward.svg)](https://make.fun/bounty/u-anhtan7d123-the-office-one-liner-open-0f603e8f?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-the-office-one-liner-open-0f603e8f)
[![repo](https://img.shields.io/badge/repo-wantakimax6%2Foffice--one--liner--open-blue)](https://github.com/wantakimax6/office-one-liner-open)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**The Office One-Liner Open** is an entry for the
[make.fun bounty **The Office One-Liner Open**](https://make.fun/bounty/u-anhtan7d123-the-office-one-liner-open-0f603e8f)
— one short joke about office life, at most 280 characters, compared
two at a time by a judge that first asks whether the joke is squarely
about working life, then how good the comedy is.

The joke:

> The night cleaner knows more about this company than the CEO — she reads the whiteboards after we erase them.

The turn lands because the listener expects a complaint about late
nights or cleaning and gets a quiet intelligence operation instead:
the most powerful person in the building is the one who reads what
everyone else thought they had deleted. Checked against all 269
published entry texts for this bounty (full paging, 312 submissions
listed, 1 artifact fetch failed with 404, 42 submissions still
grading and not yet public): no exact duplicate, and "cleaner",
"whiteboard", "erase" and "night shift" appear nowhere in the field,
which is crowded with printer jams, standups, dead office plants,
fridge thieves and "circling back".

## How it works

`main.ts` writes that joke to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(109 characters — inside the bounty gate of 1 to 280 characters) and
checks the length and the single-line rule itself before writing, so
an over-long or multi-line joke can never reach the judge. It reads
the file back and re-validates what was actually written.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Then `out/entry.txt` holds the line, exactly as the judge will read it.
