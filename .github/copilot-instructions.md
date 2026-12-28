# Automation Developer MCP

Read README.md, docs/decisions.md, specs/contracts.md, specs/security.md and the relevant specs/tools document before proposing changes. Follow tasks/roadmap.md in order. Select one requested task, identify its requirement and failing acceptance test, then propose the smallest change. Stop for conflicting specifications. Keep v0.1 documentation-only until implementation is explicitly requested.

Preserve RHEL 9, host Python 3.12 FastMCP, systemd, stateless Streamable HTTP and rootless offline validation. Never install validators on the host, execute plays, accept arbitrary commands, introduce persistent project state or upgrade Core. Keep Terraform out of this release. Never invent image IDs, credentials, validator pins or limits.

Use fixtures without secrets. Pair contract changes with schemas, examples, tests and decision records. Report files changed, tests actually run, gaps and unresolved gates. Never claim integration success from fixture checks alone.
