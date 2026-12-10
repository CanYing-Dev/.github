# CanYing-Dev `.github`

Organization-level GitHub configuration and automation for `CanYing-Dev`.

## Workflows

### `runner-quota-guard.yml`

Automatically manages the organization Actions variable `CI_RUNNER_LABELS` so private repositories use GitHub-hosted `ubuntu-latest` while monthly included minutes remain, and fall back to self-hosted runners before quota runs out.

- **Monthly reset (`00:10 UTC` on day 1)**: switches `CI_RUNNER_LABELS` back to `["ubuntu-latest"]`.
- **Periodic quota check (every 6 hours)**: checks organization Actions billing usage; queries GitHub's Enhanced Billing API (`/organizations/{org}/settings/billing/usage/summary`); when remaining included minutes (based on `QUOTA_INCLUDED_MINUTES`, default `3000`, overridable via repo variable) fall below `QUOTA_BUFFER_MINUTES` (default `200`, overridable via repo variable) or paid/net usage begins, switches `CI_RUNNER_LABELS` to `["self-hosted","Linux","X64"]` if at least one online self-hosted runner exists.
- **Manual override (`workflow_dispatch`)**: supports `auto`, `github-hosted`, or `self-hosted` modes.

### Required Secret

Create a Fine-grained Personal Access Token (owned by `CanYing-Dev` org admin) with:

- **Organization permissions**:
  - `Administration`: Read-only (to read billing & org self-hosted runners)
  - `Variables`: Read and write (to update `CI_RUNNER_LABELS`)
- **Secret name**: `ORG_RUNNER_SWITCH_TOKEN` (configured in this repository's **Settings → Secrets and variables → Actions → Secrets**).

> Because this repository is **Public**, its scheduled workflow runs on free GitHub-hosted minutes even if private repository quota is exhausted.
