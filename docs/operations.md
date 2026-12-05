# Operations Guide

## Current run path

```bash
docker build -t headortails-mcp .
docker run --rm -p 8080:8080 \
  -e LUNO_API_KEY_ID="$LUNO_API_KEY_ID" \
  -e LUNO_API_SECRET="$LUNO_API_SECRET" \
  -e MCP_AUTH_TOKEN="$MCP_AUTH_TOKEN" \
  -e LUNO_API_DOMAIN="api.luno.com" \
  -e ALLOW_WRITE_OPERATIONS="true" \
  headortails-mcp
```

## Health checks

### Current

```bash
curl http://localhost:8080/healthz
```

### Target

```bash
curl http://localhost:8080/healthz
curl http://localhost:8080/readyz
```

- `/healthz` should indicate gateway process liveness.
- `/readyz` should indicate that the internal MCP server is reachable.
- Readiness checks should not require bearer authentication.

## Required environment

| Variable | Purpose | Handling |
|---|---|---|
| `MCP_AUTH_TOKEN` | Public gateway bearer credential | Required; provide through a secret manager |
| `LUNO_API_KEY_ID` | Luno API key identifier | Required for Luno operations |
| `LUNO_API_SECRET` | Luno API secret | Required; never log or commit |
| `LUNO_API_DOMAIN` | Luno API host | Default: `api.luno.com` |
| `ALLOW_WRITE_OPERATIONS` | Enables official MCP write capabilities | Explicitly controlled |

## Monitoring backlog

Add monitoring for:

- HTTP request count and latency
- HTTP status classes
- Authentication failures
- MCP upstream connection failures
- Child-process restarts
- Readiness state
- Process/container restart count

Do not log bearer credentials or Luno secrets.

## Troubleshooting checklist

1. Confirm `MCP_AUTH_TOKEN` is set and the client sends the exact bearer credential.
2. Confirm `/healthz` is reachable through the deployment platform.
3. Check gateway and container logs for child-process startup errors.
4. Verify Luno credentials and domain configuration.
5. Verify that write operations are permitted both by `ALLOW_WRITE_OPERATIONS` and Luno API-key permissions.
6. Confirm the deployment terminates TLS before forwarding to port `8080`.

## Upgrade procedure

Before implementation of release automation:

1. Pin and document the Luno MCP version in the Dockerfile.
2. Build and scan the image.
3. Deploy to a staging environment.
4. Verify health and MCP requests.
5. Perform a rolling production deployment.
6. Retain the previous image for rollback.
