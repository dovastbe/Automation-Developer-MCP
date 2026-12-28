# list_modules · v0.1

Discover fully qualified module names. Apply the [common contract](../contracts.md) and [security controls](../security.md).

## Input and output

[Arguments](../../schemas/list_modules.input.schema.json) · [Structured result](../../schemas/list_modules.output.schema.json) · [Request](../../examples/list_modules.request.json) · [Expected result](../../examples/list_modules.response.json)

Required arguments include none. Return ok with modules in data and no findings.

## Processing

Read the EE module index including ansible.builtin. Apply optional exact collection prefix plus dot, deduplicate and sort. Never import submitted plugins.

## Exceptions

An unknown valid collection succeeds with an empty list.

## AT-03

Filter ansible.builtin and verify no third-party names. Reject a wildcard before lookup.
