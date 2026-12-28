# Common contract · v0.1

Use stateless Streamable HTTP at /mcp with FastMCP. Negotiate supported MCP versions during initialization. Advertise exactly the nine documented tools via tools/list. Examples represent tools/call params (name and arguments) and structuredContent, excluding JSON-RPC framing. Publish each input and output schema from schemas/. The aggregate request and response schemas describe the same alternatives in JSON Schema Draft 7. Validate the result against the called tool as well as the union.

Reject malformed protocol messages and unknown tools at the protocol layer. Deny unauthorized HTTP requests before parsing content. For recognized calls reaching the application, return isError true for status error and false for ok, pass or fail. Provide equivalent redacted JSON text for text clients. SDK-level argument rejection may precede dispatch. Preserve the wire request ID separately from the service-generated request_id.

## Input invariants

Discovery accepts no source. For validation supply the entire UTF-8 YAML bundle on every call. Preserve newlines and bytes. Require unique case-sensitive relative paths and an exact submitted entrypoint where specified. Empty content is valid input for a validator to assess. Reject NUL, traversal, duplicate JSON keys and undeclared options. No URLs, archives, environment overrides or local path references. Apply security checks even after schema validation.

## Results

Discovery returns ok. Completed validation returns fail if any error finding exists, otherwise pass. Warnings and info remain visible. Count errors and warnings after deduplication. Include only completed check names in declared order. Order findings by check order (policy after security), path, line, column, rule and message, missing positions first. Omit unknown positions. Use stable rule identifiers, safe messages and optional actionable remediation. Enforce these cross-field invariants separately from schema validation.

Return error without partial results if any required stage fails. INVALID_INPUT and NOT_FOUND require corrected input. BUSY may be retried with backoff. TIMEOUT requires reassessment of workload. LIMIT_EXCEEDED requires smaller input or capacity review. EE_UNAVAILABLE, VALIDATOR_ERROR and CLEANUP_FAILED require operator attention. Default retryable to false except BUSY. Never silently truncate results or infer success solely from an exit code.

## Fixtures

Compare [valid](../examples/validate_ansible.request.json), [invalid YAML](../examples/invalid.request.json) and [unsafe path](../examples/rejected.request.json) with their sibling response files. Only rejected.request.json intentionally violates the request schema. Ignore correlation IDs when comparing runs. Replace synthetic image identifiers with the approved fixture manifest during integration.
