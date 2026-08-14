# Safety and Gotchas

## Authorization gate

Before destructive, hard-to-reverse, externally visible, or environment-wide actions, follow the active platform and project approval rules. Typical examples include:

- deleting or overwriting files, data, or user changes;
- schema migrations and bulk data updates;
- changing CI/CD, deployment, production, secrets, or permissions;
- adding or replacing key dependencies or global tooling;
- rewriting Git history, force pushing, tagging, releasing, or publishing.

State the exact target, impact, risk, verification, and rollback before requesting confirmation.

## Common failure modes

### 1. Architecture theater

**Symptom:** a small task gains layers, protocols, factories, and directories without reducing a real change risk.

**Avoid:** choose the treatment level first; add a boundary only when responsibilities, ownership, or change cadence differ.

**Verify:** every new abstraction must have a current caller, responsibility, and testable benefit.

### 2. Contract theater

**Symptom:** long templates repeat obvious types but omit failure behavior, side effects, or success criteria.

**Avoid:** fill only fields that affect the task; prefer executable constraints where practical.

**Verify:** another implementer can tell what must remain true and how completion will be judged.

### 3. Treating signals as verdicts

**Symptom:** `Any`, `utils.py`, a large file, or a broad exception automatically triggers a refactor.

**Avoid:** trace its actual boundary, callers, and failure impact before classifying it as a defect.

**Verify:** the finding cites observable harm or ambiguity in the requested path.

### 4. Asking instead of investigating

**Symptom:** the user is asked where code lives, what tests exist, or which dependency is installed.

**Avoid:** discover facts with read-only tools; reserve questions for user-owned decisions.

**Verify:** every user question changes a material choice that cannot be resolved from the repository.

### 5. Verification theater

**Symptom:** the agent says “should work,” cites checks it did not run, or weakens assertions to obtain green output.

**Avoid:** report actual commands and results; mark unavailable checks `NOT_RUN`; never hide a failure.

**Verify:** the evidence can be reproduced and directly covers the agreed behavior.
