# Renovate Terraform Stacks reproduction

Minimal reproduction for [renovatebot/renovate#48571](https://github.com/renovatebot/renovate/pull/48571).

## Current behavior

Without Stacks support, Renovate only matches `*.tf` / `*.tofu` and only extracts `required_providers` nested under `terraform {}`.

It does **not** update top-level `required_providers` in `providers.tfcomponent.hcl`.

## Expected behavior

Renovate matches `*.tfcomponent.hcl` and updates providers declared in a top-level `required_providers` block (Terraform Stacks).

For this repo, that means bumping `hashicorp/null` in `providers.tfcomponent.hcl` (and the sibling `.terraform.lock.hcl` when present).

## Files

- `providers.tfcomponent.hcl` — Stacks providers with outdated `hashicorp/null` `3.2.0`
- `.terraform.lock.hcl` — lockfile for that pin
- `renovate.json` — terraform manager only

## Related

- PR: https://github.com/renovatebot/renovate/pull/48571
