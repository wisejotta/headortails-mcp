# Headortails MCP Roadmap

This roadmap converts the repository's current MVP into a secure, observable, testable production gateway.

Status legend: `Complete`, `In progress`, `Planned`, `Blocked`, `Deferred`.

## Roadmap summary

| Phase | Objective | Status |
|---|---|---|
| 0. Baseline | Capture current architecture and gaps | Complete |
| 1. Secure foundation | Harden startup, authentication, and configuration | Planned |
| 2. Reliability | Add readiness, process supervision, and graceful shutdown | Planned |
| 3. Quality | Add unit/integration tests and CI | Planned |
| 4. Operations | Add observability, metrics, and deployment guidance | Planned |
| 5. Governance | Add repository policies and contribution process | Planned |
| 6. Release | Establish versioning, supply-chain controls, and releases | Planned |

## Phase 0 — Baseline

- [x] Document current four-file MVP.
- [x] Document architecture: external HTTPS client → Go gateway → loopback Luno MCP.
- [x] Identify missing tests, CI, readiness, process supervision, and repository governance.
- [x] Create a trackable branch for roadmap documentation.

## Phase 1 — Secure foundation

- [ ] Validate all required environment variables at startup.
- [ ] Require strong `MCP_AUTH_TOKEN` configuration.
- [ ] Compare bearer tokens in constant time.
- [ ] Define an explicit CORS allowlist policy.
- [ ] Limit request and proxy timeouts.
- [ ] Prevent forwarding the gateway authorization credential to the upstream process.
- [ ] Add secret handling and startup error guidance.

**Acceptance criteria:**

- The process refuses to start with missing or invalid required configuration.
- Unauthorized requests receive `401` and cannot reach the upstream MCP.
- Gateway credentials are not forwarded upstream.
- Security-sensitive behavior has tests.

## Phase 2 — Reliability

- [ ] Add `/readyz` readiness reporting based on upstream availability.
- [ ] Add Docker `HEALTHCHECK` support.
- [ ] Detect and report child-process startup failures.
- [ ] Restart or replace an unexpectedly exited Luno MCP process with bounded backoff.
- [ ] Add proxy error handling and upstream timeouts.
- [ ] Verify graceful shutdown for both HTTP and child processes.

**Acceptance criteria:**

- `/healthz` means the gateway is alive.
- `/readyz` means the gateway can forward MCP traffic.
- Container shutdown stops both processes cleanly.
- Upstream failures return controlled errors instead of hanging requests.

## Phase 3 — Quality and CI

- [ ] Split gateway setup into testable packages/functions.
- [ ] Add unit tests for authentication, configuration, routing, and shutdown.
- [ ] Add integration tests with a fake upstream server.
- [ ] Add Go formatting and vet checks.
- [ ] Add GitHub Actions for tests and Docker builds.
- [ ] Publish test coverage for visibility.

**Acceptance criteria:**

- Pull requests run formatting, vet, tests, and image builds.
- Critical gateway behavior is covered by automated tests.
- CI refuses merges for failing checks.

## Phase 4 — Operations and observability

- [ ] Add structured JSON logging.
- [ ] Add request IDs and redaction for sensitive headers.
- [ ] Add Prometheus metrics for request count, latency, status, and readiness.
- [ ] Document log and metric conventions.
- [ ] Add Docker Compose and optional reverse-proxy examples.
- [ ] Add deployment troubleshooting guidance.

**Acceptance criteria:**

- Operators can distinguish gateway, upstream, and authorization failures.
- Logs contain no bearer tokens or Luno secrets.
- Readiness and traffic metrics are queryable.

## Phase 5 — Repository governance

- [ ] Add a repository description and topics.
- [ ] Add `.gitignore` and `.env.example`.
- [ ] Add `LICENSE`.
- [ ] Add `CONTRIBUTING.md` and `SECURITY.md`.
- [ ] Add issue and pull-request templates.
- [ ] Add branch protection and required status checks.
- [ ] Add dependency and container update automation.

**Acceptance criteria:**

- Contributors have a documented setup and review process.
- Security reports have a private reporting path.
- Merges require passing CI and review.

## Phase 6 — Release and supply chain

- [ ] Establish semantic version tags.
- [ ] Generate release notes and changelogs.
- [ ] Pin and update the official Luno MCP version deliberately.
- [ ] Add container image scanning and SBOM generation.
- [ ] Configure image signing and verification if registry support is available.
- [ ] Document rollback and upgrade procedures.

**Acceptance criteria:**

- Releases are reproducible and traceable to a commit/tag.
- Container changes and upstream MCP upgrades are independently visible.
- Operators have tested upgrade and rollback procedures.

## Progress update process

Update `PROGRESS.md` after each implementation or review session with:

1. Date and branch or pull request.
2. Completed work.
3. Blockers or decisions.
4. Verification performed.
5. Next three actions.

Keep checkbox status synchronized between this roadmap and GitHub issues or project items.
