# Designing a New Project or Subsystem

Start from observable behavior and constraints. Architecture is a consequence of required change boundaries, not a directory template.

## Sequence

1. Define the user, problem, critical workflow, and success signal.
2. Use the decision-tree frontier from [elicitation.md](elicitation.md) for unresolved product choices.
3. Write the change contract and identify external systems, data ownership, and irreversible actions.
4. Choose the smallest structure that keeps likely changes local.
5. Define contracts only at real seams: external APIs, persistence, queues, file formats, module boundaries with multiple implementations, or independently changing components.
6. Implement one vertical slice from input to observable output.
7. Verify the slice before expanding the architecture.

## Proportional architecture

| Context | Default shape |
|---|---|
| One-off script or tiny utility | One module plus tests; no artificial layers |
| Small application with stable framework conventions | Follow framework structure; separate pure logic from I/O where useful |
| Multi-module product with meaningful domain logic | Explicit boundaries, shared domain vocabulary, integration contracts |
| Distributed or high-risk system | Versioned interfaces, ownership, failure policy, observability, rollback and migration strategy |

## Contract quality

A useful contract answers what callers need to know:

- accepted input shape and validation boundary;
- output and its meaning;
- side effects and state transitions;
- failure modes and retry/idempotency expectations;
- preconditions and invariants;
- compatibility and versioning constraints when relevant.

Typed signatures help but are not sufficient. Runtime validation, tests, schemas, and documentation each constrain different failure modes. Dynamic input may use broad types at the boundary when it is immediately validated and converted to a named internal representation.

## Design stop condition

Stop designing and start the vertical slice when:

- critical behavior and failure policy are agreed;
- irreversible choices have explicit approval;
- major data and dependency boundaries are visible;
- remaining choices are reversible or can be deferred;
- the first slice has an objective verification method.

Do not design for speculative scale, hypothetical providers, or flexibility the user did not request.
