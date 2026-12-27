# Howl2Go

**Search fast food in plain English, on a Kubernetes platform that tests, releases and rolls itself back.**

[![Backend CI](https://github.com/harsha711/Howl2Go/actions/workflows/backend-ci.yml/badge.svg?branch=main)](https://github.com/harsha711/Howl2Go/actions/workflows/backend-ci.yml)
[![Frontend CI](https://github.com/harsha711/Howl2Go/actions/workflows/frontend-ci.yml/badge.svg?branch=main)](https://github.com/harsha711/Howl2Go/actions/workflows/frontend-ci.yml)
[![Static Analysis](https://github.com/harsha711/Howl2Go/actions/workflows/static-analysis.yml/badge.svg?branch=main)](https://github.com/harsha711/Howl2Go/actions/workflows/static-analysis.yml)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**[▶ Demo video (9 min)](https://github.com/harsha711/Howl2Go/releases/download/v0.7.1/howl2go-devops-demo.mp4)** · **[Final report](final_report.md)** ([PDF](final_report.pdf)) · **[CI and release history](docs/evidence/ci-history/README.md)** · **[Measured results](docs/evidence)**

[![Grafana during the v0.6.1 release: users move from one blue/green slot to the other with no errors](docs/evidence/final-release/grafana-v061-production-release.png)](https://github.com/harsha711/Howl2Go/releases/download/v0.7.1/howl2go-devops-demo.mp4)

Type _"high protein burger with low saturated fat"_. An LLM (Qwen3.8 27B through Groq) turns it into validated criteria, the backend builds a MongoDB query from them, and 1,146 menu items from six chains are filtered and ranked. Around the app is a full delivery pipeline: Ansible builds the K3s cluster, and each release is tested on staging, moved into production blue/green, and rolled back automatically if it misses its service level objectives (SLOs).

## Results

Measured on NC State VCL machines in November 2026. Each number links to its evidence.

| What | Result |
| --- | --- |
| Four blank machines to a running platform, one command | [15 min 19 s](docs/evidence/final-release/README.md), then 4 min 15 s for a repeat run |
| Production releases through GitHub Actions | [10 of 10 passed](docs/evidence/ci-history/README.md) |
| SLO gate evaluation | [4 of 4 healthy versions released, 6 of 6 faulty ones stopped or rolled back](docs/evidence/depth2/README.md) |
| Rollback of a fault that starts after users move | [About 110 s](docs/evidence/depth2/README.md) |
| Users' requests during a healthy backend switch | [0 of 3,612 test requests failed](docs/evidence/final-release/README.md) |
| Recovery from a deleted backend pod | [11.3 s](docs/evidence/staging-checks/2026-11-20-backend-recovery.md) |
| Two-hour endurance test | [144,002 requests, 0 failures](docs/evidence/endurance/2026-11-22-endurance.md) |
| Capacity on a 4-vCPU host | [Healthy at 40 requests/s, not at 80](docs/evidence/endurance/2026-11-22-endurance.md) |

These load tests cover the backend API, not the LLM search. The VCL cluster has since expired, so the pipeline's deploy jobs are switched off here; CI still runs on every change.

## How a change reaches production

![CI/CD pipeline: CI into dev, the release branch tested on staging, the SLO-gated blue/green release into production, observability and the Ansible infrastructure workflow](docs/figures/howl2go-cicd-pipeline.png)

1. A pull request into `dev` must pass lint, tests and static analysis.
2. A release branch builds and scans the images, deploys staging, and runs a smoke check, an SLO check under load and a pod-recovery check.
3. Merging it into `main` deploys to the idle blue/green slot, sends test traffic and checks the SLOs. Users move only if it passes, and move back if the live check then fails.

The figure is the original design. The [final report](final_report.md) lists what changed; for example, alerts show in Alertmanager and Grafana but aren't sent to Discord.

## Who built what

The app started as a 2025 software engineering project. In 2026 its search was rebuilt and a three-person CSC 519 (DevOps) team built the platform in a private university repository, which was then merged here with its commit history.

| Person | Main work |
| --- | --- |
| **Harsha Vardhan Puvvadi** | LLM search (original service, and the 2026 criteria validation, ranking and fallback); Ansible and K3s platform, staging, database host and backups, secrets, CI, deploy runner and release automation |
| **Sailesh Sridhar** | Metrics, Prometheus and Grafana, SLO gate, blue/green release and rollback |
| **Adit Shah** | k6 load tests, staging SLO and recovery checks, capacity and endurance studies |
| **Samarth Shah, Jai Ramani, P J** | The 2025 app with Harsha: frontend, search prompt and tests, documentation |

## Where to find each part

### Required elements

| Element                  | Where                                                                                                                                                                                                                                                                                                                                    |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GitHub Actions           | [.github/workflows/](.github/workflows)                                                                                                                                                                                                                                                                                                  |
| Linting and testing      | [backend-ci.yml](.github/workflows/backend-ci.yml), [frontend-ci.yml](.github/workflows/frontend-ci.yml) and [static-analysis.yml](.github/workflows/static-analysis.yml), which [release-branch.yml](.github/workflows/release-branch.yml) also runs before it builds anything                                                          |
| Secret management        | GitHub Secrets hold what the workflows need, listed in [CI.md](app/docs/CI.md). The playbook creates the application's own keys on the cluster, and reads the Groq key, the Grafana password and the runner's token from an encrypted Ansible Vault file ([Secrets in Ansible Vault](deploy/ansible/README.md#secrets-in-ansible-vault)) |
| Ansible                  | [deploy/ansible/](deploy/ansible/README.md)                                                                                                                                                                                                                                                                                              |
| Branch protection        | In the course repository, `dev` and `main` needed a review and passing `backend-test`, `frontend-test` and `semgrep`. Release branches were protected too                                                                                                                                                                                                             |
| Release branch trigger   | [release-branch.yml](.github/workflows/release-branch.yml) on a push to `release/**`, [production.yml](.github/workflows/production.yml) on a merge into `main`                                                                                                                                                                          |
| Deployment strategy      | Blue/green with automatic rollback: [deploy/production/](deploy/production/README.md), [release.sh](scripts/release/release.sh)                                                                                                                                                                                                          |
| Containerized deployment | [backend](app/Howl2Go_backend/Dockerfile) and [frontend](app/Howl2Go_frontend/Dockerfile) images, one per commit, built and scanned by [build-images.sh](scripts/release/build-images.sh)                                                                                                                                                |

### Area of Depth 1: Reproducible Kubernetes Platform and Container Orchestration

One Ansible command turns blank VCL machines into a K3s cluster with staging, production, monitoring and the runner that deploys releases.

| What                                                        | Where                                                     | How to run or see it                                                                |
| ----------------------------------------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Provisioning, repeat runs and measured results              | [deploy/ansible/](deploy/ansible/README.md)               | [Provision a new reservation](deploy/ansible/README.md#provision-a-new-reservation) |
| Roles: K3s, database, production, monitoring, deploy runner | [deploy/ansible/roles/](deploy/ansible/roles)             | Run by `deploy/ansible/site.yml`                                                    |
| Staging                                                     | [deploy/staging/](deploy/staging/README.md)               | `deploy/staging/deploy.sh`                                                          |
| Production slots, Services and ingress                      | [deploy/production/](deploy/production/README.md)         | `scripts/release/setup-production.sh`                                               |
| Database on its own host, with nightly backups              | [deploy/ansible/roles/mongo/](deploy/ansible/roles/mongo) | Set up by the playbook when the inventory has a `db` host                           |
| Production lock: one change at a time                       | [lock.sh](scripts/release/lock.sh)                        | Taken by the playbook and by every release                                          |
| Local cluster                                               | [deploy/local/k3d-up.sh](deploy/local/k3d-up.sh)          | `deploy/local/k3d-up.sh`                                                            |

### Area of Depth 2: Observability and SLO-Gated Releases

Service level objectives (SLOs, our targets for errors and speed) decide whether a release is promoted, rejected or rolled back. In ten evaluation runs on VCL, all 4 healthy versions were released and all 6 faulty ones were rejected or rolled back.

| What                                                                                      | Where                                                                                                                                 | How to run or see it                                                                                        |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Backend metrics and health                                                                | [metrics.js](app/Howl2Go_backend/src/config/metrics.js), [health routes](app/Howl2Go_backend/src/routes/health.routes.js)             | With the backend running: `/metrics`, `/api/health/live`, `/api/health/ready`                               |
| Prometheus, Grafana and Alertmanager                                                      | [monitoring/](monitoring/README.md)                                                                                                   | `monitoring/install.sh` on the cluster; the playbook runs it too                                            |
| SLIs and SLOs                                                                             | [SLO.md](monitoring/SLO.md), [sli.rules.yaml](monitoring/rules/sli.rules.yaml), [slo-thresholds.conf](monitoring/slo-thresholds.conf) | The release gate reads its limits from `slo-thresholds.conf`                                                |
| Alert rules and their tests                                                               | [alerts.rules.yaml](monitoring/rules/alerts.rules.yaml), [rules.test.yaml](monitoring/tests/rules.test.yaml)                          | `monitoring/test-rules.sh`, which CI runs in [monitoring-rules.yml](.github/workflows/monitoring-rules.yml) |
| Dashboards as code                                                                        | [service overview](monitoring/dashboards/service-overview.json), [blue/green release](monitoring/dashboards/release-bluegreen.json)   | Grafana: [Open the UIs](monitoring/README.md#open-the-uis)                                                  |
| SLO gate                                                                                  | [slo-gate.sh](scripts/release/slo-gate.sh)                                                                                            | [Release gate](scripts/release/README.md#release-gate)                                                      |
| A whole blue/green release: candidate, test traffic, gate, switch, second check, rollback | [release.sh](scripts/release/release.sh)                                                                                              | [Full release](scripts/release/README.md#full-release); tests with `bash scripts/release/tests/run.sh`      |
| Release-branch workflow: checks, image build and scan, staging deploy                     | [release-branch.yml](.github/workflows/release-branch.yml)                                                                            | Push a `release/vX.Y.Z` branch, or run **Cut release** in Actions                                           |
| Production workflow                                                                       | [production.yml](.github/workflows/production.yml), [RELEASE.md](app/docs/RELEASE.md)                                                 | Merge the release pull request; see Actions (Production release) and Deployments (production)               |
| Test-only fault injection                                                                 | [fault.middleware.js](app/Howl2Go_backend/src/middleware/fault.middleware.js)                                                         | Off unless `FAULT_ERROR_RATE` or `FAULT_LATENCY_MS` is set on a candidate                                   |
| Evaluation results                                                                        | [docs/evidence/depth2/](docs/evidence/depth2/README.md)                                                                               | Each run's result files are in `runs/`                                                                      |
| Screenshots and releases through the workflow                                             | [Screenshots](docs/evidence/depth2/README.md#screenshots), [releases](docs/evidence/depth2/README.md#releases-through-the-workflow)   | A healthy release, a rejected candidate and a rollback on the Grafana release dashboard                     |

### Area of Depth 3: Resilience and Performance Validation

k6 traffic and controlled failures test each release on staging, and larger studies measure capacity and endurance by hand.

| What                                             | Where                                                                                                                                | How to run or see it                                                                                                              |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| Smoke check on staging                           | [tests/k6/](tests/k6/README.md)                                                                                                      | Runs in [release-branch.yml](.github/workflows/release-branch.yml); a failure stops the release                                   |
| Staging SLO check under load                     | [staging_sli.py](scripts/release/staging_sli.py)                                                                                     | Runs in the same workflow; a failure stops the release                                                                            |
| Backend pod recovery check                       | [staging_pod_recovery.py](scripts/release/staging_pod_recovery.py)                                                                   | Runs in the same workflow; a failure stops the release                                                                            |
| Performance comparison with the previous release | [RELEASE-REGRESSION.md](scripts/performance/RELEASE-REGRESSION.md)                                                                   | Runs in the same workflow; reports only                                                                                           |
| Staging dashboards                               | [release checks](monitoring/dashboards/staging-release-checks.json), [pod recovery](monitoring/dashboards/staging-pod-recovery.json) | Grafana: [Open the UIs](monitoring/README.md#open-the-uis)                                                                        |
| Repeatable baselines                             | [RUNBOOK.md](tests/k6/baselines/RUNBOOK.md)                                                                                          | `npm run perf:baseline`                                                                                                           |
| Capacity and replica scaling                     | [CAPACITY.md](app/docs/CAPACITY.md)                                                                                                  | By hand; [results](docs/evidence/capacity/2026-11-22-capacity.md)                                                                 |
| Spike and two-hour endurance                     | [ENDURANCE.md](app/docs/ENDURANCE.md)                                                                                                | By hand; [results](docs/evidence/endurance/2026-11-22-endurance.md)                                                               |
| Failure and recovery evidence                    | [docs/evidence/](docs/evidence)                                                                                                      | [Pod recovery](docs/evidence/staging-checks/2026-11-20-backend-recovery.md), [manual experiments](docs/evidence/manual/README.md) |

## Workflows

All workflows are in [.github/workflows/](.github/workflows). Pull requests into `dev` run them too, and the path-filtered ones run only when their files change.

| Workflow                                                                        | Runs on                                                            | What it does                                                                                                       |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| [Backend CI](.github/workflows/backend-ci.yml)                                  | Every pull request; push to `dev` or `main`                        | Backend lint and Jest tests against a throwaway MongoDB (`backend-test`, required)                                 |
| [Frontend CI](.github/workflows/frontend-ci.yml)                                | Every pull request; push to `dev` or `main`                        | Frontend lint, Jest tests and production build (`frontend-test`, required)                                         |
| [Static Analysis](.github/workflows/static-analysis.yml)                        | Every pull request; push to `dev` or `main`                        | Semgrep scan (`semgrep`, required)                                                                                 |
| [Cut release](.github/workflows/cut-release.yml)                                | By hand, with a version                                            | Cuts `release/vX.Y.Z` from `dev` with [cut-release.sh](scripts/release/cut-release.sh)                             |
| [Release branch](.github/workflows/release-branch.yml)                          | Push to `release/**`                                               | Reruns the checks, builds and scans images, deploys staging and runs the staging checks                            |
| [Production release](.github/workflows/production.yml)                          | Push to `main` (the release merge); by hand                        | SLO-gated blue/green release of each changed component, with rollback                                              |
| [Monitoring Rules](.github/workflows/monitoring-rules.yml)                      | Changes under `monitoring/`                                        | Unit tests for the Prometheus alert and SLI rules                                                                  |
| [Release Scripts](.github/workflows/release-scripts.yml)                        | Changes to `scripts/release/`, `scripts/resilience/`, SLO settings | Tests the release scripts and the staging checks against local fixtures                                            |
| [Ansible and staging deploy checks](.github/workflows/experiment-ci.yml)        | Changes under `deploy/ansible/` or `deploy/staging/`               | Playbook and shell syntax checks, and the playbook and deployment tests, without a cluster                         |
| [Smoke tooling CI](.github/workflows/smoke-ci.yml)                              | Changes under `tests/k6/` or `scripts/performance/`                | Lints and tests the k6 smoke checks                                                                                |
| [Performance tooling CI](.github/workflows/performance-ci.yml)                  | Changes to the baselines or `scripts/performance/`                 | Lints and tests the traffic profiles and measurement helpers                                                       |
| [Capacity study contracts](.github/workflows/capacity-ci.yml)                   | Changes to the capacity and endurance scripts                      | Unit tests for the capacity, endurance and sampling scripts                                                        |
| [Resilience planning CI](.github/workflows/resilience-ci.yml)                   | Changes under `scripts/resilience/`                                | Tests the read-only pod recovery planner ([README](scripts/resilience/README.md))                                  |
| [Server SLI evidence CI](.github/workflows/server-sli-ci.yml)                   | Changes to `scripts/resilience/server_sli.py`                      | Tests the server-side SLO checks ([SERVER-SLI.md](scripts/resilience/SERVER-SLI.md))                               |
| [Manual staging capacity and endurance](.github/workflows/manual-endurance.yml) | By hand                                                            | Plans, or runs on a dedicated staging window, the endurance study ([guide](app/docs/MANUAL-ENDURANCE-WORKFLOW.md)) |

[Dependabot](.github/dependabot.yml) opens weekly update pull requests into `dev` for both apps' npm packages and the GitHub Actions, so they pass the same checks.

## Using the pipeline

| To                              | Do                                                                                                                       | Details                                                                             |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| Build a cluster on VCL          | Run `deploy/ansible/site.yml` with an inventory and the vault password                                                   | [Provision a new reservation](deploy/ansible/README.md#provision-a-new-reservation) |
| Start a release                 | Actions, **Cut release**, keep "Use workflow from" on `main`, enter the version. The branch is always cut from `dev`     | [From a feature to production](app/docs/RELEASE.md#from-a-feature-to-production)    |
| Release to production           | Review and merge the release pull request into `main`                                                                    | [What production.yml does](app/docs/RELEASE.md#what-productionyml-does)             |
| Watch a release                 | Actions (Production release), and the Grafana blue/green dashboard                                                       | [Open the UIs](monitoring/README.md#open-the-uis)                                   |
| Go back to the previous version | `scripts/release/rollback.sh <component> production` moves users back to the idle slot, where the old version still runs | [Going back](app/docs/RELEASE.md#going-back)                                        |
| Turn releases off               | Set the repository variables `STAGING_RELEASES` or `PRODUCTION_RELEASES` to anything but `on`                            | [Turning releases on and off](app/docs/RELEASE.md#turning-releases-on-and-off)      |

## Tools

- GitHub Actions: CI on GitHub-hosted runners; release and production jobs on a runner in the cluster
- Docker images in GitHub Container Registry, scanned with Trivy
- K3s on VCL machines, provisioned with Ansible, with secrets in Ansible Vault; k3d for a local cluster
- Blue/green releases gated on SLOs, with automatic rollback
- Prometheus, Grafana and Alertmanager, installed with Helm
- k6 for smoke, load and endurance tests
- Husky, ESLint, Jest and Semgrep: checks before each commit and on every pull request

## Tests

```bash
# Backend, from the repository root. USE_MEMORY_DB=true runs against a throwaway
# in-memory MongoDB; without it the tests use MONGODB_URI from .env and delete its data
cd app/Howl2Go_backend
USE_MEMORY_DB=true CI=true npm test

# Frontend, from the repository root
cd app/Howl2Go_frontend
npm test

# Release scripts
bash scripts/release/tests/run.sh

# Alert rules
monitoring/test-rules.sh
```

- 446 backend and 433 frontend tests, run by CI on every pull request and release branch
- Tests for the release scripts, the Ansible roles and the alert rules (`scripts/release/tests/`, `deploy/ansible/tests/`, `monitoring/tests/`)

## Project structure

```
Howl2Go/
├── .github/workflows/        # CI, release-branch and production workflows
├── app/
│   ├── Howl2Go_backend/      # Express.js API server
│   ├── Howl2Go_frontend/     # Next.js React app
│   ├── data/fast-food/       # Nutrition CSV for npm run import:fastfood
│   └── docs/                 # CI, release and application documentation
├── deploy/                   # Ansible, staging, production and local k3d
├── docs/evidence/            # Measured results
├── monitoring/               # Prometheus, Grafana, alerts and SLOs
├── scripts/                  # Release, performance and resilience scripts
├── tests/k6/                 # Smoke, staging and baseline tests
├── final_report.md           # Final report (final_report.pdf is the submitted copy)
├── status_report.md          # Status report
└── README.md                 # This file
```

## Known limitations

- The preview copy and staging can be reached from outside the cluster during a release (#135).
- A backend pod that starts while MongoDB is down restarts until the database is back (#208).
- Alerts show in Alertmanager and Grafana but aren't sent to Discord.
- The backend still uses `prom-client`, which its maintainers have deprecated (#36).

## The application

Howl2Go replaces menus with search in plain English, such as _"meal under 500 calories"_ or _"low fat burger"_. The backend asks an LLM (Qwen3.8 27B through Groq) to turn the query into nutritional criteria, searches 1,146 items from McDonald's, Burger King, Wendy's, KFC, Taco Bell and Pizza Hut in MongoDB, and ranks the results. Prices are estimates derived from calories, because the dataset has none. Users can sign in and keep a cart.

| Home Page                                                              | Search Results                                                                 |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| <img src="app/docs/screenshots/home.png" width="400" alt="Home Page"/> | <img src="app/docs/screenshots/results.png" width="400" alt="Search Results"/> |

**Stack:** Next.js 16, React 19, TypeScript 5, Tailwind CSS 4 and Framer Motion; Node.js 22, Express 5, Mongoose and the Groq SDK.

### Run it locally

Needs Node.js 22.23.5 (`.nvmrc`; `nvm use` picks it up), npm 10, a MongoDB database and a [Groq API key](https://console.groq.com).

```bash
git clone https://github.com/harsha711/Howl2Go.git
cd Howl2Go/app/Howl2Go_backend
npm install
cp .env.example .env
# Edit .env: set MONGODB_URI and GROQ_API_KEY, and replace JWT_SECRET,
# JWT_REFRESH_SECRET and SESSION_SECRET with random strings of 32+ characters
npm run import:fastfood
npm run dev

# In a second terminal
cd Howl2Go/app/Howl2Go_frontend
npm install
npm run dev
```

Then open **http://localhost:3000**. Sign-up and login fail with a server error until `JWT_SECRET` is set. The [developer setup guide](app/docs/DEVELOPER_SETUP.md) has the details, and `deploy/local/k3d-up.sh` starts a local k3d cluster for the deployment files.

### Documentation

| Document                                                                                | Description                                                               |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [Continuous Integration](app/docs/CI.md)                                                | Branch triggers, quality gates, runner requirements, and local checks     |
| [Releasing to production](app/docs/RELEASE.md)                                          | From a release branch to production, the release workflow, and going back |
| [VCL provisioning](deploy/ansible/README.md)                                            | Ansible provisioning, repeat runs and validation                          |
| [Monitoring](monitoring/README.md)                                                      | Prometheus, Grafana, alerts and SLOs                                      |
| [k6 Smoke Tests](tests/k6/README.md)                                                    | Configurable frontend/backend smoke checks and release-gate interface     |
| [Getting Started](app/docs/GETTING_STARTED.md)                                          | Complete user guide with search examples                                  |
| [Developer Setup](app/docs/DEVELOPER_SETUP.md)                                          | Development environment setup                                             |
| [API Documentation](app/docs/API_DOCUMENTATION.md)                                      | REST API reference                                                        |
| [Features](app/docs/FEATURES.md)                                                        | Complete feature catalog                                                  |
| [Testing Guide](app/docs/TESTING_GUIDE.md)                                              | How the backend and frontend tests are organised and run                  |
| [Git hooks](app/docs/PRE-COMMIT-HOOKS.md)                                               | The Husky pre-commit and post-commit hooks                                |
| [Database Schema](app/docs/DATABASE_SCHEMA.md)                                          | MongoDB collections and fields                                            |
| [Backend](app/Howl2Go_backend/README.md) and [frontend](app/Howl2Go_frontend/README.md) | Each app's own README                                                     |

## Contributing

See the [Contributing Guide](CONTRIBUTING.md) for details.

1. Open an issue that explains the change, with a checklist and a "Done when" line
2. Branch off the latest `dev` as `<unity_id>__<topic>`
3. Make small commits such as `fix(cart): …`, each ending with `Refs #<issue>`
4. Open a pull request into `dev` with `Closes #<issue>`. It merges after a review and passing `backend-test`, `frontend-test` and `semgrep`
5. Releases go from `dev` to `main` through a release branch ([RELEASE.md](app/docs/RELEASE.md))

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
