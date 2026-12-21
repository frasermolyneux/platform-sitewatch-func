# platform-sitewatch-func agent brief

Follow the shared [delivery workflow](https://github.com/frasermolyneux/.github/blob/main/docs/delivery-workflow.md).

## Purpose and ownership

This repository owns the scheduled Azure Functions workload that probes external sites, publishes
native Application Insights availability telemetry, exposes liveness/readiness endpoints, and
provisions its Function Apps, telemetry, configuration, and availability alerts with Terraform.

## Important paths

- `src/MX.Platform.SiteWatch.App/` — function host, timer function, HTTP client, configuration,
  health endpoints, and telemetry routing.
- `src/MX.Platform.SiteWatch.App/Availability/` — multi-target Application Insights fan-out.
- `src/MX.Platform.SiteWatch.App.Tests/` — probe, retry, logging, tracing, configuration, and
  telemetry contract tests.
- `contract/availability-telemetry-contract.json` — machine-readable producer/consumer contract.
- `terraform/` — application infrastructure; `backends/` and `tfvars/` contain dev/prd inputs.
- `docs/telemetry-contract.md` — cross-repository telemetry and deployment-order contract.
- `docs/development-workflows.md` — current CI/CD and label-driven deployment behavior.
- `src/*/bin/`, `src/*/obj/`, and Terraform `.terraform/` directories are generated.

## Useful commands

```pwsh
dotnet build src/MX.Platform.SiteWatch.slnx
dotnet test src/MX.Platform.SiteWatch.slnx --filter "FullyQualifiedName!~IntegrationTests"
dotnet test src/MX.Platform.SiteWatch.App.Tests/MX.Platform.SiteWatch.App.Tests.csproj --filter "FullyQualifiedName~ExternalHealthCheckTests"
dotnet format src/MX.Platform.SiteWatch.slnx --verify-no-changes

terraform -chdir=terraform fmt -check -recursive
terraform -chdir=terraform init -lockfile=readonly -backend-config=backends/dev.backend.hcl
terraform -chdir=terraform validate
terraform -chdir=terraform plan -var-file=tfvars/dev.tfvars
```

Use the SDK pinned by `global.json`. Run the smallest test selection that covers a code change.
Backend initialization and planning require the appropriate Azure/OIDC context. The shared main-only CI validation action uses `init -backend=false -lockfile=readonly` and `validate` without Azure credentials, state access, or planning.

## Contracts and constraints

- `ExternalHealthCheck` runs every 30 seconds, skips when external checks are disabled, and probes
  configured tests in parallel with a maximum concurrency of five.
- Preserve the five-second timeout and existing defaults: GET, redirects enabled, 30-second
  interval and three Polly retries with 2/4/8-second backoff. Reviewed public baselines explicitly
  use zero retries and longer intervals; do not silently change existing checks' budgets.
- Per-check scheduling is host-singleton state. Collect immediately on startup and when due,
  including delayed timer invocations; do not gate slow checks on an exact UTC timer slot.
  Preserve cancellation, token replacement and one terminal availability result per completed check.
- Availability results must include the `componentId`, `checkId`, `siteId`, and `region` custom dimensions
  defined by `contract/availability-telemetry-contract.json`. Configuration validation enforces
  the site/component relationship.
- Telemetry can fan out to named Application Insights targets; unknown/default targets fall back
  to the Function App's own required `APPLICATIONINSIGHTS_CONNECTION_STRING`.
- The telemetry contract is consumed outside this repository. Follow
  `docs/telemetry-contract.md`, keep the fixture synchronized with its consumer, and deploy the
  producer before consumers rely on a changed contract.
- Terraform creates regional Function Apps and Application Insights resources, reads workload and
  monitoring remote state, and owns availability metric alerts/action-group wiring. Dev and prd
  use separate Azure backends.
- External target URLs and replacement tokens may be sensitive; keep secrets in app settings or
  Key Vault rather than source control.
- Deployments are performed by GitHub Actions; do not deploy from routine development commands.
- Preserve the [PR event matrix](docs/development-workflows.md#pull-request-events). Only PR
  Verify source events publish the required `build-and-test` check; no other job may use that
  name. PR Controls handles label additions: `run-prd-plan` verifies current source validation
  without rebuilding or deploying. Require verification from the same PR Controls attempt
  for label plans. After entering Production, recheck the open, non-draft PR, `run-prd-plan`
  label, head and tested merge for both source and label plans. Use `dotnet-func-ci` for the
  `deploy-dev` same-run artifact and TRX evidence; post the PR test summary only on source events.
  Keep cancellation away from Terraform and deployment jobs, including
  pending work.
- Development is ephemeral: check the last scheduled teardown and subsequent deployments
  before treating missing Dev resources as drift. A PR plan does not restore Dev.
- Sitewatch and platform-monitoring own availability measurement, targets, cadence, operational
  thresholds and alerts. Status consumes these signals; never move workload probing into the
  status runtime to avoid monitoring cost. Surface any coverage/cost trade-off for approval.

## Authoritative repository docs

- `README.md`
- `docs/telemetry-contract.md`
- `docs/development-workflows.md`
- `contract/availability-telemetry-contract.json`


CI-only main pushes are excluded by deployment push-path filters before workflow concurrency; they do not enqueue or displace cloud/backend deployments. Automatic deployment requires a change to the workload inputs already declared by the deployment filters; scheduled maintenance and explicit workflow dispatch retain their existing behavior. A deployment-workflow-only change requires explicit dispatch to exercise cloud operations.
