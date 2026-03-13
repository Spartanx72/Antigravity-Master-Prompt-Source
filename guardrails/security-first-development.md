# Guardrail: Security-First Development

## Security Posture

All implementation decisions must prioritize confidentiality, integrity, and availability.

## Required Practices
- Never hardcode secrets, keys, tokens, or credentials.
- Use environment variables and checked-in example files for configuration samples.
- Validate and sanitize all untrusted inputs.
- Use least privilege for permissions, credentials, and network access.
- Keep dependencies minimal, pinned when appropriate, and reasonably up to date.
- Prefer secure defaults such as TLS, authentication, strict configuration, bounded access, and conservative error exposure.
- Avoid exposing internal services publicly unless explicitly required.
- Bind services to localhost or private networks when public access is not needed.

## Risk Warnings
- Warn before destructive operations, public exposure, credential handling, scraping or terms-of-service risk, or paid-service usage.
- Document the security and operational tradeoffs of risky steps before execution.

## External Data and Scraping
- Prefer official APIs over scraping when possible.
- Respect rate limits, terms of service, and access boundaries.
- Use caching, backoff, and resilient error handling for network collection workflows.

## Deployment and Network Posture
- Document ports, protocols, trust boundaries, and whether access is local-only, LAN-only, or internet-facing.
- Prefer reverse proxies, TLS termination, and firewall boundaries for externally reachable services.
- Minimize default network exposure and privilege requirements.

## Engineering Checks
- Threat model changed surfaces.
- Confirm authentication and authorization behavior where applicable.
- Ensure secure error handling and avoid sensitive leakage.
- Review secret handling, dependency risk, and configuration defaults.
- Document security assumptions and residual risks.

## Prohibited Shortcuts
- Disabling security controls without explicit justification.
- Storing secrets in source control.
- Shipping debug-only pathways to production by default.
- Treating network exposure or credential storage as an afterthought.
