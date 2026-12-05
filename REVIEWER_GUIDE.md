# Reviewer guide — how to falsify these claims

## Fast path
1. Read `STATUS.md` and the three condition rows in `README.md`.
2. Open KSR-47 and KSR-52. Run the repo's `verify_offline.py` without importing CAIN.
3. Recompute the headline contrasts from the raw rows; the verifiers do this and include a tamper test.

## Strongest falsification targets
- **KSR-47:** the large-effect HMM contrast is **not SESOI-powered** (MDE > 0.05). Try a different transition matrix, block length, or seed set.
- **KSR-52:** the corpus and held-out targets share a motif distribution. Try a disjoint motif set; the advantage should shrink or vanish.
- **KSR-43/44/45:** the operator components are declared. A uniform search at equal compute is the correct control.

## What would change the public status
An independent party reproducing KSR-47 and KSR-52 without CAIN's evaluator. Until then the status remains:
**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED.**
