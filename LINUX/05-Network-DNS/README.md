# Networking Debug Lab

## Goal
Break DNS while keeping IP connectivity intact; restore step by step.

## Context and reasoning
This lab is treated like a production incident rehearsal: gather evidence first, make one change at a time, and keep rollback options clear.

## Structured approach

1) Problem classification
Why it matters: sets incident scope, urgency, and stakeholders.

- Category: LINUX
- Impact surface: service availability, data integrity, and operational risk.

2) Assumptions and constraints
Why it matters: prevents invalid fixes and hidden blast radius.

- Use a non-production or sandboxed environment.
- Keep changes reversible and documented.

3) Hypotheses (ranked by likelihood and blast radius)
Why it matters: guides investigation efficiently.

- H1: Expected primary failure mode for this lab.
- H2: Secondary configuration or dependency issue.
- H3: Environmental or tooling mismatch.

4) Observability-first investigation
Why it matters: validates hypotheses with evidence before change.

- Verify IP connectivity: `ping 1.1.1.1` or `curl -I https://1.1.1.1`.
- Check resolver config: `cat /etc/resolv.conf`, `resolvectl status`.
- Test DNS: `dig example.com`.

Commands:
```bash
ping 1.1.1.1
curl -I https://1.1.1.1
cat /etc/resolv.conf
resolvectl status
dig example.com
```

5) Controlled actions
Why it matters: reduces risk and isolates cause.

- Break DNS by setting invalid nameserver.
- Confirm IP works but names fail.
- Restore resolver, flush cache (`resolvectl flush-caches`).

Commands:
```bash
resolvectl flush-caches
```

6) Validation of results
Why it matters: confirms the fix and avoids regressions.

- DNS queries resolve and services recover.
- No residual resolver errors.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: reduces future incidents and toil.

- Use redundant resolvers and monitoring.
- Immutable `resolv.conf` via systemd-resolved or DHCP settings.

## Walkthrough (code snippets)

Step 1: Observe baseline and gather signals
```bash
ping 1.1.1.1
curl -I https://1.1.1.1
cat /etc/resolv.conf
resolvectl status
dig example.com
```

Step 2: Execute controlled change or failure injection
```bash
resolvectl flush-caches
```

Step 3: Validate recovery and behavior
```bash
# No direct command for this step
```

Step 4: Cleanup and rollback (if needed)
```bash
# stop or reverse any stress/changes you started
# remove temporary files or restore config backups
```

## Trade-offs and alternatives
- Faster workaround vs durable fix; durability is preferred for production.
- Aggressive tuning vs stability; prefer incremental changes with rollback.

## Common mistakes
- Skipping observability and changing multiple variables at once.
- Not documenting changes or rollback steps.
- Testing only the happy path.

## FAANG interview evaluation
- Assesses structured debugging, safe change management, and verification rigor.
- Looks for clear communication, risk trade-off analysis, and post-fix hardening.

## Junior vs senior signals
- Junior: jumps to commands and fixes without evidence or rollback.
- Senior: stages investigation, quantifies risk, and validates end-to-end.
