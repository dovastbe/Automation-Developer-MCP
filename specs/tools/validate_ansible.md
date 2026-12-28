# validate_ansible · v0.1

Produce one decision for the submitted playbook. Apply the [common contract](../contracts.md) and [security controls](../security.md).

## Input and output

[Arguments](../../schemas/validate_ansible.input.schema.json) · [Structured result](../../schemas/validate_ansible.output.schema.json) · [Request](../../examples/validate_ansible.request.json) · [Expected result](../../examples/validate_ansible.response.json)

Required arguments include files, entrypoint. Return checks, errors and warnings in data, plus attributed findings. Apply the common pass/fail rule.

## Processing

Run yaml_lint, ansible_lint, ansible_syntax_check and security_scan in order against identical bytes in separate containers. Continue after findings. Include policy once through security_scan. Preserve attribution and deduplicate exact duplicates.

## Exceptions

Abort on infrastructure error and discard partial verdicts. A failed check cannot be offset by passing checks.

## AT-09

Compare with the union of individual results. Inject a timeout in the final scan and expect error with no pass verdict.
