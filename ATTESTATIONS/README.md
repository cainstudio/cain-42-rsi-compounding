# Independent reproduction attestations

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

Current external reproduction count: **0**.

A reproduction attestation is a reviewer's signed statement that they ran a
study's verifier and recomputed the headline contrast from the raw rows without
using CAIN's evaluator. A Merkle root proves integrity, not truth; an attestation
is evidence of independent execution, not a guarantee of correctness.

## Submit

1. Open a `Reproduction attempt` issue.
2. Add a `TEMPLATE.json`-shaped file under `ATTESTATIONS/<study>/<reviewer>-<date>.json`.
3. Include the commit/release, verifier output, recomputed effect, CI/MDE, and verdict.

Attestations are published unchanged. A failed reproduction is preserved with the
same visibility as a successful one.
