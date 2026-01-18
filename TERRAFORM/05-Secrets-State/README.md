# Secrets in State Lab

## Goal
Detect and remediate secrets in state.

## Context and reasoning
Terraform changes must be state-safe: observe, plan, then apply with rollback strategy.

## Structured approach

1) Problem classification
Why it matters: defines state and infrastructure risk.

- Category: TERRAFORM
- Impact surface: resource lifecycle, state integrity, and drift.

2) Assumptions and constraints
Why it matters: prevents destructive applies.

- Always inspect `plan` before apply.
- State operations should be backed up.

3) Hypotheses (ranked by likelihood and blast radius)
Why it matters: focuses on state and drift issues.

- H1: State mismatch or missing resources.
- H2: Manual changes causing drift.
- H3: Module or provider configuration error.

4) Observability-first investigation
Why it matters: evidence from state and plan guides action.

- Inspect state for sensitive values.

Commands:
```bash
# No direct command for this step
```

5) Controlled actions
Why it matters: prevents unintended resource destruction.

- Move secrets to external manager; mark outputs sensitive.

Commands:
```bash
# No direct command for this step
```

6) Validation of results
Why it matters: confirms drift resolution and stability.

- State no longer contains secrets.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: protects state and reduces drift.

- Encrypt state and restrict access.

## Walkthrough (code snippets)

Step 1: Inspect state and plan
```bash
# No direct command for this step
```

Step 2: Execute safe state changes
```bash
# No direct command for this step
```

Step 3: Validate with a clean plan
```bash
# No direct command for this step
```

Step 4: Cleanup and rollback (if needed)
```bash
# restore state from backup or undo state moves if required
```

## Trade-offs and alternatives
- Fast fix vs safe state operations; safety wins.
- Workspaces vs separate state files; separate state is clearer for prod.

## Common mistakes
- Applying without reviewing the plan.
- Manual changes in cloud without reconciling in code.

## FAANG interview evaluation
- Focus on state safety, drift handling, and controlled changes.

## Junior vs senior signals
- Junior: runs apply immediately.
- Senior: verifies plan, backs up state, and documents changes.
