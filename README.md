# Automation Developer MCP
Spec-Driven Development Starter Kit · v0.1

Start with the [vision](docs/product-vision.md), [architecture](docs/architecture.md) and [open decisions](docs/decisions.md). Open this folder as the VS Code workspace. Review the [Copilot instructions](.github/copilot-instructions.md), then select one [phase](tasks/roadmap.md) and its [acceptance tests](tests/acceptance.md).

## Specification index

[Requirements](specs/requirements.md) · [Contracts](specs/contracts.md) · [Security](specs/security.md) · [EE and deployment](specs/deployment.md)

- [get_environment_info](specs/tools/get_environment_info.md) — Report the approved runtime fingerprint
- [list_collections](specs/tools/list_collections.md) — Inventory installed collections
- [list_modules](specs/tools/list_modules.md) — Discover fully qualified module names
- [get_module_documentation](specs/tools/get_module_documentation.md) — Describe one installed module
- [yaml_lint](specs/tools/yaml_lint.md) — Check YAML structure and style
- [ansible_lint](specs/tools/ansible_lint.md) — Check Ansible authoring quality
- [ansible_syntax_check](specs/tools/ansible_syntax_check.md) — Parse a playbook without running tasks
- [security_scan](specs/tools/security_scan.md) — Detect secrets and unsafe configuration
- [validate_ansible](specs/tools/validate_ansible.md) — Produce one decision for the submitted playbook

This is a design baseline only. The platform, EE lineage, stateless model and catalogue follow the discussion. Field names, error semantics, policy examples, thresholds for passing and test fixtures are proposed for review where the available discussion lacked detail. No service, build or deployment is included. All sample versions, digests and results are illustrative.
