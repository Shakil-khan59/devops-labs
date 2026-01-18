# Disk Mystery Lab

## Goal
Make `df -h` show free space while writes fail; explain root cause.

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

- Compare `df -h` vs `df -i` (inodes).
- Check deleted-but-open files: `lsof +L1`.
- Check reserved blocks: `tune2fs -l /dev/<disk> | rg "Reserved"`.

Commands:
```bash
df -h
df -i
lsof +L1
tune2fs -l /dev/<disk> | rg "Reserved"
```

5) Controlled actions
Why it matters: reduces risk and isolates cause.

- Create a file and keep it open: `python -c "f=open("/tmp/big","wb"); f.truncate(5*1024**3); input()"`
- Delete it in another shell: `rm /tmp/big`
- Observe `df -h` shows free but writes fail due to open file holding space.

Commands:
```bash
python -c "f=open("/tmp/big","wb"); f.truncate(5*1024**3); input()"
rm /tmp/big
df -h
```

6) Validation of results
Why it matters: confirms the fix and avoids regressions.

- Use `lsof +L1` to identify the process, then restart it to free space.
- Confirm `df -h` and writes succeed.

Commands:
```bash
lsof +L1
df -h
```

7) Hardening and prevention
Why it matters: reduces future incidents and toil.

- Log rotation with `copytruncate` or service reload.
- Alerts on inode usage and deleted-open files.

## Walkthrough (code snippets)

Step 1: Observe baseline and gather signals
```bash
df -h
df -i
lsof +L1
tune2fs -l /dev/<disk> | rg "Reserved"
```

Step 2: Execute controlled change or failure injection
```bash
python -c "f=open("/tmp/big","wb"); f.truncate(5*1024**3); input()"
rm /tmp/big
df -h
```

Step 3: Validate recovery and behavior
```bash
lsof +L1
df -h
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
