# Decision register

## Unresolved release gates

| Open item | Owner role | Required evidence |
|---|---|---|
| EE digest | AAP owner | Identify custom base and derived validation image by registry digest and signed release manifest. No floating tag fallback. |
| Validator compatibility | Platform engineering | Pin versions after Core 2.16 dependency comparison, custom collection tests, offline Trivy coverage and exit-code fixtures. Block incompatible checks. |
| Authentication | Security owner | Approve identity mechanism, TLS termination, caller scopes, rotation and denial tests before remote access. |
| Resource limits | VM operator | Benchmark representative bundles and set byte, path, file, CPU, memory, PID, disk, output, queue, concurrency and deadline limits. Verify enforcement before accepting untrusted calls. |

Also review policy content, scanner data expiry, package pins and proposed wire fields. Record approvals in a superseding ADR with evidence.

## Accepted architecture

- [ADR-001 · Host service](adr/001.md)
- [ADR-002 · Stateless transport](adr/002.md)
- [ADR-003 · Rootless validation](adr/003.md)
- [ADR-004 · Runtime parity](adr/004.md)
- [ADR-005 · Language adapters](adr/005.md)
