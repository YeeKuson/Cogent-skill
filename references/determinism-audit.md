# Determinism Audit

Use this audit to estimate where competent readers may form different models of important behavior. It is a prioritization aid, not a proof that code is correct.

Score each item `0` missing, `1` partial, or `2` reliable. Mark `N/A` only with a reason.

## 1. Observable purpose

- Entry points and public behavior are discoverable.
- A representative data flow can be traced end to end.
- Important domain terms have consistent names and shapes.

## 2. Behavioral contracts

- Public boundaries specify accepted inputs and output meaning.
- Side effects and state transitions are visible at the appropriate abstraction.
- Failure behavior, retries, idempotency, and partial success are explicit where relevant.

## 3. Architectural boundaries

- Dependencies follow a comprehensible direction.
- External systems and dynamic data are validated or adapted at boundaries.
- Shared mutable state, transactions, and ownership are explicit.

## 4. Verification

- Critical happy paths and failures have executable checks.
- Repository checks enforce the invariants the team actually relies on.
- Documentation and tests match current behavior.

## Interpretation

Exclude justified `N/A` items from the denominator and report both raw points and percentage.

| Result | Meaning | Action |
|---|---|---|
| 80–100% | Strong shared model | Modify with normal focused verification |
| 60–79% | Material gaps | Add constraints around the touched path before or with the change |
| 40–59% | High divergence risk | Narrow scope, establish a data trace and regression evidence first |
| Below 40% | Insufficient evidence | Avoid broad functional change until the critical path is understood |

## Reporting rules

For each gap, include evidence, impact on the requested task, and the smallest useful remedy. Do not demand blanket type hints, interfaces, or documentation across untouched code. Dynamic types, broad exception boundaries, or sparse docs are findings only when they make important behavior ambiguous in context.
