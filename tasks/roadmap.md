# Implementation backlog

Work top to bottom after explicit implementation approval. Each phase depends on the preceding evidence. Keep each checkbox independently reviewable.

## 0 · Baseline
- [ ] Review proposed fields and policy with consumers. Validate all fixture pairs, including the negative request (AT-11).
- [ ] Assign owners and record decisions for all four release gates.

## 1 · Service contract
- [ ] Build loopback FastMCP discovery with fake adapters and contract tests (AT-10).
- [ ] Implement bounded admission, typed errors and redacted results (AT-11, AT-15).

## 2 · Isolation and image
- [ ] Qualify the validation EE against the enterprise manifest (AT-14).
- [ ] Implement private staging, rootless execution, cancellation and recovery (AT-12–13). Block real inputs until isolation passes.

## 3 · Discovery
- [ ] Implement fingerprint and collections first (AT-01–02).
- [ ] Add module index and documentation (AT-03–04).

## 4 · Validation
- [ ] Deliver YAML, Ansible lint and syntax adapters one at a time (AT-05–07).
- [ ] Qualify security and policy rules, then aggregate results (AT-08–09).

## 5 · Operational acceptance
- [ ] Exercise authentication, redaction, resource controls and rollback on RHEL 9 (AT-12–15).
- [ ] Run timed user journeys (AT-16). Attach evidence and obtain release review before exposing the endpoint.

For each task record requirement IDs, test inputs, expected and actual results, rule/image versions, remaining risks and reviewer. Update contracts and examples together.
