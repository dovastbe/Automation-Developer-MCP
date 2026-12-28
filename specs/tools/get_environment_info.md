# get_environment_info · v0.1

Report the approved runtime fingerprint. Apply the [common contract](../contracts.md) and [security controls](../security.md).

## Input and output

[Arguments](../../schemas/get_environment_info.input.schema.json) · [Structured result](../../schemas/get_environment_info.output.schema.json) · [Request](../../examples/get_environment_info.request.json) · [Expected result](../../examples/get_environment_info.response.json)

Required arguments include none. Return ok with core, python, base_digest, validators in data and no findings.

## Processing

Read the signed-off image manifest and offline version probes. Distinguish EE Python from host Python. Return the base digest and sorted validator versions.

## Exceptions

Core drift or an unreadable manifest returns EE_UNAVAILABLE.

## AT-01

Compare both digests and versions with the release record. Change Core in a fixture and expect refusal.
