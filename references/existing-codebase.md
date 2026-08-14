# Reading an Existing Codebase

Use hypothesis-driven exploration. The goal is a trustworthy shared model, not exhaustive file consumption.

## Reading order

1. Read the nearest project rules: `AGENTS.md`, `ROADMAP.md`, README, contribution docs, manifests, test configuration, and CI definitions.
2. Identify the product purpose and externally observable entry points: routes, CLI commands, jobs, events, or exported APIs.
3. Choose one representative operation and trace its data from entry to exit.
4. Read the tests closest to that path before reading all implementations.
5. Inspect error paths, configuration, external dependencies, and state boundaries.
6. Use Git history only when it can answer a concrete question about intent, ownership, or coupled change.

## Evidence ledger

For each important claim, record:

| Claim | Evidence | Confidence | Open question |
|---|---|---|---|
| What the system does | README, route, test, or CLI entry | high/medium/low | What is still inferred? |
| Where a behavior lives | File and symbol | high/medium/low | Is there another path? |
| What can fail | Exception, error response, test, log | high/medium/low | Is failure handled upstream? |

Do not promote an inference to fact because a directory name suggests it.

## High-value probes

Use the smallest probe that can confirm or refute the current hypothesis:

- Entry points reveal the external contract.
- Data types and schemas reveal the system vocabulary.
- Tests reveal expected behavior and important edge cases.
- Exceptions and error responses reveal protected invariants.
- Configuration reveals deployment dependencies and environment-specific behavior.
- Import graphs reveal static coupling; co-change history can reveal non-import coupling.
- TODO/HACK comments, oversized modules, circular imports, and broad utility modules identify investigation hotspots, not automatic refactor targets.

Prefer `rg` or equivalent project-native search. Do not install an analysis dependency merely to draw a graph unless the user approves and the benefit justifies it.

## Required output

Produce two layers when orienting the user:

1. **Plain-language map**: purpose, major capabilities, representative data flow, key files, and where to start for the requested change.
2. **Change-risk notes**: relevant invariants, uncertain areas, verification gaps, and the smallest safe next step.

Keep findings tied to the user’s goal. Do not turn orientation into an unsolicited full-repository audit.
