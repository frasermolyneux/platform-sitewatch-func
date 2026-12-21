# Copilot instructions

- This repository owns a .NET 11 isolated Azure Functions workload for scheduled external
  availability checks, Application Insights availability telemetry, health endpoints, and its
  Terraform.
- Use the SDK pinned in `global.json`; build and test through `src/MX.Platform.SiteWatch.slnx`.
- Preserve the 30-second timer, five-check concurrency cap, five-second HTTP timeout, cancellation,
  token substitution and disable flag. Existing checks retain three Polly retries with 2/4/8-second
  backoff; explicitly reviewed zero-retry baselines and per-check intervals are supported.
- Keep cadence state in the host-singleton scheduler so late ticks do not skip slow checks.
- Sitewatch/platform-monitoring own measurement, endpoint targets and operational alerts. Status
  consumes measurements, not workload endpoints; never bypass this boundary to meet a cost target.
- `contract/availability-telemetry-contract.json` defines required `componentId`, `checkId`, `siteId`, and
  `region` dimensions. Follow `docs/telemetry-contract.md` for coordinated contract changes and
  producer-before-consumer deployment ordering.
- Preserve named Application Insights target routing and fallback to the required host
  `APPLICATIONINSIGHTS_CONNECTION_STRING`.
- Terraform owns regional Function Apps, Application Insights resources, availability alerts, and
  Key Vault integration; it uses separate dev/prd backends and workload/monitoring remote state.
- Keep target secrets and URL tokens in app settings or Key Vault.
- Never commit credentials or generated `bin/`, `obj/`, `.terraform/`, or state files.
- Follow the [PR event matrix](../docs/development-workflows.md#pull-request-events). Only PR
  Verify source events publish `build-and-test` and post the PR test summary. PR Controls handles labels:
  `run-prd-plan` verifies the current tested merge with job-only `actions: read`, without
  checkout, rebuild or Dev work. Require same-attempt verification for label plans. After
  acquiring the Production slot, both source and label plans must recheck the open, non-draft
  PR, label, head and tested merge. `deploy-dev` uses the shared Function CI build for its
  same-run artifact and TRX evidence. Preserve scheduled Dev teardown.

## Terraform toolchain

Commit each root's `.terraform-version` and `.terraform.lock.hcl`. Select the exact root CLI pin before invoking Terraform; normal initialization uses `-lockfile=readonly`. Regenerate provider selections only in a reviewed dependency-update PR; never commit state, plans, or `.terraform/`.
