mlwright is an agent plugin for machine learning results that someone else can check. When a question comes up such as "a colleague says model B beats A, can we ship B?", the skill runs both sides on several seeds, writes a manifest for every run, compares the arms with an interval and a paired test, and ends in a verdict: `adopt`, `adopt-partly`, `skip` or `inconclusive`. It also turns a paper reproduction into a claimed-versus-got table with a stated tolerance.

Models already know the ML method. What they skip, unless something makes them, is running the seeds and leaving records. mlwright makes both the default.

The current release is 0.1.4.

## What is in it

- The `mlwright` skill: the rules (run the seeds, a manifest behind every number, the holdout is used once, a reproduction states its tolerance, never one number) and the flow from spec to report.
- `mw.py`, a standard-library Python script with six verbs: `new`, `lock`, `manifest write|verify|diff`, `run`, `compare` and `repro`. Every verb prints JSON with `findings` and a `hint`.

## Pages

- [Getting started](Getting-Started): install, then a first comparison end to end.
- [mw.py reference](Mw-Py-Reference): every verb, its options, its exit codes and its finding codes.
- [Recipes](Recipes): is B better than A, reproduce a paper, why a rerun differs, a run done by hand.
- [FAQ](FAQ): when the skill loads, why five seeds still says p = 0.0625, what `no-git` means.
- [Versions](Versions): what changed in each release.
- [Development](Development): tests, the leak test, the eval cases.
- [Command list](Command-List): every command of `mw.py` 0.1.12 with its options, from the tool's own help.

## What it is not for

Training and fine-tuning mechanics (trainwright), data profiling and splits (datawright), and judging other people's papers (science-study-evaluator).
