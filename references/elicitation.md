# Decision-Tree Elicitation

Use when the user’s idea contains unresolved choices that materially affect implementation. Apply a design-tree and dynamic-frontier interview while keeping Cogent focused on software delivery.

## Build the tree

Represent each material decision as a node. A node may depend on earlier decisions.

Example:

```text
delivery surface
├─ web → authentication → user data retention
└─ CLI → local file access → overwrite policy
```

The **frontier** contains only nodes whose prerequisites are settled. Ask frontier questions; defer blocked descendants.

## Facts versus decisions

| Item | Owner | Action |
|---|---|---|
| Repository fact, existing convention, available dependency, current behavior | Agent | Inspect with read-only tools |
| Product priority, acceptable tradeoff, data retention, irreversible behavior | User | Ask with a recommendation |
| Reversible implementation detail with no material impact | Agent | Choose a conventional default and record it |

Never ask the user to find a fact that the environment can reveal. Never silently decide a high-impact product or safety choice.

## Question format

Ask one to three questions per round:

```text
Q1 — <decision>: <plain-language question>
Recommendation: <preferred answer>
Impact: <what changes if chosen>
```

Offer concrete options only when they are genuinely mutually exclusive. Avoid jargon and avoid asking about downstream details prematurely.

## Defaults and impatience

If the user says “you decide” or wants to move on:

1. Stop asking low-value questions.
2. Apply conservative, reversible defaults.
3. Label each material default in the change contract.
4. Still stop for actions requiring explicit authorization.

## Stop condition

The frontier is complete when every unresolved item is either:

- answered;
- discoverable and verified;
- delegated with a recorded reversible default;
- intentionally deferred without affecting the current slice.

Summarize the resulting contract before implementation. For L2/L3 work, obtain the confirmation required by the main Skill and project rules.
