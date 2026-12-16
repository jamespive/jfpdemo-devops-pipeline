# jfpdemo-devops-pipeline

Sample GitHub Actions pipelines integrated with ServiceNow DevOps Change Velocity (instance `jfpdemo`) using the OOTB ServiceNow DevOps actions. Production deployments are gated by a ServiceNow change request.

## Pipelines

All three are manual (`workflow_dispatch`) so they do not create a change request on every push. They run the same stages and differ only in how the workflow is structured.

| Workflow | Structure | Files |
|---|---|---|
| EX1 Reusable | Caller job calls one reusable workflow | `ex1-reusable-caller.yml`, `ex1-reusable-workflow.yml` |
| EX2 Composite | Single workflow using a local composite action | `ex2-composite-caller.yml`, `.github/actions/ex2-composite-servicenow/action.yml` |
| EX3 3Levels | Caller, Stages, then CI and CD reusable workflows | `ex3-3levels-caller.yml`, `-stages.yml`, `-ci.yml`, `-cd.yml` |

## Stages

```
Build -> Test -> SonarQube -> Deploy Dev -> Change -> Deploy (production)
```

- **Build:** packages the app, then registers the artifact and the package in ServiceNow.
- **Test:** runs the tests and publishes the results to ServiceNow.
- **SonarQube:** scans the code and sends the results to ServiceNow.
- **Deploy Dev:** deploys to the `development` environment. No change request.
- **Change:** creates the ServiceNow change request. This job is **not** gated.
- **Deploy:** deploys to the `production` environment. It is held by the deployment gate until the change is approved.

### EX2: environment matrix

EX2 uses a matrix so environments are a list, not one job each:

```
Build -> Test -> SonarQube -> Deploy (development) -> Deploy (staging) -> Change -> Deploy (production)
```

| Job | Matrix | Notes |
|---|---|---|
| `deploy-nonprod` | `[development, staging]` | `max-parallel: 1`, so one environment at a time in list order. A failure stops the later ones. No change request. |
| `change` | none (plain job) | Runs only after every non-production deploy succeeded, so the change is created last. Not gated. |
| `deploy-gated` | `[production]` | Held by the production protection rule until the change is approved and in Implement. |

- To add an environment without a change request, add it to `deploy-nonprod`. To add another gated environment, add it to the `deploy-gated` list and update the `deployment-gate` in `change`; with more than one gated environment, `change` needs its own matrix and ordering.
- Matrix job names include the environment, for example `Deploy (production)`. The `deployment-gate` `jobName` must use that exact name, and the change step's `job-name` must be `Change`.
- The `staging` environment is created by GitHub on first use, with no rules. Add protection rules in Settings > Environments if needed.

## Deployment gate

The change is created in its own `Change` job, before `Deploy`. GitHub only asks the protection rule when the `Deploy` job starts, so the change must already exist.

1. The `Change` job calls `servicenow-devops-change` with a `deployment-gate` input, for example `{"environment":"production","jobName":"Deploy"}`:
   - `environment` is the environment that has the protection rule.
   - `jobName` is the deployment job that depends on the change. In reusable workflows it is the full prefixed name, such as `Pipeline / Deploy` (EX1) or `Pipeline / CD / Deploy` (EX3).
2. `Deploy` has `needs: change` and `environment: production`.
3. When `Deploy` starts, GitHub pauses it and asks the **`jfpdemo` GitHub App** (a custom deployment protection rule on `production`).
4. ServiceNow answers for the App. The job resumes once the change is approved and reaches **Implement**. An approver must approve the change in ServiceNow; until then `Deploy` stays in **Waiting**.
5. If the change is rejected, or the gate is not satisfied, `Deploy` fails with "The deployment was rejected or didn't satisfy other protection rules".

`job-name` on the change step must equal the `Change` job's name exactly, including any caller prefix.

## Setup

### Repository secrets

| Secret | Value |
|---|---|
| `SN_INSTANCE_URL` | e.g. `https://jfpdemo.service-now.com` |
| `SN_ORCHESTRATION_TOOL_ID` | sys_id of the GitHub tool record in ServiceNow |
| `SN_DEVOPS_INTEGRATION_TOKEN` | integration token generated for that tool |
| `SONAR_TOKEN` | SonarQube/SonarCloud token |
| `SONAR_URL` | SonarQube host URL |
| `SONAR_PROJECT_KEY` | SonarQube project key |

### Environments (Settings > Environments)

- `development` and `staging`: no protection rules.
- `production`:
  - Deployment branches: `main` only.
  - Deployment protection rule: the `jfpdemo` GitHub App.

### ServiceNow and GitHub App

- GitHub must be connected to ServiceNow with OAuth 2.0 credentials for GitHub Apps using a JWT bearer token.
- The `jfpdemo` App must be installed on this repository and enabled under `production` > Deployment protection rules.
- If the App cannot answer, `Deploy` stays in **Waiting** instead of failing.

Reference: [GitHub deployment gate for ServiceNow DevOps Change](https://www.servicenow.com/docs/r/zurich/it-service-management/devops-change-velocity/github-deployment-gate-for-servicenow-devops-change.html)

## Running

Actions > pick a workflow > Run workflow on `main`. Production deployments only run from `main`.
