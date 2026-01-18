# Performance Tuning Lab

## Goal
Tune sysctl for high-traffic web service.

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

- Check current settings: `sysctl -a | rg "somaxconn|tcp_tw"`.
- Observe sockets: `ss -s`, `netstat -s`.

Commands:
```bash
sysctl -a | rg "somaxconn|tcp_tw"
ss -s
netstat -s
```

5) Controlled actions
Why it matters: reduces risk and isolates cause.

- Adjust backlog and TIME_WAIT: `net.core.somaxconn`, `net.ipv4.tcp_tw_reuse`.
- Apply via `/etc/sysctl.d/99-web.conf` and `sysctl --system`.

Commands:
```bash
net.core.somaxconn
net.ipv4.tcp_tw_reuse
/etc/sysctl.d/99-web.conf
sysctl --system
```

6) Validation of results
Why it matters: confirms the fix and avoids regressions.

- Load test shows fewer dropped connections.
- No regressions in latency.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: reduces future incidents and toil.

- Document tuning with rationale.
- Review kernel upgrades for compatibility.

## Walkthrough (code snippets)

Step 1: Observe baseline and gather signals
```bash
sysctl -a | rg "somaxconn|tcp_tw"
ss -s
netstat -s
```

Step 2: Execute controlled change or failure injection
```bash
net.core.somaxconn
net.ipv4.tcp_tw_reuse
/etc/sysctl.d/99-web.conf
sysctl --system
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
