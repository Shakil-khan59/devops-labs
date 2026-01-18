# Ansible vs Terraform Lab

## Goal
Decide which tasks belong in Ansible vs Terraform.

## Context and reasoning
Treat playbooks as production automation: idempotent, repeatable, and observable.

## Structured approach

1) Problem classification
Why it matters: defines change type and risk.

- Category: ANSIBLE
- Impact surface: configuration drift, availability, and secrets safety.

2) Assumptions and constraints
Why it matters: avoids flaky or non-reproducible runs.

- Runs should be safe to repeat.
- Avoid `shell` unless absolutely necessary.

3) Hypotheses (ranked by likelihood and blast radius)
Why it matters: focuses on common Ansible failure modes.

- H1: Task not idempotent or wrong module choice.
- H2: Inventory drift or connectivity problems.
- H3: Secrets exposure or logging risk.

4) Observability-first investigation
Why it matters: `--check` and logs provide safer insight.

- Classify tasks as infrastructure vs configuration.

Commands:
```bash
# No direct command for this step
```

5) Controlled actions
Why it matters: one change at a time keeps rollout safe.

- Use Terraform for infra lifecycle; Ansible for OS/app config.

Commands:
```bash
# No direct command for this step
```

6) Validation of results
Why it matters: verify idempotency and service health.

- Clear separation documented.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: avoid repeat incidents and drift.

- Avoid drift by using each tool for its domain.

## Walkthrough (code snippets)

Step 1: Inspect and dry-run
```bash
# No direct command for this step
```

Step 2: Apply controlled changes
```bash
# No direct command for this step
```

Step 3: Validate and re-run for idempotency
```bash
# No direct command for this step
```

Step 4: Cleanup and rollback (if needed)
```bash
# revert changes or roll back in batches if required
```

## Trade-offs and alternatives
- Speed vs safety; serial batches are safer in prod.
- Shell commands vs modules; modules are preferred.

## Common mistakes
- Using non-idempotent shell tasks.
- Not testing with `--check` or `--diff`.

## FAANG interview evaluation
- Looks for reliable automation and safe rollouts.

## Junior vs senior signals
- Junior: focuses on getting it to run once.
- Senior: focuses on repeatability and safety.
