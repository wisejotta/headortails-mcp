# Security Roadmap

This document tracks security controls for a gateway that exposes trading-adjacent write operations.

## Security principles

- Never expose Luno secrets to MCP clients or logs.
- Do not permit unauthenticated MCP traffic.
- Keep the internal MCP listener on loopback.
- Deny unsafe configuration by default.
- Prefer least privilege for Luno API keys.

## Current controls

- `MCP_AUTH_TOKEN` is required before startup.
- The public proxy removes `Authorization` before forwarding.
- The internal Luno MCP listener is loopback-only.
- The runtime container uses an unprivileged `nobody` user.
- Write operations are enabled in the README and Docker environment, subject to Luno API-key permissions.

## Required controls

### Authentication

- Use constant-time bearer-token comparison.
- Define a minimum token length and reject placeholders.
- Support token rotation without a restart if the platform provides this safely.
- Consider rate limiting authentication failures at the edge or application layer.

### Secrets

- Reject startup if required secrets are absent or clearly invalid.
- Redact authorization headers and secret values from logs.
- Supply secrets via environment variables or a secret manager.
- Never add `.env`, credentials, or secret exports to Git.

### Network

- Terminate TLS at a controlled ingress layer.
- Restrict public access to the gateway port.
- Bind upstream MCP traffic to loopback.
- Define a CORS allowlist instead of unconditional browser access.
- Apply request, body, header, and idle timeout limits.

### Luno operations

- Keep write operations disabled unless explicitly required.
- Use the minimum Luno API-key permissions necessary.
- Document every write-capable MCP operation before enabling it.
- Add audit logging for write requests without logging secret values.

## Planned threat model

Track threats and mitigations with the following categories:

- Token theft
- Brute-force authentication
- Header forwarding
- Secret disclosure
- SSRF or upstream redirection
- Excessive resource consumption
- Luno write misuse
- Container escape or privileged deployment
- Supply-chain compromise

## Vulnerability reporting

Before a public security policy exists, avoid publishing confidential vulnerability details in issues. Add `SECURITY.md` and a private reporting channel in Phase 5.
