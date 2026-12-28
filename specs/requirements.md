# Requirements and evidence

| ID | Required behaviour | Evidence |
|---|---|---|
| FR1 | Discover environment, collections, modules and options offline from the deployed EE | AT-01–04 |
| FR2 | Validate individual bundles and combine all required checks with policy attribution | AT-05–09 |
| FR3 | Support initialization, discovery and independent calls without retained project state | AT-10 |
| FR4 | Distinguish invalid code from unavailable validation and malformed input | AT-11 |
| NFR1 | Isolate concurrent calls and remove data on every exit path | AT-12 |
| NFR2 | Bound work, fail closed and recover after exhaustion | AT-13 |
| NFR3 | Preserve runtime parity and reproducibility for fixed image, rules and source | AT-14 |
| NFR4 | Protect source and enforce access controls | AT-15 |
| NFR5 | Measure service and workflow performance independently | AT-16 |

Record duration, queue wait, tool, outcome, finding counts, EE digest and correlation ID only from allowlisted fields. Track p50/p95 latency, timeout rate, busy responses and cleanup failures by tool. Alert on cleanup failure and quarantine affected capacity. Agree latency and load targets from controlled VM trials. The 20-minute product goal is an end-to-end measure.
