# ConfigMap/Secret Reload Lab

## Goal
Update configs without restarting pods.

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

- Check volumes or env var usage.

Commands:
```bash
# No direct command for this step
```

5) Controlled actions
Why it matters: isolates cause and prevents cascading issues.

- Mount ConfigMap as volume; send SIGHUP to reload.
- Or use sidecar reloader.

Commands:
```bash
# No direct command for this step
```

6) Validation of results
Why it matters: confirms rollout health and readiness.

- App picks up new config.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: reduces operational risk in the cluster.

- Automate rollout on config change.

## Walkthrough (code snippets)

Step 1: Observe events and current state
```bash
# No direct command for this step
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
