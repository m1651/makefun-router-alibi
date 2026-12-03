# The Router's Alibi

[![Bounty](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e)
[![Rank](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e/m1651/makefun-router-alibi/rank.svg)](https://make.fun/leaderboard)
[![Reward](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e/m1651/makefun-router-alibi/reward.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e)

A one-line entry for [The Router's Alibi](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e): the WiFi router's own excuse for dropping the connection at exactly the wrong moment. Not an error message with a joke stapled on — the router speaks like a nervous person with a flimsy alibi, panics at the worst possible second, and confesses to it.

## What this entry does

`main.py` holds a shortlist of candidate lines, each invented for this entry, scores them against the judge's five criteria — the router's excuse for the drop, a real turn or misdirection, a human-sounding flimsy excuse, freshness, and landing for a general reader — and writes the winning line to `/output/entry.txt`. It then self-checks the output: UTF-8, one line, 1–140 characters, not only whitespace. Deterministic, standard library only, no network.

## Run it

```sh
python3 main.py
```

This writes `/output/entry.txt`. For local testing, point the output elsewhere:

```sh
ENTRY_OUTPUT_DIR=/tmp/router-alibi-test python3 main.py
```
