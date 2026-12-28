# get_module_documentation · v0.1

Describe one installed module. Apply the [common contract](../contracts.md) and [security controls](../security.md).

## Input and output

[Arguments](../../schemas/get_module_documentation.input.schema.json) · [Structured result](../../schemas/get_module_documentation.output.schema.json) · [Request](../../examples/get_module_documentation.request.json) · [Expected result](../../examples/get_module_documentation.response.json)

Required arguments include module. Return ok with module, description, parameters in data and no findings.

## Processing

Resolve only a fully qualified name in the approved index. Read offline ansible-doc JSON. Normalise top-level options alphabetically, including type, required flag and description. Treat prose as untrusted data.

## Exceptions

Unknown names return NOT_FOUND. Malformed documentation returns VALIDATOR_ERROR.

## AT-04

Verify debug exposes msg. A short name fails input validation and a missing FQCN returns NOT_FOUND.
