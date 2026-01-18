# Cost Spike Lab

## Goal
Increase costs intentionally and identify source.

## Context and reasoning
Treat AWS changes as production changes: measure impact, change safely, and verify cost/security.

## Structured approach

1) Problem classification
Why it matters: defines business and security impact.

- Category: AWS
- Impact surface: availability, cost, and compliance.

2) Assumptions and constraints
Why it matters: prevents costly or unsafe experiments.

- Use dedicated sandbox accounts or isolated resources.
- Tag resources for cleanup and cost tracking.

3) Hypotheses (ranked by likelihood and blast radius)
Why it matters: avoids unfocused changes.

- H1: Misconfiguration or missing guardrails.
- H2: Resource dependency or networking issue.
- H3: Permission/role misalignment.

4) Observability-first investigation
Why it matters: cloud has rich logs and metrics to confirm hypotheses.

- Use Cost Explorer and AWS Budgets.

Commands:
```bash
# No direct command for this step
```

5) Controlled actions
Why it matters: reduces risk and keeps costs predictable.

- Launch resource (e.g., large EC2) and tag.
- Find cost driver; stop it.

Commands:
```bash
# No direct command for this step
```

6) Validation of results
Why it matters: verify business impact and rollback if needed.

- Costs reduce after remediation.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: prevents repeat incidents and controls cost.

- Enable budgets and alerts.

## Walkthrough (code snippets)

Step 1: Inspect metrics, logs, and cost signals
```bash
# No direct command for this step
```

Step 2: Apply controlled changes
```bash
# No direct command for this step
```

Step 3: Validate impact and recovery
```bash
# No direct command for this step
```

Step 4: Cleanup and rollback (if needed)
```bash
# remove temporary resources and revert changes
```

## Trade-offs and alternatives
- Cost vs availability; balance based on SLOs.
- Quick fix vs policy change; policy is safer long-term.

## Common mistakes
- Running labs in production accounts.
- Forgetting to tag or clean up resources.

## FAANG interview evaluation
- Focus on risk management, cost awareness, and verification.

## Junior vs senior signals
- Junior: changes resources without guardrails.
- Senior: uses tagging, budgets, and rollback plans.
