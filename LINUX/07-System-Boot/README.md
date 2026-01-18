# System Boot Lab

## Goal
Break boot (safely) and recover using rescue mode.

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

- Collect boot logs: `journalctl -b -1`.
- Identify failed units: `systemctl --failed`.

Commands:
```bash
journalctl -b -1
systemctl --failed
```

5) Controlled actions
Why it matters: reduces risk and isolates cause.

- Misconfigure a non-critical service in `/etc/fstab` (e.g., bad mount).
- Reboot, drop to emergency/rescue.
- Fix config, `systemctl daemon-reload`, reboot.

Commands:
```bash
/etc/fstab
systemctl daemon-reload
```

6) Validation of results
Why it matters: confirms the fix and avoids regressions.

- System boots normally and mounts are correct.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: reduces future incidents and toil.

- Use `nofail` for non-critical mounts.
- Test changes in staging.

## Walkthrough (code snippets)

Step 1: Observe baseline and gather signals
```bash
journalctl -b -1
systemctl --failed
```

Step 2: Execute controlled change or failure injection
```bash
/etc/fstab
systemctl daemon-reload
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
