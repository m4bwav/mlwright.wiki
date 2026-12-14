## Layout

- `skills/mlwright/SKILL.md`: the skill. `references/method.md` holds the checklists, the leakage list and the stats notes.
- `skills/mlwright/scripts/mw.py`: the script.
- `skills/mlwright/evals/evals.json` and `TESTS.md`: the behaviour cases (M1 to M13), triggers and decoys.
- `tests/`: unit tests for `mw.py` and the leak test.
- `ai-docs/`: design, notes, the A/B proof runs and the log.

## Tests

```sh
python -m unittest discover -s tests
```

The unit tests (24 at 0.1.4) pass in a few seconds. The leak test needs a term list at `~/.mlwright/leak-terms.txt` (or `$MLWRIGHT_HOME/leak-terms.txt`) and fails without one, so a missing list cannot pass silently.

## How the evidence was measured

Headless A/B runs: the bare model against the model with mlwright loaded, three runs per arm, graded from the files written. The README's Evidence table has the counts, including what they do not show: the five value cases also tuned the description, so 13/15 there is in-sample.

## Contributing

Open an issue or a pull request on [m4bwav/mlwright](https://github.com/m4bwav/mlwright). Keep `mw.py` standard-library only, and back a new rule in the skill with an eval case that failed without it.
