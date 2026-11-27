# CrakBox notes: a partial one-head fix for a long-addition bug in Qwen3.6

**In short:** an open AI model, Qwen3.6, gets long additions wrong: on 24-digit sums it often adds the second number shifted to the right. Using CrakBox, the study traced part of this to one "attention head" (a small part of the model that decides which earlier words to look at), which loses track of where the first number ends. A small edit to that one head raised accuracy on 300 new sums from 61% to 82%, and moved none of 13 other tasks by more than 2 standard errors (largest: +0.07 on 32-digit sums). It is a partial fix: some errors remain.

"Fresh items" below are new sums the edit was never tuned on. "Practice items" are the 100 sums used while building and tuning the edit (32 of them were used to construct it). "The write-up" is `add24_N313_reading.md`.

CrakBox is my tool for reading and editing the neurons of a neural network. It does three things:
- It records what each neuron responds to.
- It splits a neuron's input into exact parts, to show which earlier neurons and attention heads feed it.
- It makes small, reversible weight edits, and measures their effect on fresh items and on ordinary text.

The CrakBox code is in a private repo. This repo publishes one study made with it, with its raw result files.

Credit: I chose the questions, directed the work and checked the results. Claude (Opus) sessions built most of the tools, ran the analysis and recorded the methods. The setup log's first sessions (`LOG-2026-11-11-setup.md`) used a cruder recipe that scales the most influential neurons; on 24-digit sums one session's edit reached +0.263 (SE 0.033) on 300 unseen sums. This study instead traced the cause and edited one head. The comparison row below is a separate edit of that cruder kind, on 15 neurons.

## Result

On 300 fresh 24-digit additions, Qwen3.6-35B-A3B (a mixture-of-experts model, 3B parameters active) scores 0.61.
After a rank-one edit to the query weights of one attention head, it scores 0.82: a gain of +0.217 (standard error 0.026).

| Check (edit at strength 0.3) | Result | File |
|---|---|---|
| 300 fresh 24-digit additions | 0.61 → 0.82 (+0.217, SE 0.026) | `raw/fix1_ruler.json` |
| The other 13 tasks in the check, including sums of other lengths (15, 18 and 32 digits), sorting and reversal | all within 2 SE of 0 | `raw/fix1_ruler.json` |
| Drift on ordinary text (wikitext-2, 9,598 tokens) | mean KL 0.00035, top guess changed on 0.55% | `raw/fix1_ruler.json` |
| For comparison: a cruder edit that scales 15 neurons | a similar gain on fresh 24-digit sums (+0.237, SE 0.032), but it breaks 32-digit sums (-0.32, SE 0.063) and changes ordinary text far more (KL 0.0127; top guess changed on 4.8%) | drift: `raw/drift_reference.json`; gains: the write-up |

KL = how far the model's next-token probabilities move. SE = standard error.

Controls, on the 100 practice items (32 of them were used to build the edit; baseline 0.51):

| Edit | Gain |
|---|---|
| The fix at strength 0.15 / 0.3 / 0.6 | +0.23 / +0.24 / +0.20. The gain levels off, so the exact strength matters little. (0.3 was chosen from a first trial run, and the explanation came afterwards. The 0.3 figure is from the write-up; the others are in `raw/fix1_ruler.json`.) |
| Random direction of the same size (two seeds) | +0.04 / -0.03 |
| The fix reversed | -0.13 |

## How the bug was found

1. **The error.** 38 of 49 wrong answers add the second number shifted right, mostly by one 3-digit group.
2. **The neuron.** One neuron (layer 23, expert 169, neuron 313) answers "is the first number longer than the second?". At the "?", its value is -1.03 on shifted items against -0.35 on right ones (AUC 0.85 for telling wrong answers from right ones: 1 = perfect separation).
3. **One cause upstream.** Attention head 15 of layer 23 should find the "+" that ends the first number. On long numbers, digits 18-19 score almost as high as the "+", so the head reads the wrong place. The neuron's activation is 1.43 units higher on wrong items than on right ones; this head's layer accounts for 0.40 of that difference. Other parts carry the rest (a layer-22 neuron, and attention in layers 11 and 21).
4. **The fix** ("Fix 1" in the write-up). The edit makes head 15 prefer the real end marker. Its weight on "+" goes from 0.44 to 0.97 on equal-length 24-digit sums, and from 0.32 to 0.95 on 32-digit sums (`raw/fix1_mechanism.json`). On the practice items, 21 of 38 shifted errors turn right and 1 of 51 right items breaks.

## Limits, as the study records them

- Simply switching the neuron off gives a smaller gain (+0.17, against +0.24, on practice items only; it was not run on fresh items) but changes ordinary text even less. So on side effects, this fix is not the best option.
- Long sums of unequal length stay at 2 of 64 right, with or without the fix.
- 17 of the 38 shifted errors remain. Their false "longer" comes from the other parts in step 3.
- The edit itself and the 300-item test set are not published here, so the main number cannot be re-run from this repo alone.
- The write-up's Fix 1 table gives other "before" values for head 15's weight on "+" (0.56 at 24 digits, 0.19 at 32), from a different small set of prompts; this README uses `raw/fix1_mechanism.json`.
- A second fix ("Fix 2" in the write-up), aimed at the neuron's own rule, missed the pass mark written before it ran. The prediction and the decision rule are in `raw/fix2_prediction.json` and `raw/fix2_decision_rule.md`.

## Files

| File | What it is |
|---|---|
| `add24_N313_reading.md` | The full study (2026-11-12 and 13), as written during the work |
| `LOG-2026-11-11-setup.md` | The CrakBox log entry that sets up the lab on Qwen3.6-35B-A3B, with task baselines |
| `raw/` | The result files the study cites. The figures 38/49, 21/38, 17/38, AUC 0.85 and the +0.40/+1.43 split come from raw files that stay in the private repo, as do the other files the write-up names (step1, step3, u2 and u4-u7, and the fix2 premise, info, item and grid files). |
