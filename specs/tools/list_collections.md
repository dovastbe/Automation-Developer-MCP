# list_collections · v0.1

Inventory installed collections. Apply the [common contract](../contracts.md) and [security controls](../security.md).

## Input and output

[Arguments](../../schemas/list_collections.input.schema.json) · [Structured result](../../schemas/list_collections.output.schema.json) · [Request](../../examples/list_collections.request.json) · [Expected result](../../examples/list_collections.response.json)

Required arguments include none. Return ok with collections in data and no findings.

## Processing

Read offline collection metadata from approved search paths. Sort by namespace.name and reject conflicting versions. Exclude filesystem locations.

## Exceptions

Conflicting identities return VALIDATOR_ERROR.

## AT-02

Two unsorted fixtures appear once each in order. An empty inventory yields an empty array.
