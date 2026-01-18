# CI-Safe Script Lab

## Goal
Adapt script to run in CI safely.

## Context and reasoning
Treat the script like production automation: it must be predictable, testable, and safe to rerun.

## Structured approach

1) Problem classification
Why it matters: defines script risk and blast radius.

- Category: BASH
- Impact surface: deployment safety, secrets exposure, and recoverability.

2) Assumptions and constraints
Why it matters: avoids brittle scripts.

- Scripts run in non-interactive environments.
- All side effects must be reversible or idempotent.

3) Hypotheses (ranked by likelihood and blast radius)
Why it matters: focuses debugging on common Bash failure modes.

- H1: Environment differences (PATH, env vars, permissions).
- H2: Non-atomic file operations or race conditions.
- H3: Missing error handling or signal cleanup.

4) Observability-first investigation
Why it matters: a script without logs is a black box.

- Check environment variables and workspace paths.

Commands:
```bash
# No direct command for this step
```

5) Controlled actions
Why it matters: isolates changes and proves correctness.

- Avoid interactive prompts; set defaults.
- Write artifacts to CI workspace.

Commands:
```bash
# No direct command for this step
```

6) Validation of results
Why it matters: ensures automation is reliable.

- Script runs headless with deterministic output.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: prevents future production failures.

- Add `shellcheck` and unit tests.

## Walkthrough (code snippets)

Step 1: Observe baseline and constraints
```bash
# No direct command for this step
```

Step 2: Implement or modify script behavior
```bash
# No direct command for this step
```

Step 3: Validate in the target environment
```bash
# No direct command for this step
```

Step 4: Cleanup and rollback (if needed)
```bash
# remove temp files, release locks, and revert environment changes
```

## Trade-offs and alternatives
- Quick patch vs reliable automation; reliability wins for production.
- More checks vs slower runtime; prefer correctness first.

## Common mistakes
- Relying on interactive PATH or undeclared env vars.
- Skipping `set -euo pipefail` and traps.
- Not testing in cron or CI-like environments.

## FAANG interview evaluation
- Focus on safe scripting patterns, failure handling, and reproducibility.

## Junior vs senior signals
- Junior: scripts work only on their machine.
- Senior: scripts are portable, logged, and recoverable.
