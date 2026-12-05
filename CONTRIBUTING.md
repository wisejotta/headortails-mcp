# Contributing to the Roadmap

## Development workflow

1. Create a focused feature branch from `main`.
2. Link or create a GitHub issue for the work.
3. Update the relevant roadmap checkbox before or with implementation.
4. Add tests for behavior changes.
5. Run formatting, vet, tests, and container build checks.
6. Open a pull request with verification details.
7. Update `PROGRESS.md` with completed work and the next steps.

## Local validation

```bash
gofmt -w main.go *_test.go
go vet ./...
go test ./...
docker build -t headortails-mcp:test .
```

Adjust commands as the repository gains packages and workflows.

## Pull-request checklist

- [ ] Scope is limited and documented.
- [ ] Roadmap item or issue is linked.
- [ ] Tests cover changed behavior.
- [ ] No credentials or secrets are committed.
- [ ] README or roadmap documentation is updated when behavior changes.
- [ ] Docker behavior is verified.
- [ ] Rollback impact is understood.

## Progress reporting

After completing work, add a dated entry to `PROGRESS.md` containing:

- Branch or pull request
- Completed items
- Design decisions
- Verification evidence
- Remaining blockers
- Next actions
