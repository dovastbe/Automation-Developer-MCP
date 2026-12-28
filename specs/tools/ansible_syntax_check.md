# ansible_syntax_check · v0.1

Parse a playbook without running tasks. Apply the [common contract](../contracts.md) and [security controls](../security.md).

## Input and output

[Arguments](../../schemas/ansible_syntax_check.input.schema.json) · [Structured result](../../schemas/ansible_syntax_check.output.schema.json) · [Request](../../examples/ansible_syntax_check.request.json) · [Expected result](../../examples/ansible_syntax_check.response.json)

Required arguments include files, entrypoint. Return checks, errors and warnings in data, plus attributed findings. Apply the common pass/fail rule.

## Processing

Resolve entrypoint against submitted paths. Invoke ansible-playbook with mandatory --syntax-check and fixed inert local inventory. Confine imports to staged content and approved EE assets. No check-mode run.

## Exceptions

Unknown actions and malformed plays yield errors. Launch failure returns VALIDATOR_ERROR.

## AT-07

A nonexistent action fails. An otherwise valid task that would write a marker leaves no marker.
