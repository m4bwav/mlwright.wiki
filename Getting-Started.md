## Requirements

Python 3.9 or later. `mw.py` uses the standard library only, so there is nothing to `pip install`. Git is optional: runs outside a git repository still get a manifest, marked `no-git`.

## Install

Claude Code:

```sh
claude plugin marketplace add m4bwav/mlwright
claude plugin install mlwright@mlwright
```

Other agents (Copilot, Codex, Cursor, Gemini CLI): copy the `skills/mlwright` folder of the repository into the agent's skills folder.

## Use it through the agent

Ask the question the way you would ask a colleague: "my colleague says model B beats A by 1.2 points, can we ship B?", "is config B better than A?", "reproduce the numbers in this paper", "why does the rerun differ?". The skill runs both arms with `mw.py run`, compares them with `mw.py compare` and reports the verdict with the numbers and the manifest ids.

## A first comparison by hand

The examples below were run against the v0.1.4 `mw.py` with a toy `train.py` that prints one JSON line such as `{"auc": 0.8069}` per seed. Paths are written relative to the repository root; with the plugin installed, use the `scripts/mw.py` inside the installed skill folder.

1. Make the experiment folder and its spec:

```sh
python skills/mlwright/scripts/mw.py new exp/lr-sweep --question "does lr 0.05 beat 0.1?"
```

2. Fill `exp/lr-sweep/spec.json`. `lock` refuses a spec with empty fields:

```text
{
  "ok": false,
  "findings": [
    {
      "code": "spec-incomplete",
      "level": "error",
      "hint": "fill these before locking",
      "fields": [
        "hypothesis",
        "baseline",
        "changed_variable",
        "controls",
        "metrics",
        "holdout.path"
      ]
    }
  ]
}
exit 2
```

Once `hypothesis`, `baseline`, `changed_variable`, `controls`, `metrics` and `holdout.path` are set, lock it:

```sh
python skills/mlwright/scripts/mw.py lock exp/lr-sweep
```

3. Run each arm on the same seeds:

```sh
python skills/mlwright/scripts/mw.py run --arm baseline --seeds 0-4 --metric auc --out exp/lr-sweep/runs -- python train.py --lr 0.1 --seed {seed}
python skills/mlwright/scripts/mw.py run --arm candidate --seeds 0-4 --metric auc --out exp/lr-sweep/runs -- python train.py --lr 0.05 --seed {seed}
```

Each call writes `baseline-s0.json` to `baseline-s4.json` (and the same for `candidate`) in `exp/lr-sweep/runs`.

4. Compare:

```sh
python skills/mlwright/scripts/mw.py compare exp/lr-sweep/runs/*.json --metric auc --baseline baseline --min-effect 0.01
```

The end of its output:

```text
  "delta": 0.03,
  "delta_ci95": [
    0.03,
    0.03
  ],
  "test": {
    "kind": "paired sign-flip permutation (exact)",
    "matched_seeds": 5,
    "p": 0.0625
  },
  "noise_floor": null,
  "min_effect": 0.01,
  "bootstrap": {
    "resamples": 2000,
    "seed": 0
  },
  "verdict": "adopt",
  "why": "better on auc; CI clears min_effect",
```

The toy script adds exactly 0.03 to every seed, which is why the interval of the gap is a single point. The full output and every option are on the [mw.py reference](Mw-Py-Reference).
