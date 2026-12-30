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

## Change risk

Changes created by the pipeline use the `DevOps Simplified` change model and arrive with **risk empty**. The OOTB Calculate Risk rule does not run for them (`glide.ui.risk_calculate_rule` is `ui_action`, so risk is only calculated by the form button), and the DevOps Risk Condition most likely does not match at insert time, because the step execution is linked to the change only after the insert. The `servicenow-devops-change` action has no `risk` or `impact` input, so the value is set on the ServiceNow side.

A business rule on the instance fills it in:

| Item | Value |
|---|---|
| Name | `DevOps: set change risk from committer s` (the name field is limited to 40 characters) |
| Table / when | `sn_devops_step_execution`, after insert and update |
| Filter | `change_request` and `committer_risk_score` not empty, and the change's `risk` or `impact` is empty |
| Logic | If `new sn_devops.DevOpsDM(change).isMatch()`, set `risk` and `impact` with `DevOpsChangeManager.getCommitterRisk` and `getCommitterImpact` (the same calls as the DevOps Risk Condition) |

| Committer risk score | Risk | Impact |
|---|---|---|
| above 66 | 2 (High) | 1 (High) |
| above 33, up to 66 | 3 (Moderate) | 2 (Medium) |
| 33 or below | 4 (Low) | 3 (Low) |

- The rule fires a few seconds after the change is created, when the step execution is linked to it.
- It only fills empty values, so risk or impact set by hand are not overwritten.
- It lives in ServiceNow, not in this repository. Recreate it on any other instance that runs these pipelines.
- The other risk conditions (lead time, critical service) are not part of this calculation.

### Test results

The rule was tested on all three pipelines. In each run the change was created with the values below a few seconds after creation, and `Deploy` ran after the change was approved.

| Pipeline | Run | Change | Risk | Impact | Result |
|---|---|---|---|---|---|
| EX2 Composite | 52452885532 | CHG0030228 | 3 (Moderate) | 2 (Medium) | Success |
| EX1 Reusable | 52775865065 | CHG0030229 | 3 (Moderate) | 2 (Medium) | Success |
| EX3 3Levels | 52776491874 | CHG0030230 | 3 (Moderate) | 2 (Medium) | Success |
| EX2 Composite | 52778609873 | CHG0030231 | 3 (Moderate) | 2 (Medium) | Success |

Risk 3 and impact 2 match the 33 to 66 score band. The score of each run was not recorded here, and the other score bands were not exercised.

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
  - Deployment branches: all branches (no branch policy).
  - Deployment protection rule: the `jfpdemo` GitHub App.

### ServiceNow and GitHub App

- GitHub must be connected to ServiceNow with OAuth 2.0 credentials for GitHub Apps using a JWT bearer token.
- The `jfpdemo` App must be installed on this repository and enabled under `production` > Deployment protection rules.
- If the App cannot answer, `Deploy` stays in **Waiting** instead of failing.
- The business rule that sets change risk must be active (see [Change risk](#change-risk)).

Reference: [GitHub deployment gate for ServiceNow DevOps Change](https://www.servicenow.com/docs/r/zurich/it-service-management/devops-change-velocity/github-deployment-gate-for-servicenow-devops-change.html)

## Running

Actions > pick a workflow > Run workflow. Any branch can reach the production deployment; it is still held by the ServiceNow gate until the change is approved.
