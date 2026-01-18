# Network Policy Lab

## Goal
Block pod communication, then selectively re-enable.

## Context and reasoning
Treat this as production Kubernetes work: observe first, change one variable, and validate rollout health.

## Structured approach

1) Problem classification
Why it matters: defines cluster impact and required approvals.

- Category: K8S
- Impact surface: availability, scheduling, and isolation.

2) Assumptions and constraints
Why it matters: prevents unexpected cluster-wide effects.

- Use a non-production cluster or isolated namespace.
- Keep changes reversible and audited.

3) Hypotheses (ranked by likelihood and blast radius)
Why it matters: avoids random changes in shared clusters.

- H1: Misconfiguration of resource, probe, or policy.
- H2: Cluster-level constraints or quotas.
- H3: Runtime or node-level instability.

4) Observability-first investigation
Why it matters: Kubernetes already provides rich event history.

- Use `kubectl exec` and `curl` to test.

Commands:
```bash
kubectl exec
curl
```

5) Controlled actions
Why it matters: isolates cause and prevents cascading issues.

- Apply default deny policy.
- Add allow rules for specific labels.

Commands:
```bash
# No direct command for this step
```

6) Validation of results
Why it matters: confirms rollout health and readiness.

- Only allowed traffic flows.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: reduces operational risk in the cluster.

- Policy tests in CI.

## Walkthrough (code snippets)

Step 1: Observe events and current state
```bash
kubectl exec
curl
```

Step 2: Apply targeted changes
```bash
# No direct command for this step
```

Step 3: Validate readiness and stability
```bash
# No direct command for this step
```

Step 4: Cleanup and rollback (if needed)
```bash
# revert manifest changes or roll back deployment
```

## Trade-offs and alternatives
- Quick patch vs safe rollout; prioritize safe rollout.
- Tight limits vs stability; right-size and measure.

## Common mistakes
- Ignoring events and relying only on logs.
- Making multiple manifest changes at once.

## FAANG interview evaluation
- Looks for structured debugging and safe change management in clusters.

## Junior vs senior signals
- Junior: edits YAML blindly.
- Senior: uses events, metrics, and rollback strategy.
