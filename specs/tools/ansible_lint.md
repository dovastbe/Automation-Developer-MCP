# ansible_lint · v0.1

Check Ansible authoring quality. Apply the [common contract](../contracts.md) and [security controls](../security.md).

## Input and output

[Arguments](../../schemas/ansible_lint.input.schema.json) · [Structured result](../../schemas/ansible_lint.output.schema.json) · [Request](../../examples/ansible_lint.request.json) · [Expected result](../../examples/ansible_lint.response.json)

Required arguments include files. Return checks, errors and warnings in data, plus attributed findings. Apply the common pass/fail rule.

## Processing

Run ansible-lint offline with trusted configuration and explicit file list. Disable fixes and dependency installation. Map rule IDs and warning classifications from structured results.

## Exceptions

Missing referenced modules are findings when identified by a rule. Missing executable is EE_UNAVAILABLE.

## AT-06

An unnamed task triggers the configured name rule. Verify files remain byte-identical.
