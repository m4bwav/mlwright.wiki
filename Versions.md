All releases are dated 2026-12-14. To upgrade, update the plugin (or copy the new `skills/mlwright` folder); manifests and specs written by earlier versions need no change. The full list is in the [CHANGELOG](https://github.com/m4bwav/mlwright/blob/main/CHANGELOG.md).

## 0.1.4

- New verb `mw.py run`: runs a command per seed, reads the metric and writes a manifest each, also outside git.
- `manifest write --config` is optional.
- `compare` flags inputs that are not manifests (`no-manifest`).
- The skill opens with the exact commands. Held-out case M13 (leaderboard jump): strict pass 0/3 before, 3/3 after. Case M12 (notebook RMSE claim) fired 0/3.

## 0.1.3

- The description names the situations (a colleague says B beats A, a reported metric, a score that jumped, ship or switch). Fired 3/3 on M11, 2/3 on M12 and M13; decoys stay out.

## 0.1.2

- `repro` refuses a claims file with no numeric claims (exit 2, `no-claims`) instead of reporting ok on nothing.

## 0.1.1

- The description fires before the model answers from memory.
- `compare`: with 5 or fewer matched seeds, a result at the paired test's smallest possible p counts as significant (before, it said `skip` when one config won every seed).

## 0.1.0

First release: the skill, `mw.py` with `new`, `lock`, `manifest write|verify|diff`, `compare` and `repro`, the eval suite, unit tests and a leak test.
