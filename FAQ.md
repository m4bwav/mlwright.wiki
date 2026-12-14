## When does the skill load?

When the question is whether an ML result holds up: a colleague says model B beats A, a reported metric, a score that jumped, can we ship or switch to this model, how good is it, reproduce this paper, why the rerun differs, "I tuned on the test set". It stays out of fine-tuning, CSV profiling and judging a nutrition study (decoys, 3 of 3). On held-out wording it still misses some prompts; the measured rates are in the README's Evidence table and in [Versions](Versions).

## The candidate won on every seed. Why is p 0.0625?

With 5 matched seeds the exact paired sign-flip test has 32 sign patterns, so the smallest two-sided p is 2/32 = 0.0625. `compare` warns `low-power` and says so. Since 0.1.1, with 5 or fewer matched seeds a result at that smallest p counts as significant, so the verdict can still be `adopt`. Run more seeds if you need p below 0.05.

## Why does `lock` fail right after `new`?

`new` writes an empty spec, and `lock` refuses one (`spec-incomplete`) until `hypothesis`, `baseline`, `changed_variable`, `controls`, `metrics` and `holdout.path` are filled. The README's quick start shows the two commands back to back; fill the spec between them.

## What does `no-git` mean?

The run was not inside a git repository, so no commit is pinned. The manifest is still written, and `manifest verify` reports `no-commit` as an error, since the run cannot be rebuilt exactly. Put the code under git and rerun to clear it.

## Can I compare numbers I already have?

`compare` takes a `runs.json` list of `{arm, seed, metrics}`, but flags it `no-manifest`: those numbers have no record behind them. Rerun through `mw.py run` when you can.

## Does it need numpy or scipy?

No. `mw.py` is standard-library Python, 3.9 or later.

## Where are model cards and split checks?

Not in `mw.py`. Bare runs already did those well in the eval cases, so the skill writes them by hand from the manifests when asked, and sends splits and dedupe to datawright.
