# security_scan · v0.1

Detect secrets and unsafe configuration. Apply the [common contract](../contracts.md) and [security controls](../security.md).

## Input and output

[Arguments](../../schemas/security_scan.input.schema.json) · [Structured result](../../schemas/security_scan.output.schema.json) · [Request](../../examples/security_scan.request.json) · [Expected result](../../examples/security_scan.response.json)

Required arguments include files. Return checks, errors and warnings in data, plus attributed findings. Apply the common pass/fail rule.

## Processing

Run Trivy filesystem scanning with secret and misconfiguration scanners, pinned offline rules and no updates. Merge enterprise policy findings here. Inspect YAML structurally for prohibited privilege escalation under the proposed fixture policy. Redact matches before output.

## Exceptions

Unavailable rules or scanner failure must return an error, never a clean scan.

## AT-08

A synthetic secret fixture triggers its rule without leaking the value. Under fixture policy become true reports POLICY-001.
