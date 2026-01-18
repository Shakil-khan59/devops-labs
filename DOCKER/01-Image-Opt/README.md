# Image Optimization Lab

## Goal
Reduce image size by at least 80%.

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

- Check size: `docker image ls`, `docker history`.

Commands:
```bash
docker image ls
docker history
```

5) Controlled actions
Why it matters: isolate cause and avoid breaking builds.

- Use slimmer base, multi-stage, remove build deps.
- Use `.dockerignore`.

Commands:
```bash
.dockerignore
```

6) Validation of results
Why it matters: prove fix and prevent regressions.

- Image size reduced; app still works.

Commands:
```bash
# No direct command for this step
```

7) Hardening and prevention
Why it matters: keeps containers secure and maintainable.

- Pin versions; scan for vulnerabilities.

## Walkthrough (code snippets)

Step 1: Inspect image, layers, and runtime
```bash
docker image ls
docker history
```

Step 2: Apply changes and rebuild
```bash
.dockerignore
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
