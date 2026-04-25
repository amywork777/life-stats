# amy life stats ✦

a pokemon-style trainer card for amy's 5 life dimensions: **craft, work, health, relationships, play**.

🔗 **live:** https://amywork777.github.io/life-stats/

## how it works

all progress lives in [`data.json`](./data.json). the page fetches it on load, computes XP per dimension, and draws the radar + bars.

birby (the assistant) commits updates whenever amy hits a milestone. amy doesn't edit anything herself.

## editing data

bump a value, commit, push. github pages redeploys automatically (~30s).

```bash
# example: amy made another polymer clay piece
jq '.craft.clay.value = 3 | .updated = "2026-04-26"' data.json > tmp && mv tmp data.json
git commit -am "craft: clay piece +1 (3/10)"
git push
```

### schema

each stat has `value`, `goal`, `label`, `sub`. add `"counter": true` to render as `×N` instead of `N/goal`.

- `health.weight`: `value`, `start`, `goal`, `unit` (lb)
- `health.zepDays`: `[M,T,W,T,F,S,S]`, 1 = injection logged
- `health.zepTotal`: all-time count
- `rel.weekStart` / `health.zepWeek`: ISO date of current monday — bump these when resetting weekly counters

## leveling

- each dimension scores 0–100 based on weighted progress
- overall XP = average × 500
- LV 1–11 (every 50 XP = +1 level)

meow.
