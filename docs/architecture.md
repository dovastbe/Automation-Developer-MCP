# Solution and technical architecture

[Solution](diagrams/solution-overview.mmd) · [Components](diagrams/components.mmd) · [Deployment](diagrams/deployment.mmd) · [Sequence](diagrams/sequence.mmd)

The internal AI platform owns dialogue and retries. FastMCP handles discovery and dispatch at /mcp. Each call crosses an admission boundary before any file is staged. A request coordinator assigns a correlation ID, enforces a deadline and owns cleanup. Discovery adapters read approved image metadata. Validation adapters translate typed inputs into fixed argument vectors. Only the runner manages Podman. Parsers translate version-specific reports into the shared finding model. Return a decision only after cleanup.

Keep transport, domain contracts, workspace lifecycle, runner and language adapters independently testable. Configuration and approved image metadata are read-only deployment inputs. No database, session affinity, persistent project cache or cross-call workspace. Operational metrics cannot reconstruct source.

## Extension boundary

A future Terraform adapter registers separate names, HCL schemas and an approved tool image. Reuse admission, resource controls, cleanup and finding semantics with a versioned check enum extension. Review provider downloads, state access and backend isolation before introducing any Terraform operation. No Terraform tools in v0.1.
