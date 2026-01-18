# Silent Failure Lab

## Goal
Create a failure with no alerts, then fix observability.

## Context and reasoning
Treat SRE work like incident handling: measure first, change safely, and confirm impact.

## Structured approach

1) Problem classification
Why it matters: defines incident severity and response path.

- Category: SRE
- Impact surface: SLOs, alerting, and operational risk.

2) Assumptions and constraints
Why it matters: avoids accidental outages during experiments.

- Use staging or controlled failure injection.
- Keep rollback steps clear.

3) Hypotheses (ranked by likelihood and blast radius)
Why it matters: reduces noise in debugging.

- H1: Missing signal or poor alert coverage.
- H2: Misleading dashboard or noisy alerts.
- H3: Capacity or dependency bottleneck.

4) Observability-first investigation
Why it matters: metrics/logs/traces are the primary evidence.

- Check alert rules and coverage gaps.

Commands:
```bash
# No direct command for this step
```

5) Controlled actions
Why it matters: safe changes reduce incident risk.

- Trigger failure without metrics/alerts; add missing signals.

Commands:
```bash
# No direct command for this step
```

6) Validation of results
Why it matters: verifies impact and recovery.

- Alert fires on recurrence.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: prevents repeat incidents and improves reliability.

- SLO-based alerting.

## Walkthrough (code snippets)

Step 1: Gather evidence and baselines
```bash
# No direct command for this step
```

Step 2: Apply targeted reliability changes
```bash
# No direct command for this step
```

Step 3: Validate SLO or alert impact
```bash
# No direct command for this step
```

Step 4: Cleanup and rollback (if needed)
```bash
# revert temporary changes and close the loop on alerts
```

## Trade-offs and alternatives
- Fewer alerts vs missed incidents; tune carefully.
- Aggressive SLOs vs operational cost; align with business needs.

## Common mistakes
- Alerting on symptoms only.
- Skipping validation after changes.

## FAANG interview evaluation
- Focus on disciplined incident handling and SLO thinking.

## Junior vs senior signals
- Junior: responds to alerts only.
- Senior: builds durable observability and prevention.
