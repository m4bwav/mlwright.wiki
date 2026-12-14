`mw.py` lives at `skills/mlwright/scripts/mw.py`. It needs Python 3.9 or later and nothing else.

```sh
python skills/mlwright/scripts/mw.py <verb> [options]
```

Every verb prints JSON with `ok`, `findings` (each with `code`, `level` and `hint`) and usually a `hint` for the next step.

## Exit codes

| code | meaning |
|---|---|
| 0 | ok |
| 1 | drift or a failed check (`manifest verify` found a change, `repro` has a failing row) |
| 2 | refused (bad input, too few seeds, incomplete spec, no claims) |

## new

```sh
python skills/mlwright/scripts/mw.py new exp/lr-sweep --question "does lr 0.05 beat 0.1?"
```

Makes the folder and a `spec.json` with empty `hypothesis`, `baseline`, `changed_variable`, `controls`, `metrics`, `holdout` (`path`, `source_family`, `used`) and `min_effect`, plus the question and a creation time.

## lock

```sh
python skills/mlwright/scripts/mw.py lock exp/lr-sweep
```

Stamps the spec's sha256. It refuses (exit 2, `spec-incomplete`) while any of `hypothesis`, `baseline`, `changed_variable`, `controls`, `metrics` or `holdout.path` is empty. After a lock, later commands warn `spec-changed` if the spec is edited.

## run

```sh
python skills/mlwright/scripts/mw.py run --arm ARM --seeds 0-4 --metric NAME [NAME ...] --out FOLDER [--config FILE] [--data FILE ...] [--repo DIR] [--allow-dirty] [--force] -- COMMAND with {seed}
```

Runs the command once per seed, with `{seed}` replaced, and writes one manifest per seed as `FOLDER/ARM-sSEED.json`.

- `--seeds` takes a range (`0-4`) or a list (`0,1,2`).
- The metric is read from the command's output: the last JSON line holding the name, else the last `name=value` or `name: value`.
- Outside git it still writes the manifests, with a `no-git` warning; inside git with uncommitted changes it refuses (`dirty-tree`) unless `--allow-dirty`.
- Refusals: `no-command`, `no-seed-slot` (no `{seed}` in the command), `bad-seeds`, `run-failed` (the command exited non-zero, with its stderr), `no-metric` (the metric was not in the output, with its stdout).

One seed of a run outside git:

```text
    {
      "seed": 0,
      "manifest": "exp/lr-sweep/runs\\baseline-s0.json",
      "id": "baseline-s0",
      "metrics": {
        "auc": 0.8069
      }
    },
```

The backslash in the manifest path is how it prints on Windows.

## manifest write

```sh
python skills/mlwright/scripts/mw.py manifest write --cmd "python train.py --lr 0.1 --seed 3" --config cfg.json --seed 3 --metric auc=0.81 --arm baseline --out exp/lr-sweep/hand/s3.json
```

Records one run done by hand: the command, the git commit and dirty flag, hashes of the config, the code named in the command and the data, the seed, the environment and the metrics (`k=v` pairs). `--config` is optional. Other options: `--data FILE ...`, `--id`, `--status`, `--repo`, `--allow-dirty`, `--force` (overwrite an existing manifest), `--abs-paths` (record the absolute repository path; off by default so manifests stay shareable).

## manifest verify

```sh
python skills/mlwright/scripts/mw.py manifest verify exp/lr-sweep/hand/s3.json
```

Re-hashes the config and data and compares the commit. After the config file was edited:

```text
  "findings": [
    {
      "code": "config-changed",
      "level": "error",
      "hint": "config differs from the run; diff it against the commit or rerun and write a new manifest",
      "path": "cfg.json"
    },
    {
      "code": "no-commit",
      "level": "error",
      "hint": "the run pinned no commit; it cannot be rebuilt exactly"
    }
  ],
```

Codes: `config-changed`, `data-changed`, `commit-changed`, `file-missing`, `dirty-run`, `spec-changed`, and `no-commit` for a run written outside git. Exit 1 when any error is found.

## manifest diff

```sh
python skills/mlwright/scripts/mw.py manifest diff exp/lr-sweep/runs/baseline-s0.json exp/lr-sweep/runs/candidate-s0.json
```

Lists the keys that differ between two runs:

```text
  "differences": [
    {
      "key": "arm",
      "a": "baseline",
      "b": "candidate"
    },
    {
      "key": "cmd",
      "a": "python train.py --lr 0.1 --seed 0",
      "b": "python train.py --lr 0.05 --seed 0"
    },
    {
      "key": "metric:auc",
      "a": 0.8069,
      "b": 0.8369
    }
  ],
  "hint": "one input differs; the metric gap is attributable to it (or to seed noise)"
```

## compare

```sh
python skills/mlwright/scripts/mw.py compare INPUTS... --metric NAME [--baseline ARM] [--noise-arm ARM] [--min-effect X] [--lower-better] [--alpha A] [--seed S] [--boot N] [--perm N]
```

Inputs are manifests or a `runs.json` list of `{arm, seed, metrics}` (flagged `no-manifest`). Per arm it gives n, mean, sd, a seeded bootstrap 95% interval and the seeds; then the gap and its interval, a paired sign-flip permutation test on matched seeds, the noise floor (from `--noise-arm`, an arm that reran the baseline with no change) and the verdict.

- `--baseline` defaults to the first arm seen; `--min-effect` defaults to the spec's.
- `adopt`: better, and the interval clears `min_effect`.
- `adopt-partly`: the mean gain reaches `min_effect` but the interval does not.
- `skip`: worse, or real but under `min_effect`, or no gain at 5 or more seeds.
- `inconclusive`: inside the noise floor, or the interval spans 0 with under 5 seeds.

It refuses fewer than 3 runs per arm:

```text
      "code": "too-few-seeds",
      "level": "error",
      "hint": "run more seeds: at least 3 per arm (5 if the result lands near the noise floor); one run per arm cannot separate a change from seed noise",
      "counts": {
        "baseline": 1,
        "candidate": 1
      }
```

With 5 pairs it warns `low-power`, since the smallest possible two-sided p is 0.062 (see the [FAQ](FAQ)).

## repro

```sh
python skills/mlwright/scripts/mw.py repro claims.json got.json --tol 0.005
```

Claimed versus got, one row per number. The tolerance is relative to the claimed value; integers must match exactly. A claims file can be `{name: value}`, `{"claims": [{"name": ..., "value": ...}]}` or `{"metrics": {...}}`; `got.json` can add a `deviations` list (without one, a `no-deviations` warning). With `claims.json` as `{"top1": 76.1, "top5": 92.9, "params_m": 25}` and `got.json` as `{"metrics": {"top1": 75.4, "top5": 92.7, "params_m": 25}, "deviations": [...]}`, `--tol 0.01` passes all three rows and `--tol 0.005` fails `top1` (relative gap 0.009198) and exits 1 with:

```text
  "hint": "not reproduced: report each failing row with the deviations; do not round it to a pass"
}
exit 1
```

A claims file with no numbers is refused (exit 2, `no-claims`); a claim missing from `got.json` is a failing row and a `missing-claims` error.
