# Zombie & Orphan Lab

## Goal
Create zombie and orphan processes, verify behavior, and clean up.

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

- Use `ps -o pid,ppid,stat,cmd -p <pid>` to check `Z` state.
- Use `pstree -p` to visualize parent/child.

Commands:
```bash
ps -o pid,ppid,stat,cmd -p <pid>
Z
pstree -p
```

5) Controlled actions
Why it matters: reduces risk and isolates cause.

- Zombie: parent forks, child exits, parent ignores `wait()`.
- Orphan: parent exits, child adopted by PID 1.
- Cleanup by terminating parent or sending `SIGCHLD` handler.

Commands:
```bash
wait()
SIGCHLD
```

6) Validation of results
Why it matters: confirms the fix and avoids regressions.

- Zombie disappears after parent reaps it.
- Orphan shows PPID=1 and continues running.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: reduces future incidents and toil.

- Ensure services properly `wait()` for children.
- Use process supervision (systemd) with correct forking type.

## Walkthrough (code snippets)

Step 1: Observe baseline and gather signals
```bash
ps -o pid,ppid,stat,cmd -p <pid>
Z
pstree -p
```

Step 2: Execute controlled change or failure injection
```bash
wait()
SIGCHLD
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
