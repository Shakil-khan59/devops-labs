# Broken Build Lab

## Goal
Create a Dockerfile that fails only in CI, then fix.

## Context and reasoning
Treat container changes as production-level changes: rebuild, run, and validate with evidence.

## Structured approach

1) Problem classification
Why it matters: defines scope and safety expectations.

- Category: DOCKER
- Impact surface: runtime stability, security, and deployment safety.

2) Assumptions and constraints
Why it matters: prevents hidden drift between local and CI.

- Use reproducible builds and pinned bases.
- Keep container runtime changes minimal and reversible.

3) Hypotheses (ranked by likelihood and blast radius)
Why it matters: focuses on common container failure modes.

- H1: Image or runtime misconfiguration.
- H2: Missing artifacts or build cache assumptions.
- H3: Environment mismatch between local and CI.

4) Observability-first investigation
Why it matters: verify symptoms with container tooling before changes.

- Compare CI env and local; check build args.

Commands:
```bash
# No direct command for this step
```

5) Controlled actions
Why it matters: isolate cause and avoid breaking builds.

- Introduce dependency on missing file or build arg.
- Fix by pinning and checking for presence.

Commands:
```bash
# No direct command for this step
```

6) Validation of results
Why it matters: prove fix and prevent regressions.

- CI build succeeds reproducibly.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: keeps containers secure and maintainable.

- Use `--pull` and pinned base images.

## Walkthrough (code snippets)

Step 1: Inspect image, layers, and runtime
```bash
# No direct command for this step
```

Step 2: Apply changes and rebuild
```bash
# No direct command for this step
```

Step 3: Validate behavior and size
```bash
# No direct command for this step
```

Step 4: Cleanup and rollback (if needed)
```bash
# remove test containers and images if required
```

## Trade-offs and alternatives
- Smaller images vs build complexity; multi-stage is preferred.
- Debug convenience vs security; avoid root where possible.

## Common mistakes
- Relying on local cache or implicit files not in `.dockerignore`.
- No healthcheck or resource limits.

## FAANG interview evaluation
- Looks for reproducible builds, security posture, and verification.

## Junior vs senior signals
- Junior: fixes only in local environment.
- Senior: validates in CI-like conditions and documents trade-offs.
