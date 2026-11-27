# add24, neuron L23_E169_N313: reading (2026-11-12)

Raw files: `tools/qwen36/fairtest/step1_*`, `step3_*`, `u1_*`, `u2_*`, `u3_*`, `u4_*`.

## The task's bug

38 of 49 wrong add24 answers are a + (b shifted right), mostly by 3 digits (25 of 38). 42 of 49 go wrong at the first answer digit.

## N313's one job (measured)

At the "?" after the second number, N313's gate says "the first number has MORE digits than the second" (`u1_lengths_L23_E169_N313.json`, 3 random draws per cell):

| | first shorter | equal | first longer |
|---|---|---|---|
| gate | about -0.4 (off) | rises with length: -0.7 (8), +0.6 (12), +0.3 (16), +0.7 (20), +1.1 (24), +1.9 (28), +2.5 (32) | about +4 (on) |
| value | about 0 | 0 up to 20 digits, -0.3 (24), -0.6 (28), -1.0 (32) | -0.3 to -1.2 |

Both poles: positive gate = "first longer", negative gate = "first not longer". The up lane is negative almost everywhere, so the value is negative when the gate is on.

## What its value does (measured)

`u3_sweep_L23_E169_N313.json`, 30 right and 30 shifted add24 items, N313 at "?" multiplied by f, full answers:

| f | right items | shifted items |
|---|---|---|
| 1 (no patch) | 30 true sum | 8 b>>3, 5 b>>2, 2 b>>1, 15 other |
| 0 | 30 true sum | **8 true sum**, 5 b>>3, 1 b>>2, 1 b>>1, 15 other |
| 0.5 | 30 true sum | 2 true sum |
| 2 | 26 true sum, **3 b>>3** | |
| 3 | 23 true sum, **3 b>>3** | |

So its value pushes "shift the second number right by one 3-digit group". That is the right move when the first number really is longer by about 3 digits.

## The bug's location (measured)

- N313's value at "?" over 100 items: right -0.35 (SE 0.04), shifted -1.03 (SE 0.07); AUC 0.85 for wrong; all 18 items below -1.0 are wrong.
- Patch at "?" only (factor 0): +4.65 logits (SE 0.45) toward the right first digit on shifted items. Other positions: about 0 (last digit of b: +0.63).
- Input contrast, wrong minus right, exact: gate +1.43 = layer 23 attention +0.40, L22_E98_N198 +0.22, layer 21 attention +0.19, ...
- Layer 23, head 15 carries the attention part (gate +0.84 wrong, +0.49 right). On right items it mostly reads the "+" (end of the first number). On wrong items it mostly reads digits 18 and 19 of the first number.
- Equal lengths, 6 draws each (`u4_head15_equal_lengths.json`): head 15's weight on "+" falls from 0.43 (16 digits) to 0.13 (32 digits). Its weight on digits of the first number rises from 0.18 to 0.47. For 24, 28 and 32 digits it reads near the same absolute place, about the 20th digit of the first number.

## Working reading (superseded by the sections below)

N313 is a length comparator. Head 15 finds where the first number is relative to the second. Beyond about 20 digits head 15 does not reach the "+" and reads digits of the first number instead. That reads as "the first number is still going", so N313 says "first longer" on equal lengths, and Qwen shifts b by one group. The faulty part is in the caller (head 15's look-back), not N313's threshold. Next: read head 15's query and key over positions.

## Why head 15 lands on digit 19 (measured, `u5_*`, `u6_*`, `u7_*`)

- Head 15's score profile over the first number's digits (`qk_split`, exact). Equal lengths: "+" always scores highest, but its lead over the best digit shrinks: +2.3 (16 digits), +2.1 (20), +1.6 (24), +1.2 (28), +1.1 (32). From 24 digits on, the best digit is always digit 18 or 19. At 16 and 20 digits the best digit is far behind (digit 0 or 1).
- So digits 18 and 19 of a long number carry a false "end of number" key. It is the sum of many small parts (layers 14, 21 and 22 MLPs, no neuron over 0.45). There is no single key-side line to cut.

## Fix 1: head 15 prefers the real end marker (`fix1_*`)

Edit kind `head_prefer`: a rank-one change to layer 23 head 15's query rows only (one head, 256 x 2048 weights). At queries like the "?" of add24, the query moves along the content-only (unrotated) key direction "+" minus digits 17 to 20. Built from 32 practice items.

| Equal lengths | head 15 weight on "+", before | after (amount 0.3) |
|---|---|---|
| 24 | 0.56 | 0.95 |
| 28 | 0.23 | 0.97 |
| 32 | 0.19 | 0.95 |

N313's comparator job is kept: "first longer" stays +3.6 to +4.2, "first shorter" about 0. Its false "longer" on equal lengths drops only a little (24: +1.19 to +0.86). The rest comes mostly from L22_E98_N198 (+0.37 of +2.0 between equal 24 and equal 16), then attention of layers 11, 21, 23.

add24 practice items (100, of which 32 built the edit): 0.51 to 0.75, gain +0.24 (SE 0.045), 26 items changed. Fresh items, controls and damage: `fix1_ruler.json`.

## Fix 1 on the full ruler (`fix1_ruler.json`, `fix1_mechanism.json`, `drift_reference.json`)

| Measure | Fix 1 (amount 0.3) | Steering, 15 neurons | N313 = 0 |
|---|---|---|---|
| add24, 300 fresh items (seed 777) | +0.217 (SE 0.026) | +0.237 (SE 0.032) | +0.17 (seen, SE 0.04) |
| add32 | +0.07 (SE 0.038) | -0.32 (SE 0.063) | +0.09 (seen) |
| add15 / add18 | +0.01 / 0.00 | +0.02 / 0.00 | |
| 10 other families | all within 2 SE of 0 | all within 2 SE of 0 | |
| drift on wikitext: mean KL / top guess changed | 0.00035 / 0.55% | 0.0127 / 4.8% | 0.000002 / 0.0% |

Controls on practice items: random direction of the same size +0.04 and -0.03 (two seeds); reversed -0.13; amount 0.15 +0.23; 0.3 +0.24; 0.6 +0.20.

## Why this fix, with these numbers, works

1. Head 15 must find the end of the first number. Its query at "?" scores "+" highest, but on long numbers digits 18-19 score almost as high (lead of "+" over the best digit: +1.85 at 16 digits, +1.43 at 24, +0.84 at 32, n=4 each). Softmax then splits the attention. At 20 digits two runs of 4 prompts disagree (+2.06 and -0.45), so the lead is not a smooth function of length there.
2. The edit adds score to "+" against those digits, in proportion to the amount: about +16 points per unit amount (24 digits: +1.43, +3.49, +5.07, +6.49 at 0, 0.1, 0.2, 0.3).
3. The head's weight on "+" saturates at about 0.95 once the lead is about 5 points. That needs amount 0.2 at 24 and 32 digits. So any amount from about 0.15 to 0.3 should give the full gain, and more should add nothing. The dose sweep shows exactly this plateau (+0.23, +0.24, +0.20).
4. The edit fixes the error kind the mechanism predicts: 21 of 38 "second number shifted" errors turn right. 3 of 8 unclear errors turn right, 1 of 3 later slips, and 1 of 51 right items breaks.
5. It keeps the comparator's real job: "first longer" stays on (+3.6 to +4.2), "first shorter" off.

The amount 0.3 was picked from a first sweep, and this account came after it. By this account the smallest amount that does the job is 0.2; amounts 0.05 and 0.1 test it (`fix1_gaps.json`). The 17 shifted errors that remain still get a false "first longer" from L22_E98_N198 and from attention in layers 11 and 21 (fix 2, not done).

## Gap checks (`fix1_gaps.json`)

**Dose below the plateau.** The gain follows head 15's weight on "+" (24 digits, from `fix1_mechanism.json`) and stops where that weight saturates:

| amount | head 15 weight on "+" (24 digits) | add24 practice gain |
|---|---|---|
| 0 | 0.44 | 0 |
| 0.05 | (not measured) | +0.08 (SE 0.031) |
| 0.1 | 0.81 | +0.18 (SE 0.043) |
| 0.15 | | +0.23 (SE 0.045) |
| 0.2 | 0.94 | |
| 0.3 | 0.97 | +0.24 (SE 0.045) |
| 0.6 | | +0.20 (SE 0.049) |

**The path to the answer.** N313 at "?" falls more on the items the fix turns right (value -0.93 to -0.57) than on the items that stay wrong (-0.93 to -0.70). Both groups start at the same value. Of the 17 items that N313 = 0 turns right, 15 are among the 25 the fix turns right. The fix plus N313 = 0 turns 33 right (gain +0.32, SE 0.049). So the fix acts partly through N313 and partly through other readers of head 15 (10 items that N313 = 0 does not fix). The remaining false "longer" in N313 still costs about 8 items.

**Unequal lengths.** Qwen gets almost no long sums of unequal length right (2 of 64 with no edit, 2 of 64 with the fix; 8 each of 24+20, 28+24, 24+16, 32+24, 20+24, 24+28, 16+24, 24+32). The fix breaks nothing there, but the baseline is at the floor, so this is weak evidence for "keeps the job". It is also a separate, large bug for later.

**Against the plan's pass mark.** The plan set the pass mark against N313 = 0: similar gain, smaller footprint and drift, no add32 loss. Fix 1 has a larger practice gain (+0.24 against +0.17) and the same add32 direction (+0.07, +0.09 seen). It has MORE drift than N313 = 0 (KL 0.00035 against 0.000002), because N313 is almost never active on ordinary text. N313 = 0 was not run on fresh items. So fix 1 does not beat N313 = 0 on drift. It beats steering on transfer and drift.

## N313 read as an argument, fix 2 (2026-11-13)

Files: `fix2_prediction.json` (written 02:02,
before any run), `fix2_decision_rule.md` (02:08), `fix2_premises.json`, `fix2_info.json`, `fix2_items.json`, `fix2_grid.json`.
Note: the prediction and the `gate_rule` op were written before the step-1 reading ran.

**The argument.** Premise: "the first number has more digits". Rule: gate about +4 if longer, about -0.25 if not.
Off the diagonal the rule is clean (`offdiag` contrast: long minus short, gate difference -0.001). On equal lengths
the gate rises with length, and the right rule says "not longer" at every length.

**Step 1: which premises carry the flaw** (exact split, 24 against 24 texts each):

| Part | `total` (long equal minus short equal) | `legit` (longer minus equal, same lengths) |
|---|---|---|
| all parts | +1.74 | +3.02 |
| L23.mix (head 15's layer) | +0.41 | +0.46 |
| L22_E98_N198 | +0.23 | +0.24 |
| L11.mix | +0.17 | +0.27 |

By the decision rule written before the run: the top parts of the flaw are the same parts that carry the real
"first longer" premise. So the premises themselves report a false "longer" on long equal numbers. N313's rule does
not count an irrelevant true fact. The fix belongs upstream (as fix 1 did for head 15), and `gate_rule` is a
comparison arm. The flaw is spread out: the top 3 parts carry 0.81 of 1.74.

**`gate_rule` as a comparison arm.** Gram condition 1531. The change is 31% of the gate row's size. On the build
groups the stored 16-bit row hits every target within 0.001.

Held-out grid (new digits, 6 draws per cell, mean and SE):

| Cell | no edit | gate_rule | reversed | random |
|---|---|---|---|---|
| 10+10 | -0.39 | -0.62 (0.08) | -0.16 | -0.51 |
| 14+14 | +0.24 | -0.52 (0.05) | +1.01 | +0.21 |
| 18+18 | +0.25 | -0.83 (0.08) | +1.32 | +0.21 |
| 22+22 | +0.39 | -0.75 (0.06) | +1.53 | +0.32 |
| 26+26 | +2.14 | +0.73 (0.42) | +3.55 | +2.16 |
| 30+30 | +2.39 | +0.53 (0.36) | +4.26 | +2.32 |
| longer by 4 (4 cells) | +3.6 to +4.0 | within 0.13 of no edit | within 0.15 | within 0.14 |
| shorter by 4 (3 cells) | -0.05 to +0.37 | within 0.14 | within 0.17 | within 0.17 |

Against the prediction: equal cells "within 0.35 of -0.25" misses on 5 of 6 held-out cells (the plan's mark, 2 SE,
misses on all 6). Short cells overshoot to "more off", and long cells stay on (+0.5 to +0.7). The longer and
shorter cells hold. The reversed edit moves the equal cells up, as predicted. The random edit stays within 0.17.

Real seen add24 items at "?" (no edit reproduces the saved split: wrong +2.57, right +1.44):

| | wrong items (49) | right items (51) |
|---|---|---|
| no edit | +2.57, 48 above 0.5 | +1.44, 46 above 0.5 |
| gate_rule | +0.69, 28 above 0.5 | -0.29, 2 above 0.5 |

So a fix of cell means leaves 28 of 49 wrong items with the gate on. At 24 to 32 digits the gate's spread between
draws is large (SD about 1 to 1.3), so the false "longer" depends on the digits, not only on the length. This fits
fix 1: head 15 lands on digits 18-19 by their content.

**Reading.** The pass mark misses. By the plan this names a gap in the tools: the fit on 6-draw cell means, and an
edit kind at the wrong place. The step-1 reading says where: the premises. Next: read L22_E98_N198 as an argument
(what it says, and why it says "longer" on long equal numbers), then L11 attention, with the same order: argument,
flawed step, derived fix, written prediction, one run. The ruler was not run for `gate_rule`.
