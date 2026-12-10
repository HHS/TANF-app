# CICD Walkthrough

This app mainly uses CircleCi for cicd. GitHub actions is used to trigger some CircleCi pipelines, such as deploying on label and qasp scans.

## Dynamic Configuration

To make the config yaml easier to read we are using CircleCi's [Dynamic Configuration](https://circleci.com/docs/dynamic-config/) feature.

### Continuation orb
CicleCi has an orb that allows for another config file to be specified. Using a script this new config is generated based on the info passed via the pipeline parameters. This can later be used in conjuction with the path filtering orb to make our build time shorter. It could also be used to build different configuration files for different pipelines.
#### generate_config.sh
This script will generate a complete config for building, testing, and deploying.

### Directory structure

#### build-and-test
Contains workflows, jobs, and commands for building and testing the application (`secrets-check`, `test-backend`, `test-frontend`, `test-go-parser`, `test-e2e`). For development builds, these are triggered by GitHub Actions: see [build-all](../.github/workflows/build-all.yml) and [build-pr](../.github/workflows/build-pr.yml).

#### admin-deployment
The standalone admin app uses the separate `admin-deployment` workflow. Add the
`Deploy admin-raft` GitHub PR label to trigger it for Raft dev (`test`). GitHub
only calls the CircleCI API; CircleCI runs `secrets-check`, `test-admin`, and then
`deploy-admin-application`, using the existing `CF_USERNAME_DEV`,
`CF_PASSWORD_DEV`, and `CF_ORG` variables. The admin deployment is serialized per
target environment and does not run the full application deployment workflow.
Admin checks also run in the full build-and-test workflows.
See [admin deployment instructions](../tdp-admin/README.md#deploy-with-circleci)
for prerequisites and rollback.

#### deployment
Contains workflows, jobs, and commands for deploying the application on Cloud.gov. Note: merges to `develop` automatically trigger a `develop` deploy via CircleCI branch filters, and PR deploys to dev environments are triggered by labels via [deploy-on-label](../.github/workflows/deploy-on-label.yml).

Application deployments use a fan-out/fan-in workflow. Infrastructure and database configuration complete first, then the Django backend, Python Celery worker, and Go parser worker deploy as independent jobs. The frontend deploys independently after infrastructure. A final verification job waits for all application jobs before environment-level tests run.

### Keycloak client variables

Before deploying this rename, update **HHS/TANF-app → Project Settings →
Environment Variables**. The backend and Celery jobs both pass these variables
through `scripts/deploy-backend.sh`:

| Variable | Value / source |
|---|---|
| `KC_TDP_DJANGO_REALM` | `tdp` (set in both deployment jobs) |
| `KC_TDP_DJANGO_CLIENT_ID` | `tdp-django` (set in both deployment jobs) |
| `KC_TDP_DJANGO_CLIENT_SECRET` | Existing `tdp-django` secret from the Keycloak app's identically named variable; replaces both `KEYCLOAK_ADMIN_CLIENT_SECRET` and `KEYCLOAK_DJANGO_CLIENT_SECRET` |
| `KC_TDP_ADMIN_REALM` | `tdp-admin` (set in both deployment jobs) |
| `KC_TDP_ADMIN_CLIENT_ID` | `tdp-admin` (set in both deployment jobs) |
| `KC_TDP_ADMIN_CLIENT_SECRET` | Existing `tdp-admin` secret from the Keycloak app's identically named variable; replaces `KEYCLOAK_TDP_ADMIN_CLIENT_SECRET` |

Update `STAGING_KC_TDP_DJANGO_CLIENT_SECRET` and
`STAGING_KC_TDP_ADMIN_CLIENT_SECRET` with the staging Keycloak app's matching
secrets. These replace `STAGING_KEYCLOAK_ADMIN_CLIENT_SECRET`,
`STAGING_KEYCLOAK_DJANGO_CLIENT_SECRET`, and
`STAGING_KEYCLOAK_TDP_ADMIN_CLIENT_SECRET`. Deployments to `tanf-staging` use
`STAGING_` overrides when present; both base secret variables must also be set.
The base secrets must match the target Keycloak app for dev/production; use the
appropriate CircleCI project's existing environment-specific values.

Do not copy secrets into this repository, logs, screenshots, or release notes.
If the two old Django secret variables disagree, use the current Keycloak
`tdp-django` client secret for the consolidated variable. Update any bound
`tdp-keycloak-<space>` service credentials as described in the
[upgrade instructions](../tdrs-backend/keycloak/README.md#upgrading-existing-deployments).
Deploy backend and Celery together, run the
[testing checklist](../tdrs-backend/keycloak/README.md#testing-checklist), then
remove the old CircleCI and application variable names after verification.

#### owasp
Contains workflows, jobs, and commands for running OWASP scans on the application in during the pipeline against Cloud.gov environments.

#### util
Contains utility workflows like `cf-check` that are reused in different versions of the generated_config.yml as to have access to these common functions. It also has one-offs like `erd`.

### Navigation examples
What if you want to look at the jobs that we used to build and test the application?

This is easy. We first go to the `build-and-test` directory then open the jobs.yml

`build-and-test/ -> jobs.yml`

<hr />

What if you want to know how Terraform is used by our pipeline?

Terraform is used to set up infrastruture so we would start in the `infrastructure` directory. To see how terraform is actualy used you would look in commands since that is generally where Circle Ci actually runs things. Within the `deploy-infrastructure` command in the commands.yml you can see that a terraform orb is beign used to run terraform commands.

`infrastructure/ -> commands.yml -> deploy-infrastructure`

<hr />

What if you want to know how the deployments are triggered?

We know we want the `deployment` directory. To see how a pipeline is started we look at `workflows.yml`, then find the desired workflow.

`deployment/ -> workflows.yml -> desired workflow`

## Setting up scheduled pipeline for nightly OWASP scans
We want a scheduled pipeline that runs once a day with the pipeline parameter `run_nightly_owasp_scan` set to `true`. You can use [these instructions](https://circleci.com/docs/scheduled-pipelines/#project-settings) from the docs or follow the instructions below.

In Circle Ci go to `Project Settings -> Triggers -> Add Triggers`

You want the Trigger Source to be scheduled.

You want Repeats to be weekly.

You want to select all for days and months.

You want the start time to be at 0:00 UTC.

You want to repeat once per hour.

You want to set the branch to be the branch you want this scan to be run on.

You want to add a Pipeline Parameter with `run_nightly_owasp_scan`to be a boolean and set to `true`.

You want Attribution set to Scheduled Actor (Scheduling System)

## Updating Cloud Foundry App OS
Cloud Foundry (CF) occasionally releases OS updates. In doing so they deprecate the previous OS and after a short time
do not allow any apps to run/deploy on anything but the latest OS. The steps below describe how the main TDP apps are
updated along with the secondary apps running in CF.

### Frontend/Backend
 - Before updating, make sure the current buildpacks that these apps use are supported by the latest OS. If they aren't you can update the manifest to point them to the correct buildpacks.
 - To update the apps you can deploy each of the environments (`raft`, `qasp`, etc.) from CircleCI (or manually trigger the CircleCI pipeline with `triggered=true`, `run_dev_deployment=true`, and `target_env` set). Assuming the buildpacks are up to date, that is all you need to do.

### Secondary apps
 - Before you can make the update, you need to ensure you have the CF plugin that allows you to do so. Download the binary for your respective OS [HERE](https://github.com/cloudfoundry/stack-auditor/releases) and follow the installation instructions [HERE](https://docs.cloudfoundry.org/adminguide/stack-auditor.html#install).
  - Verify the installation succeeded by running `cf audit-stack`. Note you need to be logged in and have targeted a space via `cf target -o hhs-acf-ofa -s <SPACE>`
 - To update the remaining apps you need to run `cf change-stack <APP_NAME> <OS_NAME>` against every app that is not a frontend/backend app.
