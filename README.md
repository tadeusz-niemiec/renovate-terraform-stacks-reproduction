# Renovate Terraform Stacks reproduction

Minimal reproduction for [renovatebot/renovate#48571](https://github.com/renovatebot/renovate/pull/48571): Renovate should detect and bump providers declared in a top-level `required_providers` block inside `.tfcomponent.hcl` (Terraform Stacks).

## What this proves

- File: `providers.tfcomponent.hcl`
- Manager: `terraform`
- Dependency: `hashicorp/null` pinned to an outdated exact version so Renovate can open an update PR.

## How to reproduce

With a Renovate build that includes Terraform Stacks / `.tfcomponent.hcl` support (see PR #48571), run against this repository. Renovate should propose bumping `null` in `providers.tfcomponent.hcl`.
