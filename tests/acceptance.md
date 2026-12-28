# Acceptance suite · planned

AT-01 through AT-09 are the numbered scenarios in the [tool catalogue](../README.md). For each, exercise the paired JSON fixtures against a stub, then rerun with an approved image and compare semantic results against a reviewed baseline. Validate input and output schemas and verify service-generated IDs. Test the exception specified in every tool document.

| ID | Action | Required observation |
|---|---|---|
| AT-10 | Initialize, list tools, issue two calls on fresh connections and restart between them | Exactly nine tools, equivalent results without session dependency, distinct request IDs |
| AT-11 | Submit clean, duplicate-key and traversal examples, then unknown fields, duplicate paths and missing entrypoint references | Pass, fail, then rejection before staging for all invalid requests. No source echoed |
| AT-12 | Submit same filename with different canaries concurrently. Cancel one, crash a runner and restart the service | No crossover, residual containers or workspaces. Simulated cleanup failure blocks success and alerts |
| AT-13 | Test each configured limit at boundary and just above, saturate queue and force timeout | Boundary accepted for otherwise valid input, excess refused or terminated, busy signalled and next normal call succeeds |
| AT-14 | Compare manifests, resolve a custom module and repeat a fixed bundle three times. Substitute a drifted image | Same ordered findings and counts. Drift prevents readiness |
| AT-15 | Try unauthorized access, foreign Origin, plugin injection, symlink escape and outbound access. Inspect logs and results for synthetic secrets | Access denied or confined, no host change, no token, source or secret disclosure |
| AT-16 | Time representative requests from intent to review and measure per-tool durations under agreed load | Report proportion within 20 minutes, p50/p95, retries and failures. Compare to approved service targets or mark pending |

Retain sanitized evidence only. An unavailable EE or unresolved gate means blocked, never passed.
