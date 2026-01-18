# Compliance Pipeline Lab

## Goal
Add approvals and audit logs.

## Context and reasoning
Treat the pipeline as production: failures must be observable, actionable, and safe to recover.

## Structured approach

1) Problem classification
Why it matters: defines business impact and delivery risk.

- Category: CICD
- Impact surface: release velocity, reliability, and security.

2) Assumptions and constraints
Why it matters: avoids brittle pipeline fixes.

- Pipelines must be reproducible in CI.
- Secrets must never appear in logs.

3) Hypotheses (ranked by likelihood and blast radius)
Why it matters: focuses investigation on common CI failure modes.

- H1: Dependency or environment mismatch.
- H2: Flaky tests or nondeterministic steps.
- H3: Permissions or secrets handling.

4) Observability-first investigation
Why it matters: logs are the main evidence source in CI.

- Define required controls and approvers.

Commands:
```bash
# No direct command for this step
```

5) Controlled actions
Why it matters: prevents breaking unrelated stages.

- Add manual approval gates and artifact retention.

Commands:
```bash
# No direct command for this step
```

6) Validation of results
Why it matters: confirm the pipeline is stable.

- Audit logs show approval chain.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: reduces future pipeline incidents.

- Enforce separation of duties.

## Walkthrough (code snippets)

Step 1: Inspect logs and environment
```bash
# No direct command for this step
```

Step 2: Apply targeted pipeline fixes
```bash
# No direct command for this step
```

Step 3: Validate pipeline stability
```bash
# No direct command for this step
```

Step 4: Cleanup and rollback (if needed)
```bash
# revert pipeline changes or roll back to last known good config
```

## Trade-offs and alternatives
- Speed vs reliability; reliability wins for production delivery.
- Quick retry vs root cause; fix the root cause first.

## Common mistakes
- Masking flakes with retries only.
- Printing secrets to logs.

## FAANG interview evaluation
- Focus on deterministic pipelines and safe rollbacks.

## Junior vs senior signals
- Junior: applies quick fixes without verifying.
- Senior: improves observability and long-term stability.
