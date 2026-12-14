Each recipe is what the skill does when asked; you can also run the commands yourself. `mw.py` below means `python skills/mlwright/scripts/mw.py`.

## Is model B better than A?

Run both arms on the same seeds (at least 3, 5 if the gap is near the noise), then compare. The training script must take `--seed` and print the metric as a JSON line or `name=value`.

```sh
python skills/mlwright/scripts/mw.py run --arm base --seeds 0-4 --metric rmse --out exp/b-vs-a/runs -- python fit.py --model a --seed {seed}
python skills/mlwright/scripts/mw.py run --arm plus --seeds 0-4 --metric rmse --out exp/b-vs-a/runs -- python fit.py --model b --seed {seed}
python skills/mlwright/scripts/mw.py compare exp/b-vs-a/runs/*.json --metric rmse --baseline base --lower-better
```

`--lower-better` is for losses and errors. Report the verdict with each arm's mean, interval and n, the test used, and the manifest ids.

## Separate a real gain from seed noise

Add a third arm that reruns the baseline with no change, and name it with `--noise-arm`. A gain inside that no-change spread comes out `inconclusive`.

```sh
python skills/mlwright/scripts/mw.py run --arm rerun --seeds 5-9 --metric auc --out exp/lr-sweep/runs -- python train.py --lr 0.1 --seed {seed}
python skills/mlwright/scripts/mw.py compare exp/lr-sweep/runs/*.json --metric auc --baseline baseline --noise-arm rerun
```

With the toy script from [Getting started](Getting-Started), the rerun arm's spread was 0.0001 and the verdict stayed `adopt`.

## Reproduce a paper

Write the paper's numbers to `claims.json`, yours to `got.json` with a `deviations` list (data version, epochs, hardware, library versions, the upstream code's full commit SHA), and state the tolerance:

```sh
python skills/mlwright/scripts/mw.py repro claims.json got.json --tol 0.01
```

A failing row stays a fail; the hint says not to round it to a pass. See [repro](Mw-Py-Reference#repro) for the file formats.

## Why does the rerun differ?

```sh
python skills/mlwright/scripts/mw.py manifest verify exp/lr-sweep/runs/baseline-s0.json
python skills/mlwright/scripts/mw.py manifest diff exp/lr-sweep/runs/baseline-s0.json exp/lr-sweep/runs/baseline-s1.json
```

`verify` says whether the config, data or commit changed since the run; `diff` lists every key that differs between two runs.

## A run done by hand

```sh
python skills/mlwright/scripts/mw.py manifest write --cmd "python train.py --seed 3" --config config.json --seed 3 --data train.csv test.csv --metric auc=0.871 --arm candidate --out exp/lr-sweep/runs/cand-s3.json
```

Prefer `run` for comparisons: a seed loop in the shell feeding a hand-written `runs.json` is flagged `no-manifest` by `compare`.

## I tuned on the test set

There is no command for this. The skill's rule: a test set you tuned on or chose a variant on is spent. Report its number as optimistic and name a fresh holdout, drawn before the first round, for the final number.
