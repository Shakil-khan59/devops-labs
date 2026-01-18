# System Stress Lab

## Goal
Create controlled CPU, memory, disk, and IO pressure and document system behavior.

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

- Baseline: `uptime`, `vmstat 1`, `iostat -xz 1`, `free -m`, `df -h`, `dmesg -T | tail`
- CPU: `pidstat -u 1`, `top` to observe load/steal
- Memory: `vmstat 1` (si/so), `cat /proc/meminfo`
- Disk/IO: `iostat -xz 1`, `iotop -oPa`

Commands:
```bash
uptime
vmstat 1
iostat -xz 1
free -m
df -h
dmesg -T | tail
pidstat -u 1
top
cat /proc/meminfo
iotop -oPa
```

5) Controlled actions
Why it matters: reduces risk and isolates cause.

- CPU: `stress-ng --cpu 4 --timeout 120` (or `yes > /dev/null` per core)
- Memory: `stress-ng --vm 2 --vm-bytes 75% --timeout 120`
- Disk fill: `fallocate -l 2G /tmp/fillfile`
- IO: `dd if=/dev/zero of=/tmp/iofile bs=1M count=2048 oflag=direct`

Commands:
```bash
stress-ng --cpu 4 --timeout 120
yes > /dev/null
stress-ng --vm 2 --vm-bytes 75% --timeout 120
fallocate -l 2G /tmp/fillfile
dd if=/dev/zero of=/tmp/iofile bs=1M count=2048 oflag=direct
```

6) Validation of results
Why it matters: confirms the fix and avoids regressions.

- Load and CPU utilization return to baseline after stopping stressors.
- No kernel OOM events unless intentionally triggered.
- Disk and IO latencies normalize.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: reduces future incidents and toil.

- Set alerts on load, memory pressure, IO wait.
- Capacity planning with headroom targets.
- Use cgroups/limits for noisy neighbors.

## Walkthrough (code snippets)

Step 1: Observe baseline and gather signals
```bash
uptime
vmstat 1
iostat -xz 1
free -m
df -h
dmesg -T | tail
pidstat -u 1
top
cat /proc/meminfo
iotop -oPa
```

Step 2: Execute controlled change or failure injection
```bash
stress-ng --cpu 4 --timeout 120
yes > /dev/null
stress-ng --vm 2 --vm-bytes 75% --timeout 120
fallocate -l 2G /tmp/fillfile
dd if=/dev/zero of=/tmp/iofile bs=1M count=2048 oflag=direct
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
