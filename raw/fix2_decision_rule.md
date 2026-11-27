# Fix 2: where the fix belongs (written 2026-11-13 02:08, before the step-1 contrast ran)

The prediction (`fix2_prediction.json`, 02:02) and the `gate_rule` op were written before step 1. The step-1
contrast (`fix2_premises.json`) decides whether `gate_rule` is the fix or only a comparison arm.

| Contrast result for a top part of `total` (long equal minus short equal) | Reading | Where the fix goes |
|---|---|---|
| Also large in `legit` (first longer minus equal, same lengths) | The part is the real "longer" premise, and it reports a false "longer" on long equal numbers | Upstream, in that part (like fix 1). `gate_rule` is a comparison arm |
| Small in `legit` | A true fact ("the numbers are long") that the rule should not count | N313's gate row: `gate_rule` is the fix |

Then check that `gate_rule` acts on the named parts: the coupling of N313's gate to the top `total` parts, before
and after the edit. If the change is not concentrated there, the edit is a fit on 18 cell means and does not name
the flawed step.

Before any `check`: `items` (real add24 items at "?", wrong against right, with and without the edit) and `info`
(Gram condition, size of the change, realized means on the stored 16-bit row).
