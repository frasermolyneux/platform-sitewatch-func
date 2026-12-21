# Development Workflows

Target: Engineers working on platform-sitewatch-func (Azure Functions uptime checks). Covers branch strategy, CI/CD triggers, and label-driven deployment flows.

## Branch Strategy & Triggers

### Feature Development feature/*, bugfix/*, hotfix/*
- **build-and-test.yml**: Runs on push to feature/bugfix/hotfix branches
  - Build and test via `dotnet-func-ci` targeting .NET 11 when source or contract files change
  - Runs a Development Terraform plan when Terraform files change; no deployments

### Pull request events

Source events (`opened`, `synchronize`, `reopened`, `ready_for_review`) run `pr-verify.yml`,
the only workflow that publishes the required `build-and-test` check. Label additions run
`pr-controls.yml` (**PR Controls**), which calls `pr-verify.yml` only for an eligible control.
A separate workflow means a label never supersedes PR Verify's check suite. The table assumes
a non-draft PR and successful prerequisites.

| Event | Workflow | Build and report | Development | Production |
| --- | --- | --- | --- | --- |
| Source, no control labels | PR Verify | Required `build-and-test` and summary | Plan | None |
| Source, `run-prd-plan` present | PR Verify | Required build and summary | Plan | Plan |
| Source, `deploy-dev` present | PR Verify | Required build and summary | Apply and deploy | Plan only if `run-prd-plan` is also present |
| Add `deploy-dev` | PR Controls | `Dev deployment / build-and-test` produces the same-run Function App and TRX evidence, no PR test comment | Apply and deploy | None, even with `run-prd-plan` present |
| Add `run-prd-plan` | PR Controls | Verify prior source validation only | None, even with `deploy-dev` present | Plan only after verification |
| Add another label | PR Controls | None | None | None |
| Remove any label | None | None | None | None |
| Draft | Either | None | None | None |

Adding `run-prd-plan` runs a verification job with only `actions: read`, no checkout and
no environment. The latest attempt of the latest same-repository PR Verify source run must
have a successful `build-and-test` on the exact tested merge for the current head. The
verifier waits up to 15 minutes for missing or in-flight validation. It never falls back
to an older success if the latest evidence is stale, cancelled, skipped or failed.

To retry a label-requested Production plan, **re-run all jobs** in PR Controls. A partial
retry that reuses verification from an earlier attempt fails before Terraform runs.
After acquiring the Production slot, both source and label plans confirm that the PR is
still open, non-draft and labeled `run-prd-plan`, with the same head and tested merge.
Removing the label starts no work but invalidates a waiting plan. If GitHub cannot confirm
the request, the plan fails.

Source and Dev deployment builds use the same pinned `dotnet-func-ci` action and Function
host checks. Both retain versioning and fail on missing, empty or entirely skipped tests.
Only source builds post the PR test summary, including on failure. A failed build cannot
plan or deploy.

Dependabot PRs retain the default Dev plan and are eligible for Production plans, but cannot
deploy to Dev. With `deploy-dev` present they skip both Dev paths. Only newer source builds
can cancel older source builds. PR Terraform and deployment jobs queue in the shared environment groups
(`queue: max`) so a new source or label event does not displace pending work. `pr-verify.yml`
accepts calls only from PR Controls on a matching label event. No other workflow names a job
`build-and-test`, so feature pushes and dispatches cannot shadow the required check.

### Production Promotion
- **deploy-prd.yml**: Promotion pipeline
  - Runs on pushes to `main` changing `src/**`, `contract/**`, or `terraform/**`, the weekly Friday 5am UTC schedule, and manual dispatch. Workflow-only pushes do not start a promotion.
  - Scheduled and manual events force both change flags to true in `detect-changes/v1.0`: they are full Build → Dev apply/deploy/health → Prd apply/deploy/health promotions, even without a source diff.
  - Source or Terraform changes, or tainted development state, trigger Build → Dev plan/apply → Deploy Dev for every event type.
  - A failed or cancelled build blocks development apply; failed development deployment or health checks block production promotion.
  - When Terraform is unchanged and development state is intact, reads existing development outputs instead of applying Terraform.
  - Production applies Terraform when it changed and otherwise reads existing outputs; source or Terraform changes deploy the production application, including newly created Flex Functions.
  - Development must pass liveness and readiness before production promotion; production regions deploy sequentially with the same bounded health gate.

### Scheduled & On-Demand
- **codequality.yml**: Weekly Monday 5:15am UTC + PR/push to main
  - SonarCloud analysis, DevOps secure scanning, dependency review (on PRs)
- **deploy-dev.yml**: Manual dispatch
  - Build → Dev plan/apply → Deploy Dev
- **destroy-development.yml**: Destroys Development daily at 23:45 UTC or on manual dispatch.
- **destroy-environment.yml**: Destroys the selected Development or Production environment on manual dispatch.

Development is ephemeral. After a successful scheduled teardown, absence is expected until
the next successful Dev apply and deployment (including the Dev stage of Friday's scheduled
promotion). Check run history for actual times and outcomes. A Dev plan can show recreation
without restoring anything; adding `run-prd-plan` does not touch Dev.

## Standard Developer Flow

### Local Development
```bash
# Standard validation sequence
cd src/MX.Platform.SiteWatch.App
dotnet clean
dotnet build
dotnet test --filter "FullyQualifiedName!~IntegrationTests"
```

### Feature Branch → PR → Merge Flow

```mermaid
graph TD
    A[Create feature branch] --> B[Make commits]
    B --> C{Push to feature/bugfix/hotfix}
    C --> D[Feature build and test runs]
    D --> E[Open PR to main]
    E --> F[pr-verify triggers]
    F --> G[Build & Test]
    G --> H[Dev TF Plan]
    H --> I{Add deploy-dev label?}
    I -->|Yes| J[PR Controls: Dev build + TF apply + deploy]
    I -->|No| K[Review & Approve]
    J --> K
    K --> L[Merge PR]
    L --> M{Source, contract or Terraform changed?}
    M -->|No| T[No automatic promotion]
    M -->|Yes| N[Build & Test]
    N --> O[Dev: apply Terraform if needed, otherwise read outputs]
    O --> P[Deploy Dev + Health]
    P --> R[Prd: apply Terraform if changed, otherwise read outputs]
    R --> S[Deploy Prd + Health]

    style D fill:#e1f5ff
    style F fill:#e1f5ff
    style M fill:#ffe1e1
    style P fill:#90EE90
    style R fill:#FFB6C1
    style S fill:#FFB6C1
```

## Copilot & Label Guidance

- Add `run-prd-plan` after the latest real, non-draft `build-and-test` succeeds on the exact
  tested PR merge. PR Controls verifies that evidence before planning; it does not rebuild,
  report tests or touch Dev. If verification fails, resolve the missing validation (for
  example, wait for the current source build or push to refresh a stale merge), then remove
  and re-add the label if a plan is still needed.
- A label does not refresh source validation. Do not use `deploy-dev` to request a plan:
  it applies Terraform and deploys the Function App using the same run's artifact.

## Composite Actions (frasermolyneux/actions)

- **dotnet-func-ci**: Build and test the function app.
- **verify-pr-validation**: Verify source build evidence before a label-only Production plan.
- **terraform-plan** / **terraform-plan-and-apply**: Init, plan, and optionally apply Terraform.
- Terraform actions use the root's committed `.terraform-version` and provider lock file with readonly initialization. Plans, including PR plans, are stored in the private `tfplan` container in the initialized backend account; the environment's OIDC identity needs blob data write access, Azure CLI, and network access. Saved plans may contain secrets and require appropriate access and retention controls.
- Optional Terraform additional arguments are parsed as quoted data, not shell expressions; shell expansion, pipes and redirection are not supported.
- **deploy-function-app**: Deploy Azure Function Apps from build artifacts.
- `.github/scripts/wait-for-function-health.sh`: Fail deployment if the application does not expose healthy liveness and readiness endpoints within five minutes. Used by promotion, manual development and PR development deployments.

## Quick Reference

| Scenario           | Workflow       | Trigger                  | Terraform     | Deploy               |
| ------------------ | -------------- | ------------------------ | ------------- | -------------------- |
| Feature commit     | build-and-test | Push to feature/bugfix/hotfix | Dev plan when Terraform changes | ❌ |
| PR validation      | pr-verify      | [PR source events](#pull-request-events) | Dev plan; Prd plan with `run-prd-plan` | Dev with `deploy-dev` |
| PR label controls  | pr-controls    | [Label addition](#pull-request-events) | Verified Prd plan or Dev apply | Dev with `deploy-dev` |
| Merge to main      | deploy-prd     | Push changing src, contract, or terraform | As needed | Dev+Prd, health-gated |
| Weekly maintenance | deploy-prd     | Friday 5am UTC           | Dev+Prd apply | Dev+Prd, health-gated |
| Manual promotion   | deploy-prd     | Manual dispatch          | Dev+Prd apply | Dev+Prd, health-gated |
| Manual dev refresh | deploy-dev     | Manual dispatch          | Dev apply     | Dev                  |
| Development teardown | destroy-development | Daily 23:45 UTC or manual dispatch | Dev destroy | ❌ |
| Targeted teardown  | destroy-environment | Manual dispatch     | Dev or Prd destroy | ❌ |
| Code quality       | codequality    | Monday 5:15am UTC + PR/push | ❌          | ❌                    |

## Environment Secrets

OIDC authentication uses GitHub environment variables (not repository secrets):
- `AZURE_CLIENT_ID`: Service principal app ID
- `AZURE_TENANT_ID`: Azure AD tenant
- `AZURE_SUBSCRIPTION_ID`: Target subscription

Defined in **Development** and **Production** environments within GitHub repository settings.
