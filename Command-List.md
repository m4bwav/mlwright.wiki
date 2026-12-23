<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `mw.py` 0.1.12, printed from the tool's own help.

| command | what it does |
|---|---|
| [`new`](#new) | experiment folder + spec.json |
| [`lock`](#lock) | stamp spec.json sha256 |
| [`manifest`](#manifest) | write \| verify \| diff run manifests |
| [`run`](#run) | run a command per seed and write a manifest each |
| [`compare`](#compare) | compare arms across seeds |
| [`curve`](#curve) | best-so-far score vs compute per arm, crossovers, iso-score efficiency |
| [`repro`](#repro) | claimed vs got with tolerance or a per-seed prediction interval |

## Options for every command

```text
usage: mw.py [-h] [--json] {new,lock,manifest,run,compare,curve,repro} ...

mw.py: experiment records for ML work. Python 3.9+, standard library only.

positional arguments:
  {new,lock,manifest,run,compare,curve,repro}
    new                 experiment folder + spec.json
    lock                stamp spec.json sha256
    manifest            write | verify | diff run manifests
    run                 run a command per seed and write a manifest each
    compare             compare arms across seeds
    curve               best-so-far score vs compute per arm, crossovers, iso-score efficiency
    repro               claimed vs got with tolerance or a per-seed prediction interval

options:
  -h, --help            show this help message and exit
  --json                JSON output (the default and only format)
```

## new

Experiment folder + spec.json

<details><summary>Usage and options</summary>

```text
usage: mw.py new [-h] --question QUESTION dir

positional arguments:
  dir

options:
  -h, --help           show this help message and exit
  --question QUESTION
```

</details>

## lock

Stamp spec.json sha256

<details><summary>Usage and options</summary>

```text
usage: mw.py lock [-h] dir

positional arguments:
  dir

options:
  -h, --help  show this help message and exit
```

</details>

## manifest

Write \| verify \| diff run manifests

<details><summary>Usage and options</summary>

```text
usage: mw.py manifest [-h] {write,verify,diff} ...

positional arguments:
  {write,verify,diff}
    write              record one run: command, config and data hashes, seed, metrics, commit
    verify             hash config and data again and compare the commit; exit 1 when something
                       moved
    diff               what differs between two runs

options:
  -h, --help           show this help message and exit
```

</details>

## run

Run a command per seed and write a manifest each

<details><summary>Usage and options</summary>

```text
usage: mw.py run [-h] --arm ARM --seeds SEEDS --metric METRIC [METRIC ...] --out OUT
                 [--config CONFIG] [--data [DATA ...]] [--repo REPO] [--allow-dirty] [--force]
                 [--stop-when-settled] [--baseline-dir BASELINE_DIR] [--baseline BASELINE]
                 [--looks LOOKS] [--alpha ALPHA] [--margin MARGIN]
                 ...

positional arguments:
  command               -- CMD with {seed}

options:
  -h, --help            show this help message and exit
  --arm ARM
  --seeds SEEDS         0-4 or 0,1,2
  --metric METRIC [METRIC ...]
                        metric name(s) to read from the output
  --out OUT             folder for the manifests, e.g. exp/<slug>/runs
  --config CONFIG
  --data [DATA ...]
  --repo REPO
  --allow-dirty
  --force
  --stop-when-settled   at the fixed looks only, stop once the t-interval of the paired difference
                        vs --baseline excludes 0 (or lies inside +-margin). Each look uses
                        alpha/number_of_looks (Bonferroni), so the chance of a false stop over all
                        looks stays at most alpha
  --baseline-dir BASELINE_DIR
                        folder with the baseline arm's manifests (same seeds, already run)
  --baseline BASELINE   baseline arm name in --baseline-dir
  --looks LOOKS         seed counts at which to look (fixed in advance; the full count is always
                        the last look). Default 3,5,10
  --alpha ALPHA         overall error rate, split across looks
  --margin MARGIN       no-difference margin: stop 'equivalent' when the interval is inside it
```

</details>

## compare

Compare arms across seeds

<details><summary>Usage and options</summary>

```text
usage: mw.py compare [-h] --metric METRIC [--baseline BASELINE] [--noise-arm NOISE_ARM]
                     [--max-sd-ratio MAX_SD_RATIO] [--min-effect MIN_EFFECT] [--lower-better]
                     [--alpha ALPHA] [--seed SEED] [--boot BOOT] [--perm PERM]
                     inputs [inputs ...]

positional arguments:
  inputs                manifests or a runs.json list of {arm, seed, metrics}

options:
  -h, --help            show this help message and exit
  --metric METRIC
  --baseline BASELINE   baseline arm name (default: first arm seen)
  --noise-arm NOISE_ARM
                        arm that reran the baseline with no change (noise floor)
  --max-sd-ratio MAX_SD_RATIO
                        flag variance-up when candidate sd / baseline sd reaches this (default
                        1.5)
  --min-effect MIN_EFFECT
                        smallest gain worth acting on (default: spec.json)
  --lower-better
  --alpha ALPHA
  --seed SEED           seed for bootstrap and permutation
  --boot BOOT
  --perm PERM
```

</details>

## curve

Best-so-far score vs compute per arm, crossovers, iso-score efficiency

<details><summary>Usage and options</summary>

```text
usage: mw.py curve [-h] --metric METRIC --cost-key COST_KEY [--baseline BASELINE]
                   [--budgets BUDGETS] [--points POINTS] [--lower-better]
                   inputs [inputs ...]

positional arguments:
  inputs               manifests or JSON lists of {arm, seed, step, <cost>, <metric>}

options:
  -h, --help           show this help message and exit
  --metric METRIC
  --cost-key COST_KEY  compute spent by each record (calls, tokens, GPU s); cumulated per seed
  --baseline BASELINE  the IID best-of-n arm
  --budgets BUDGETS    comma list of budgets (default: log-spaced up to the smallest arm max)
  --points POINTS
  --lower-better
```

</details>

## repro

Claimed vs got with tolerance or a per-seed prediction interval

<details><summary>Usage and options</summary>

```text
usage: mw.py repro [-h] [--tol TOL] [--level LEVEL] [--lower-better LOWER_BETTER] claims got

positional arguments:
  claims
  got

options:
  -h, --help            show this help message and exit
  --tol TOL             relative tolerance (integers must match exactly); with per-seed lists, the
                        floor on the interval half-width as a fraction of |seed mean|
  --level LEVEL         prediction interval level for per-seed lists
  --lower-better LOWER_BETTER
                        comma list of metrics where lower is better (default: guessed from names
                        such as mae, rmse, loss, error)
```

</details>

## manifest write

Record one run: command, config and data hashes, seed, metrics, commit

<details><summary>Usage and options</summary>

```text
usage: mw.py manifest write [-h] --cmd CMD [--config CONFIG] --seed SEED [--data [DATA ...]]
                            [--metric [METRIC ...]] --out OUT [--arm ARM] [--id ID]
                            [--status STATUS] [--repo REPO] [--allow-dirty] [--force]
                            [--abs-paths]

options:
  -h, --help            show this help message and exit
  --cmd CMD             the exact command that produced the run
  --config CONFIG       config file to hash (optional; files named in --cmd are hashed anyway)
  --seed SEED
  --data [DATA ...]
  --metric [METRIC ...]
                        k=v pairs
  --out OUT             runs/<id>.json
  --arm ARM             arm label for compare (baseline, candidate, noise)
  --id ID
  --status STATUS
  --repo REPO           git repo of the code (default: cwd)
  --allow-dirty
  --force               overwrite an existing manifest
  --abs-paths           record the absolute repo path (off: keeps manifests shareable)
```

</details>

## manifest verify

Hash config and data again and compare the commit; exit 1 when something moved

<details><summary>Usage and options</summary>

```text
usage: mw.py manifest verify [-h] [--base BASE] [--repo REPO] manifest

positional arguments:
  manifest

options:
  -h, --help   show this help message and exit
  --base BASE  folder relative paths resolve from (default: cwd)
  --repo REPO
```

</details>

## manifest diff

What differs between two runs

<details><summary>Usage and options</summary>

```text
usage: mw.py manifest diff [-h] a b

positional arguments:
  a
  b

options:
  -h, --help  show this help message and exit
```

</details>
