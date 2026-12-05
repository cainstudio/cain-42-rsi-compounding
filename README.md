# CAIN-42 — recursive intelligence compounding evidence

**Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED

This is the canonical index for the December 2026 RSI compounding campaign.
It separates three operational conditions and reports exactly which ones are
demonstrated, with raw data, verifiers, manifests and Merkle roots.

## The decisive public statement

> **CAIN-42 now has decision-grade evidence of compounding adaptation and
> compounding synthesis in constructed worlds — and no independent
> reproduction. AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED.**

## Conditions

| Condition | Status | Evidence |
|---|---|---|
| Open-ended synthesis | **CONFIRMED** | KSR-52: +0.1375, MDE 0.0416, 20/20 seeds |
| Non-stationary adaptation | **DEMONSTRATED** | KSR-46: 3.011->0.007; KSR-47 HMM: 2.279->0.353 (large effect, not SESOI-powered) |
| Sample efficiency | **DEMONSTRATED** | KSR-47: trials 2.30->0.23 at matched compute |

## Studies

| Study | Result |
|---|---|
| [KSR-43](https://github.com/cainstudio/cain-42-ksr43-compositional-compounding) | Two consecutive decision-grade descendant improvements: G1 vs G0 +0. |
| [KSR-44](https://github.com/cainstudio/cain-42-ksr44-five-operator-chain) | Four consecutive decision-grade descendant improvements: +0. |
| [KSR-45](https://github.com/cainstudio/cain-42-ksr45-memory-chain) | Five consecutive decision-grade steps; memory step +0. |
| [KSR-46](https://github.com/cainstudio/cain-42-ksr46-nonstationary-chain) | CHAIN regret 3. |
| [KSR-47](https://github.com/cainstudio/cain-42-ksr47-hmm-adaptation) | CHAIN regret 2. |
| [KSR-52](https://github.com/cainstudio/cain-42-ksr52-corpus-synthesis) | Chain 0. |
| [KSR-48/49/50/51 synthesis nulls](https://github.com/cainstudio/cain-42-ksr48-51-synthesis-nulls) | Four mechanisms fail to beat equal-compute uniform search. |

Additional context:
- KSR-43/44/45 are **compositional acquisition** on a declared operator space:
  real, but not the three conditions above.
- KSR-48/49/50/51 are preserved synthesis nulls.
- KSR-52 is the first decision-grade open-ended synthesis result.

## Reproduce

Each evidence repository contains its core data, a standalone
`verify_offline.py` (no CAIN imports), a manifest and a Merkle root. The engine
repository contains the self-contained KSR-46/47/52 runs:

- Engine: https://github.com/cainstudio/cain-42-compounding-engine

## What is not claimed

- AGI, established RSI, or Level E.
- External reproduction (0).
- A general-domain synthesis claim; KSR-52 uses a constructed boolean DSL with a
  shared motif distribution.

## For RSI scientists

Start with the three condition rows, then inspect the KSR-47 and KSR-52 raw
data and verifiers. The strongest falsification target is the KSR-47
large-effect contrast (MDE > SESOI) and the KSR-52 corpus/held-out motif
distribution. Reproduction instructions are in each repo.


## New mechanism — sparse linear+pairwise representation (KSR-64)

The linear/synergy trade-off is **closed**: one sparse group-lasso over
[linear, pairwise] terms ties linear on linear tasks (-0.0006), captures synergy
(+1.0196 over linear), and gains on mixed tasks (+0.3927). Stratified effect
**+0.4706**, 95% CI [0.4421, 0.4991], **MDE 0.0407**, n=180, CONFIRMED.

- Repository: https://github.com/cainstudio/cain-42-ksr61-sparse-representation
- Power progression: KSR-61 pooled MDE 0.1420; KSR-62 0.0510; KSR-63 0.0506; KSR-64 0.0407.

## Complete raw archive

All new raw evidence, code, scripts, reports, exploratory runs and nulls for
**KSR-38 through KSR-60** are preserved in one archive repository:

- https://github.com/cainstudio/cain-42-rsi-evidence-archive
- 636 files; `MANIFEST.json` and Merkle root.
- Excludes secrets, private salts, keys, database stores and pickles.
- The curated repositories above remain the verified summaries; the archive is the raw record.
