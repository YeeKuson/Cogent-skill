# Changing Existing Code

Use this workflow for features, bug fixes, and refactors.

## Before editing

1. Reproduce the bug or identify the behavior to preserve.
2. Locate the entry point, data path, state boundary, and closest tests.
3. State the root hypothesis and what evidence would disprove it.
4. Classify the treatment level from the main Skill.
5. Write a scoped change contract.
6. For L2, present a short plan. For L3, include impact, risk, rollback, and wait for explicit confirmation.

## Constraint-first repair

When human intent and code behavior diverge:

1. Identify the missing or incorrect constraint.
2. Add or update the smallest durable expression of that constraint: test, type/schema, validation rule, API contract, invariant, or focused documentation.
3. Fix the implementation against that constraint.
4. Run the regression check that would have caught the divergence.

Do not add documentation or abstraction when the cause is simply an implementation defect already covered by a clear contract.

## Implementation discipline

- Change only files traceable to the request.
- Match existing naming, layering, error handling, and dependency choices.
- Avoid public API changes unless required by the contract.
- Do not combine feature work with cleanup or broad formatting.
- Clean up imports or files orphaned by your own change; flag unrelated dead code without deleting it.
- If the requested outcome requires a dependency, explain why the standard library and existing dependencies are insufficient before adding it.

## Verification ladder

Run the strongest affordable checks in this order:

1. Regression test or minimal reproduction.
2. Focused unit/integration tests for changed behavior.
3. Type, lint, format, or build checks required by the repository.
4. Broader project tests when risk or project rules require them.
5. Manual or visual verification for behavior automated tests cannot establish.

Record the command and result. A check not run is `NOT_RUN`, not an implied pass.

## Delivery

Report:

- what behavior changed and why;
- files and boundaries affected;
- verification commands and observed results;
- remaining assumptions or unverified areas;
- rollback or follow-up when risk remains.
