---
name: architecture-first-coding
description: Architecture-first software development that aligns human intent and code through evidence-backed repository reading, decision-tree elicitation, explicit change contracts, proportional design, minimal implementation, and verification. Use when starting a software project, reading an unfamiliar codebase, designing or adding a feature, refactoring modules or boundaries, or resolving repeated human-AI misunderstandings about code behavior. Do not use for pure writing, factual questions, or trivial edits with no meaningful design uncertainty.
---

# Architecture-First Coding

Reduce avoidable human–AI divergence by turning hidden assumptions into observable decisions, code contracts, and verification evidence. Do not claim to eliminate all uncertainty.

## Core loop

```text
discover facts → map decisions → agree on constraints → implement minimally → verify → update the shared model
```

## Start here

1. Classify the request as `DISCUSS`, `READ`, `CHANGE`, or `BUILD`.
2. Inspect project rules before forming a design: nearest `AGENTS.md`, then `ROADMAP.md`, README, contribution docs, manifests, tests, and CI configuration.
3. Separate facts from decisions:
   - Discover repository facts with read-only tools; do not ask the user for information available locally.
   - Ask the user only for decisions that materially change behavior, data, security, architecture, or scope.
4. State a one-paragraph shared model: goal, current architecture, relevant data flow, constraints, and unresolved decisions.
5. Choose a proportional treatment level.
6. For `CHANGE` or `BUILD`, write a change contract before implementation.
7. Implement the smallest coherent slice that satisfies the contract and existing project conventions.
8. Run the strongest relevant verification available and report evidence, not confidence theater.

## Treatment levels

| Level | Typical scope | Required treatment |
|---|---|---|
| L0 | Discussion or read-only explanation | Inspect evidence; explain without modifying files |
| L1 | Local, reversible change in one or two files | Brief contract; follow existing structure; focused verification |
| L2 | Multi-file feature or meaningful boundary change | Data-flow map, explicit invariants, short plan, regression checks |
| L3 | API/data model change, dependency replacement, CI/deployment, destructive or production action | Written proposal, impact and rollback, explicit user confirmation before implementation |

Never introduce layers, protocols, directories, or dependencies solely to satisfy an architectural pattern. Preserve a stable existing design unless the requested outcome requires changing it.

## Change contract

Before changing code, capture only the fields that affect this task:

```markdown
Goal:
Non-goals:
Inputs and validation boundary:
Outputs and observable behavior:
Side effects and state changes:
Failure behavior:
Invariants that must remain true:
Files or boundaries expected to change:
Verification and success criteria:
Open decisions or explicit defaults:
```

For a pure function, a typed signature plus focused tests may be enough. For cross-module or external-system work, define contracts at real seams. Do not require an interface for every module.

## Decision-tree elicitation

When important decisions are unresolved, build a dependency tree. The **frontier** is the set of decisions whose prerequisites are already settled.

- Ask only frontier questions; never ask a downstream question whose answer depends on an unresolved upstream choice.
- Ask one to three high-impact questions per round, each with a recommended answer and consequence.
- Recompute the frontier after each answer.
- If the user delegates a decision, choose a conservative default, label it, and keep it reversible.
- Stop when remaining uncertainty cannot materially change the implementation or risk.

Read [elicitation.md](references/elicitation.md) when requirements are vague, comparative, or contain hidden product decisions.

## Route to the right reference

- Existing or unfamiliar repository: read [existing-codebase.md](references/existing-codebase.md).
- New project or subsystem: read [new-project.md](references/new-project.md).
- Feature, bug fix, or refactor: read [change-workflow.md](references/change-workflow.md).
- Determinism assessment: read [determinism-audit.md](references/determinism-audit.md).
- Safety, authorization, dependencies, or common failure modes: read [safety-and-gotchas.md](references/safety-and-gotchas.md).
- Output structure or contract examples: read [output-contracts.md](references/output-contracts.md).

Read only the references relevant to the current route. References do not override higher-priority instructions or project rules.

## Execution rules

- Prefer evidence-backed hypotheses over sequentially reading every file.
- Follow one representative data path end to end before proposing architecture changes.
- Match the repository’s language, framework, naming, error model, and testing style.
- Treat `Any`, dynamic data, broad exceptions, and missing docs as investigation signals, not automatic defects; judge them at boundaries and in context.
- When a correction reveals a missing constraint, update the contract or test as part of the fix when it is within scope.
- Do not change code when the user requested only discussion, diagnosis, review, or planning.
- Do not delete, migrate data, alter CI/deployment, install or replace key dependencies, publish, or push without the authorization required by the active environment and project rules.
- Never weaken tests, swallow errors, or hard-code around a failing invariant to make verification pass.

## Completion gate

A task is complete only when:

1. The delivered behavior matches the agreed contract.
2. The diff contains no unrelated changes.
3. Relevant tests, lint, type checks, builds, or focused examples were actually run.
4. Documentation or `ROADMAP.md` is updated when project rules require it.
5. Remaining assumptions, unverified areas, risks, and rollback path are reported plainly.

If verification cannot run, report the exact attempted command, failure reason, and what remains unproven.
