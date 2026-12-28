# Validation EE and RHEL 9 deployment

## Release procedure

1. Identify the custom EE actually assigned to AAP 2.7 job templates. Record immutable base digest, exact Core 2.16 patch, interpreter, collections, modules, plugins, Python packages and system libraries. Host Python 3.12 does not determine EE Python.
2. Derive a separate validation image from that base. Pin yamllint, ansible-lint, Trivy, offline data and policy. Preserve the base syntax checker. Compare pre/post manifests and probe custom modules. Reject dependency drift. If a validator conflicts, isolate it in a separately approved image and document equivalent coverage before enabling it.
3. Test clean, broken and custom-module bundles offline. Record exact output formats, exit mappings, scanner coverage, rule versions, image provenance and compatibility evidence. Publish verified images to the enterprise registry. Rebuild and requalify on each custom EE release. Leave AAP runtime images unchanged.

## Host readiness and recovery

Provision a dedicated account, subordinate UID/GID ranges, rootless storage, SELinux policy and delegated cgroups. Verify actual limit enforcement. Install the reviewed Python 3.12 virtual environment and locked FastMCP dependencies on the VM. Manage the host process with systemd under that identity, restrictive umask, protected configuration, private scratch and restart-on-failure. Verify hardening still permits rootless operation.

Provision approved images by digest before service startup. Check image identity, offline probes, rule freshness, writable private scratch, capacity and orphan recovery before readiness. Refuse traffic on failure. Smoke-test initialization, discovery, a clean validation and a timeout. For upgrade drain calls, replace the service and image manifest together and repeat probes. On failure restore the previous approved pair and recheck readiness. Keep secrets out of unit files.
