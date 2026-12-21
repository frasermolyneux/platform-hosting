# Development Workflows

Terraform-only repository for platform-hosting shared App Service plans. Branch strategy, triggers, and flows below.

## Branch Strategy & Triggers

### Feature Development (feature/*, bugfix/*, hotfix/*)
- **build-and-test.yml**: Runs on pushes to these branches that change `terraform/**` or the workflow itself
  - Executes `feature-plan-dev` for Development, separate from the required PR check
  - No apply or production actions

### Pull Requests

**pr-verify.yml** (PR Verify) runs on the four source events only and skips drafts. **pr-controls.yml** (PR Controls) runs only when a label is added and calls PR Verify's jobs through `workflow_call` for exactly `deploy-dev` or `run-prd-plan`. Other label additions skip its job. Label removals do not run it. This keeps a label event from becoming the latest PR Verify run: GitHub then expected `terraform-plan-dev` from that run even though the source run had succeeded. For non-draft PRs, including `copilot/*` and bot PRs:

| Event | Workflow | Terraform work |
| --- | --- | --- |
| `opened`, `synchronize`, `reopened`, `ready_for_review` | PR Verify | Dev plan, or Dev plan **and apply** instead if `deploy-dev` is present. Also plan Prd if `run-prd-plan` is present. |
| Add `deploy-dev` | PR Controls | Dev plan and apply only. Skipped for Dependabot PRs. |
| Add `run-prd-plan` | PR Controls | Prd plan only. No Prd apply. |
| Add any other label | PR Controls | The job skips, even when a control label is already present. PR Verify does not run. |
| Remove a label | None | Remaining labels govern the next source event. |

On each non-draft source event, the required `terraform-plan-dev` check verifies that `plan-dev` succeeded, or that `terraform-plan-and-apply-dev` succeeded instead when `deploy-dev` was present. The unselected job must skip. A failure, cancellation or missing result cannot pass. Dependabot can plan but cannot apply Dev: with `deploy-dev` present, both operations skip and the check fails. Remove the label and revalidate on the next source event.

PR Controls never supplies source validation. Its call grants only `contents: read`, `id-token: write` and `pull-requests: write`, the most any called job needs, and passes no secrets; the Terraform jobs use environment variables and OIDC. Called jobs keep their environments and queued concurrency. Every PR Verify job requires a `pull_request` event, so a call from any other event skips them all. The `terraform-plan-dev` result job runs only for source events, so a control run skips it.

Each control run has its own workflow concurrency group, distinct from PR Verify's source group, so it cannot replace pending validation or another control run. Do not add `labeled` to PR Verify or use a label to retry a failed source plan; rerun the failed source job for the current head.
Other checks for PRs to `main`:

- **codequality.yml**: Runs secure scanning and dependency review on the four non-draft source events, not labels.
- **dependabot-automerge.yml**: Enables squash auto-merge for non-draft PRs from Dependabot and `mx-io-idp-bot` when the shared policy permits it. Required checks and branch rules still apply.

### Main Branch (on merge)
- **deploy-prd.yml**: Promotion pipeline
  - Dev/shared Terraform changes: Dev plan/apply → Prd plan/apply
  - Production-only tfvars/backend changes skip Development apply, avoiding unrelated recreation
  - Explicit dispatch retains the full Dev → Prd path; schedules retain Production-only maintenance
  - Triggers: push to `main` changing `terraform/**` or `deploy-prd.yml`, weekly schedule (Thursday 01:00 UTC), manual dispatch
  - Workflow-level concurrency prevents overlapping runs

### Development lifecycle
Development is ephemeral. Absence after a successful cleanup is expected. A plan can show creation without restoring the plan; use an explicit deployment when hosting is needed.

- **deploy-dev.yml**: Manual dispatch to refresh Development (plan+apply)
- **destroy-development.yml**: Daily (02:00 UTC) and manual guarded Development destroy
  - Refuses to destroy while any app or deployment slot is attached to the Development plan
  - Uses the established Development backend and variable files
  - Fails if the plan or any platform-hosting-owned Development resource remains afterward

## Standard Developer Flow

```bash
# Local Terraform validation with the pinned CLI; no backend access
terraform -chdir=terraform fmt -check -recursive
terraform -chdir=terraform init -backend=false -lockfile=readonly
terraform -chdir=terraform validate
```

### Feature Branch → PR → Merge Flow

```mermaid
graph TD
    A[Non-draft PR source event] --> B[Dev and optional Prd work per table]
    B --> C[Review current checks and plan evidence]
    C --> D[Merge to main]
    D --> E{Deploy Prd paths changed?}
    E -->|No| F[No deployment]
    E -->|Yes| G{Dev or shared inputs changed?}
    G -->|Yes| H[Dev apply]
    H --> I[Prd apply]
    G -->|No| I
```

### Infrastructure Notes
- Plans and applies use OIDC with environment-scoped variables: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`
- PR Verify and PR Controls do not cancel in-progress runs. Their Terraform jobs use `queue: max` so an incoming control job queues rather than replacing a pending operation. PR Dev jobs use `${{ github.repository }}-dev`, distinct from `platform-hosting-dev` used by Deploy Dev, Deploy Prd's Dev job and Destroy Development. Production jobs use `${{ github.repository }}-prd`.

## Quick Reference

| Scenario           | Workflow       | Trigger                | Terraform     | Deploy |
| ------------------ | -------------- | ---------------------- | ------------- | ------ |
| Feature commit     | build-and-test | Matching branch and paths | Dev plan   | ❌      |
| PR validation      | pr-verify      | Non-draft source event | [Per trigger](#pull-requests) | Dev only with `deploy-dev` |
| PR control label   | pr-controls    | Add `deploy-dev` or `run-prd-plan` | Dev plan and apply, or Prd plan | Dev only with `deploy-dev` |
| Main promotion     | deploy-prd     | Matching push to main / Thu 01:00 UTC | Prd; Dev only for Dev/shared inputs on push | ✅      |
| Manual dev refresh | deploy-dev     | Manual dispatch        | Dev apply     | ✅      |
| Nightly dev cleanup | destroy-development | Daily / manual    | Dev destroy   | ✅      |

## Environment Variables

Defined in GitHub environments:
- `AZURE_CLIENT_ID`
- `AZURE_TENANT_ID`
- `AZURE_SUBSCRIPTION_ID`
