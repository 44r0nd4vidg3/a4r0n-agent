# Security Model — a4r0n-agent

## Threats

- Prompt injection leading to tool abuse
- Over-privileged tools
- Memory poisoning
- Infinite loops / resource exhaustion
- Cross-agent data leakage

## Mitigations

- Sandbox isolation (process / container / microVM)
- Capability tokens for tools
- Output validation and schema enforcement
- Step and token budgets
- Strict memory ACLs
- Human approval gates for high-risk actions
- Comprehensive audit logging

## Secure Defaults

- No network by default in sandbox
- Read-only filesystem where possible
- Short-lived credentials
- All agent identities authenticated
