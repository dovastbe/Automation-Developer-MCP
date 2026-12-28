# yaml_lint · v0.1

Check YAML structure and style. Apply the [common contract](../contracts.md) and [security controls](../security.md).

## Input and output

[Arguments](../../schemas/yaml_lint.input.schema.json) · [Structured result](../../schemas/yaml_lint.output.schema.json) · [Request](../../examples/yaml_lint.request.json) · [Expected result](../../examples/yaml_lint.response.json)

Required arguments include files. Return checks, errors and warnings in data, plus attributed findings. Apply the common pass/fail rule.

## Processing

Run yamllint with a pinned server profile on each file in path order. Map parser and duplicate-key violations to errors and configured style warnings to warnings. Preserve one-based positions.

## Exceptions

Syntax errors are findings. Unparseable tool output returns VALIDATOR_ERROR.

## AT-05

A duplicate mapping key produces an error at the second key. A clean fixture passes.
