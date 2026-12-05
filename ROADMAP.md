# Headortails MCP Roadmap

This roadmap converts the repository's MVP into a secure, reliable, observable, and release-ready MCP gateway. It is the planning source for implementation work and should be kept synchronized with `PROGRESS.md` and GitHub issues.

**Repository:** [wisejotta/headortails-mcp](https://github.com/wisejotta/headortails-mcp)  
**Current phase:** Phase 1 — Secure foundation  
**Last reviewed:** 2026-12-05  
**Branch:** `docs/roadmap-progress`

## How to follow this roadmap

Use this section to turn the plan into maintained implementation work.

### 1. Merge the planning documentation first

1. Open a pull request from `docs/roadmap-progress` to `main`.
2. Review the roadmap, progress report, architecture, operations, security, and contributing guides together.
3. Merge only after checking that the documentation matches the repository's actual state.
4. Link the merged documentation from `README.md` so it is discoverable from the default branch.

The documentation branch is planning evidence, not completed application implementation.

### 2. Convert the roadmap into issues

Create one issue for each scoped deliverable. Prefer deliverables with an explicit roadmap ID, such as `R1.1` or `R1.2`, rather than creating one issue for an entire phase.

Each issue should include:

- One roadmap ID.
- `P0`, `P1`, or `P2` priority.
- The scope and out-of-scope behavior.
- Acceptance criteria copied or linked from this roadmap.
- Dependencies and required tests.
- Documentation that must change.
- A rollback or failure-impact statement.

Use the issue template at the end of this document.

### 3. Use GitHub Projects for status

If a project board is enabled, map each roadmap issue to this workflow:

```text
Backlog → Ready → In progress → In review → Done
```

Use the board only to track work location; keep status and evidence in the issue and `PROGRESS.md`.

Optional project fields:

| Field | Example |
|---|---|
| Roadmap ID | R1.2 |
| Priority | P0 |
| Milestone | Secure foundation |
| Owner | Repository maintainer |
| Branch | `feat/config-validation` |
| Pull request | PR URL |
| Verification | CI run or test command |

### 4. Recommended implementation order

Implement in dependency order:

1. R1.1 configuration validation.
2. R1.2 constant-time bearer authentication and credential stripping.
3. R1.3 HTTP/proxy timeout and error boundaries.
4. R1.4 secret and environment handling.
5. R2.1 health and readiness separation.
6. R2.2 child-process supervision.
7. R2.3 graceful shutdown.
8. R3 testability, unit/integration tests, and CI.
9. R4 structured logs, metrics, and deployment documentation.
10. R5 repository governance and required checks.
11. R6 release and supply-chain automation.

Do not add process restart behavior, metrics, or deployment automation before the gateway's configuration and authentication behavior has tests.

### 5. Use one focused pull request per deliverable

Create a branch for each issue, for example:

```text
feat/config-validation
fix/bearer-authentication
feat/readiness-endpoint
feat/mcp-lifecycle-tests
ci/go-and-docker-checks
```

Each pull request should:

- Link the roadmap issue.
- Explain the runtime behavior change.
- Include unit or integration tests.
- Update README or operations/security documentation when behavior changes.
- Include verification commands and CI evidence.
- Explain rollback or failure impact.

Do not combine unrelated hardening work in one PR.

### 6. Maintain progress after every implementation session

Update [`PROGRESS.md`](PROGRESS.md) after an implementation or review session, even when work is incomplete.

Record:

- Date and branch or pull request.
- Roadmap IDs touched.
- Work completed.
- Tests run and their result.
- Design decisions.
- Blockers and required owners.
- Remaining risks.
- Next actions.

Use this status-transition rule:

| State | When to use |
|---|---|
| `Planned` | No implementation has started |
| `In progress` | A branch or PR actively implements the item |
| `Blocked` | External input or a dependency prevents implementation |
| `Complete` | Work is merged and verified according to the completion rule |
| `Deferred` | Work is intentionally postponed; document why |

### 7. Do not mark an item complete prematurely

An item is `Complete` only when:

- It is merged to `main` or the repository's approved release branch.
- Automated tests cover the changed behavior.
- Documentation reflects the behavior.
- Verification evidence is available.
- The issue or project item is closed.
- The roadmap checkbox and `PROGRESS.md` agree with the merged state.

A pull request being open or a local test passing is not completion.

### 8. Use the progress report as the session index

Keep `PROGRESS.md` as a concise evidence log. It should answer:

- What is complete?
- What changed since the last session?
- What evidence proves it?
- What is blocked or risky?
- What is the next three-item sequence?

Avoid copying entire PR descriptions into the progress report. Link to the PR or commit and summarize the result.

### 9. Start implementation safely

Before writing application code:

1. Add tests or a fake upstream.
2. Define environment-variable defaults and failures.
3. Preserve existing `/healthz` behavior unless a change is intentional.
4. Keep the loopback MCP listener isolated.
5. Never log or commit Luno credentials or bearer tokens.
6. Verify write-operation behavior against Luno API-key permissions.

### 10. Review each completed phase

Before moving to the next phase:

- Confirm acceptance criteria are met.
- Confirm no known P0 gap was accidentally deferred.
- Run the documented test and build commands.
- Update release or deployment documentation.
- Record the phase review in `PROGRESS.md`.
- Close or update remaining issues rather than silently carrying boxes forward.

## Status and priority definitions

### Status

| Status | Meaning |
|---|---|
| `Complete` | Implemented, tested, documented, and verified |
| `In progress` | Active implementation work with a named branch or PR |
| `Planned` | Approved work, but implementation has not started |
| `Blocked` | Work is awaiting an external decision or dependency |
| `Deferred` | Work is intentionally postponed with a recorded reason |

### Priority

| Priority | Meaning |
|---|---|
| `P0` | Required for safe or functioning production use |
| `P1` | Needed for reliable operation or maintainability |
| `P2` | Operational maturity or optional optimization |

## Release overview

| ID | Phase | Priority | Status | Primary outcome |
|---|---|---|---|---|
| R0 | Baseline | P0 | Complete | Current implementation and gaps documented |
| R1 | Secure foundation | P0 | Planned | Safe startup, authentication, and configuration |
| R2 | Reliability | P0 | Planned | Upstream readiness, supervision, and shutdown |
| R3 | Quality and CI | P0 | Planned | Automated verification and repeatable builds |
| R4 | Operations | P1 | Planned | Useful logs, metrics, and deployment guidance |
| R5 | Repository governance | P1 | Planned | Consistent contribution and security processes |
| R6 | Releases and supply chain | P1 | Planned | Reproducible releases and upgrades |

## Completion rule

An item is `Complete` only when all applicable requirements are satisfied:

- Implementation is merged to `main`.
- Automated tests cover the changed behavior.
- README or operational documentation reflects the change.
- Verification evidence is recorded in `PROGRESS.md`.
- The associated checkbox and GitHub issue or project item are updated.

## R0 — Baseline

**Status:** Complete  
**Priority:** P0

- [x] Inventory repository files and current runtime behavior.
- [x] Document the MVP architecture and trust boundaries.
- [x] Document known security and reliability gaps.
- [x] Create a dedicated documentation branch.
- [x] Establish roadmap and progress-report conventions.

**Exit evidence:** `main.go`, `Dockerfile`, `README.md`, `ROADMAP.md`, and `PROGRESS.md` describe the current MVP consistently.

## R1 — Secure foundation

**Status:** Planned  
**Priority:** P0  
**Depends on:** R0

### R1.1 Configuration validation

- [ ] Validate `MCP_AUTH_TOKEN` during startup.
- [ ] Validate `LUNO_API_KEY_ID`, `LUNO_API_SECRET`, and `LUNO_API_DOMAIN` according to documented requirements.
- [ ] Validate boolean environment-variable values.
- [ ] Reject empty, whitespace-only, placeholder, or conflicting values.
- [ ] Report missing configuration without printing secret values.

**Acceptance criteria:**

- A missing required variable exits with a nonzero status and one actionable error.
- A placeholder or malformed secret does not reach a running state.
- Unit tests cover valid, missing, blank, and malformed values.

### R1.2 Gateway authentication

- [ ] Use constant-time bearer-token comparison.
- [ ] Require an exact `Bearer` authentication scheme.
- [ ] Keep the gateway's `Authorization` header out of upstream requests.
- [ ] Return `401` and `WWW-Authenticate` for unauthenticated MCP traffic.
- [ ] Apply rate limiting or rely on a documented ingress-level limit before the service is exposed publicly.

**Acceptance criteria:**

- Valid credentials reach the upstream only as authorized MCP traffic.
- Invalid, missing, malformed, and incorrectly cased credentials receive `401`.
- Authentication failures do not expose token or secret values in logs or responses.

### R1.3 HTTP and proxy boundaries

- [ ] Bind the external listener to the documented container port.
- [ ] Keep the Luno MCP listener on loopback.
- [ ] Set HTTP read, write, idle, and proxy timeouts.
- [ ] Set request-header and request-body limits appropriate for MCP traffic.
- [ ] Define an explicit CORS policy when browser clients are supported.
- [ ] Return controlled `502`/`503` proxy errors when upstream service is unavailable.

**Acceptance criteria:**

- No upstream listener is publicly exposed by the container configuration.
- Tests verify timeout and proxy-error behavior.
- Default CORS behavior is documented and fail-safe.

### R1.4 Secret handling

- [ ] Add `.gitignore` entries for local secret and environment files.
- [ ] Add a non-secret `.env.example` with safe placeholder values.
- [ ] Document secret rotation and platform secret-manager usage.
- [ ] Verify logs and responses cannot contain bearer tokens or Luno secrets.

**Acceptance criteria:**

- Repository scanning finds no credential or secret values.
- Log and response tests include sensitive-value redaction cases.

## R2 — Reliability and process lifecycle

**Status:** Planned  
**Priority:** P0  
**Depends on:** R1

### R2.1 Health and readiness

- [ ] Preserve `/healthz` as a process-liveness endpoint.
- [ ] Add `/readyz` for dependency and upstream readiness.
- [ ] Return stable JSON status objects and HTTP status codes.
- [ ] Add Docker `HEALTHCHECK` or deployment-specific readiness probes.

**Acceptance criteria:**

- `/healthz` succeeds when the HTTP process is responsive.
- `/readyz` fails when the internal MCP process is stopped or unreachable.
- Readiness and liveness checks do not require bearer authentication.

### R2.2 Child-process supervision

- [ ] Report child startup success or failure explicitly.
- [ ] Detect unexpected child exit and expose its status internally.
- [ ] Implement bounded restart backoff with a configurable restart policy.
- [ ] Stop restarting after a safe failure threshold and remain unhealthy.
- [ ] Prevent concurrent startup or process replacement races.

**Acceptance criteria:**

- Startup waits for an actionable upstream-readiness state or fails.
- Repeated failures do not create an uncontrolled restart loop.
- Tests simulate startup failure, unexpected exit, and repeated crashes.

### R2.3 Graceful shutdown

- [ ] Handle `SIGINT` and `SIGTERM` once and consistently.
- [ ] Stop accepting HTTP requests before shutdown completes.
- [ ] Drain active requests within a documented timeout.
- [ ] Stop the Luno MCP child process and reap it.
- [ ] Exit with a failure status for fatal shutdown conditions.

**Acceptance criteria:**

- Container shutdown stops both processes within the configured deadline.
- Tests verify request draining and child-process termination.

## R3 — Quality and CI

**Status:** Planned  
**Priority:** P0  
**Depends on:** R1

### R3.1 Testability

- [ ] Extract configuration loading and validation into testable code.
- [ ] Extract authentication and routing middleware into testable handlers.
- [ ] Create a child-process manager interface for lifecycle tests.
- [ ] Add a fake loopback upstream for integration tests.

**Acceptance criteria:**

- Runtime behavior can be tested without a real Luno account.
- HTTP and process lifecycle behavior are testable with standard Go tooling.

### R3.2 Automated tests

- [ ] Add unit tests for configuration, authentication, health, readiness, and shutdown.
- [ ] Add integration tests for authorized forwarding and credential stripping.
- [ ] Add integration tests for upstream failure and recovery behavior.
- [ ] Establish and document an initial coverage baseline.

**Recommended baseline:**

- 80% statement coverage for package-level gateway logic.
- 100% coverage of security-sensitive branches.
- 100% coverage of configuration validation outcomes.

The initial baseline is a target, not a reason to lower test quality or exclude integration failures.

### R3.3 GitHub Actions

- [ ] Add formatting and `go vet` checks.
- [ ] Add `go test ./...` on supported Go versions.
- [ ] Build the Docker image for pull requests and pushes.
- [ ] Add dependency and container vulnerability checks.
- [ ] Make required checks block merging.

**Acceptance criteria:**

- A pull request cannot merge if formatting, vet, tests, or Docker build fails.
- CI emits verification logs and artifacts for failure diagnosis.

## R4 — Operations and observability

**Status:** Planned  
**Priority:** P1  
**Depends on:** R2, R3

### R4.1 Structured logging

- [ ] Emit structured logs with timestamp, level, component, event, and trace/request ID.
- [ ] Redact bearer and Luno secret values.
- [ ] Add separate events for startup, shutdown, child lifecycle, auth failure, and upstream failure.

**Acceptance criteria:**

- Logs support filtering by request or process event.
- Redaction tests cover header, query, and error-message cases.

### R4.2 Metrics and tracing

- [ ] Add request count and latency metrics.
- [ ] Add status-code and route-class metrics without unbounded labels.
- [ ] Add authentication-failure and upstream-failure counters.
- [ ] Add child-process restart and readiness metrics.
- [ ] Document optional distributed tracing if MCP clients provide trace context.

**Acceptance criteria:**

- Operators can identify dependency failure, auth failure, or HTTP saturation.
- Metric names and cardinality conventions are documented.

### R4.3 Deployment documentation

- [ ] Add Docker Compose for local development.
- [ ] Add reverse-proxy or TLS termination examples.
- [ ] Add Kubernetes or platform-neutral health probe examples.
- [ ] Document resource limits, scaling assumptions, and log retention.
- [ ] Add an incident and rollback checklist.

**Acceptance criteria:**

- A first-time operator can deploy locally from documented commands.
- Health probes and secret handling are safe in production examples.

## R5 — Repository governance

**Status:** Planned  
**Priority:** P1  
**Depends on:** R3

- [ ] Add repository description and relevant topics.
- [ ] Add `.gitignore`, `.env.example`, and license selection.
- [ ] Add `CONTRIBUTING.md`, `SECURITY.md`, and `CODE_OF_CONDUCT.md` when applicable.
- [ ] Add issue and pull-request templates.
- [ ] Add branch protection and required status checks.
- [ ] Enable dependency, container, and secret-scanning automation.
- [ ] Define maintainer review and merge responsibilities.

**Acceptance criteria:**

- Public contribution and security reporting paths are discoverable.
- The `main` branch requires review and passing CI.
- Repository automation is documented and does not expose secrets.

## R6 — Releases and supply chain

**Status:** Planned  
**Priority:** P1  
**Depends on:** R3, R4

- [ ] Establish semantic versioning and release-tag rules.
- [ ] Pin the official Luno MCP version and isolate upstream upgrades.
- [ ] Generate release notes and a changelog.
- [ ] Add container image scanning and SBOM generation.
- [ ] Sign or attest releases when registry tooling supports it.
- [ ] Publish upgrade and rollback procedures.
- [ ] Add a supported Go and container platform matrix.

**Acceptance criteria:**

- A release is traceable to a tag and source commit.
- Gateway and upstream MCP versions are visible in release artifacts.
- An image can be scanned, verified, upgraded, and rolled back.

## Issue breakdown format

Create one issue per deliverable using this structure:

```markdown
## Summary

## Priority
P0 / P1 / P2

## Roadmap ID
R1.2

## Scope

## Acceptance criteria

## Dependencies

## Test plan

## Documentation updates

## Rollback or failure impact
```

## Progress synchronization

At the start of work:

1. Set the roadmap item to `In progress`.
2. Link the branch or pull request.
3. Record the owner and target outcome.

At the end of work:

1. Record verification in `PROGRESS.md`.
2. Update the roadmap checkbox and status.
3. Link merged commit or pull request evidence.
4. Identify the next three items.
