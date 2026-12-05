# Architecture

## Current architecture

```text
ChatGPT or MCP client
        |
        | HTTPS
        v
headortails-mcp :8080
  - bearer authentication
  - reverse proxy
  - health endpoint
        |
        | HTTP loopback
        v
luno-mcp :8081
        |
        | Luno API credentials
        v
Luno API
```

The Go process launches `luno-mcp` as a child process. The MCP server listens only on loopback by default. External traffic reaches the gateway on port `8080`.

## Components

### Public gateway

- Validates `Authorization: Bearer <MCP_AUTH_TOKEN>`.
- Exposes `/healthz`.
- Forwards MCP traffic to `127.0.0.1:8081`.
- Removes the gateway authorization header before forwarding.

### Internal MCP server

- Runs the official `luno-mcp` binary.
- Uses environment variables for Luno credentials and domain configuration.
- Enables write operations when `ALLOW_WRITE_OPERATIONS=true`.

### Container

- Build stage compiles the Go gateway.
- Runtime stage uses Alpine Linux.
- The gateway runs as `nobody`.

## Security boundaries

- `MCP_AUTH_TOKEN` protects the public gateway.
- Luno credentials stay inside the server environment.
- The internal MCP listener should remain loopback-only.
- An upstream layer should terminate TLS in production.

## Target reliability behavior

- `/healthz`: gateway process is alive.
- `/readyz`: gateway and internal MCP process are ready.
- The child process is supervised and bounded against rapid restart loops.
- HTTP and proxy shutdown are coordinated during container termination.

## Target deployment boundaries

Production deployments should place the container behind TLS termination and restrict inbound access to the gateway. Secrets should be supplied through a secret manager or platform environment injection rather than committed files.
