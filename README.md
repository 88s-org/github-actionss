# GitHub Actions — DevSecOps Batch 88s

Teaching guide: Jenkins → GitHub Actions migration for DevSecOps with AWS students.

---

## Quick Reference: Jenkins vs GitHub Actions

| Jenkins | GitHub Actions |
|---------|---------------|
| `Jenkinsfile` | `.github/workflows/*.yml` |
| `pipeline {}` | `name:` + `on:` + `jobs:` |
| `agent any` | `runs-on: ubuntu-latest` |
| `agent { label 'linux' }` | `runs-on: [self-hosted, linux]` |
| `stages {}` | `jobs:` (each job = a stage) |
| `stage('Build')` | `build:` (job id) |
| `steps { sh 'cmd' }` | `steps: - run: cmd` |
| `parallel { }` | jobs with no `needs:` (auto-parallel) |
| `when { branch 'main' }` | `if: github.ref_name == 'main'` |
| `post { always {} }` | `if: always()` on a step |
| `post { success {} }` | `if: success()` |
| `post { failure {} }` | `if: failure()` |
| `environment { K=V }` | `env: K: V` at workflow/job/step |
| `credentials('id')` | `${{ secrets.NAME }}` |
| `parameters { }` | `on.workflow_dispatch.inputs:` |
| `options { timeout(...) }` | `timeout-minutes:` |
| `options { retry(3) }` | `uses: nick-fields/retry@v3` |
| `options { disableConcurrentBuilds() }` | `concurrency:` |
| `stash / unstash` | `upload-artifact` / `download-artifact` |
| `@Library('lib') _` | `uses: org/repo/.github/workflows/file.yml@ref` |
| Shared library step | Composite Action (`.github/actions/`) |
| `withAWS(credentials:'id')` | `aws-actions/configure-aws-credentials@v4` (OIDC) |
| `checkout scm` | `uses: actions/checkout@v4` |
| `tool name:'JDK21'` | `uses: actions/setup-java@v4` |

---

## Workflow Files (teach in order)

| # | File | Concept | Jenkins Equivalent |
|---|------|---------|-------------------|
| 01 | `01-hello-world.yml` | Basic workflow structure | Simple Declarative Pipeline |
| 02 | `02-triggers.yml` | All trigger types | `triggers {}` block |
| 03 | `03-environment-secrets.yml` | Env vars, secrets, scopes | `environment {}`, `withCredentials` |
| 04 | `04-stages-jobs.yml` | Jobs, sequential + parallel | `stages {}`, `parallel {}` |
| 05 | `05-conditions.yml` | Conditional steps and jobs | `when {}` block |
| 06 | `06-post-build.yml` | Post-build actions | `post {}` block |
| 07 | `07-options.yml` | Options, matrix, permissions | `options {}`, `matrix {}` |
| 08 | `08-reusable-workflows.yml` | Calling reusable workflows | `@Library` + pipeline call |
| 08b | `08b-reusable-called.yml` | Defining reusable workflows | Shared library pipeline template |
| 09 | `09-devsecops-pipeline.yml` | Full DevSecOps + AWS EKS | Complete Jenkinsfile |
| 10 | `10-caching-artifacts.yml` | Cache + Artifacts | `stash/unstash`, workspace cache |
| 11 | `11-composite-action.yml` | Composite action usage | Shared library step call |

---

## Key Structural Differences

### 1. Agent per Job (not per pipeline)
```
Jenkins: one agent for the whole pipeline (unless parallel stages)
GitHub:  each JOB gets its OWN fresh runner — no shared workspace
         → use upload-artifact/download-artifact to pass files between jobs
```

### 2. No Scripted Pipelines
```
Jenkins: Scripted Pipeline (Groovy) vs Declarative Pipeline
GitHub:  Always YAML — no scripted equivalent
         Complex logic goes in shell scripts or custom Actions
```

### 3. Secrets are never printed
```
Jenkins: you can accidentally log credentials
GitHub:  any secret value is automatically masked as *** in logs
```

### 4. OIDC — No Static AWS Keys Needed
```
Jenkins: needs aws-credentials plugin + stored Access Key/Secret
GitHub:  OIDC lets GitHub prove identity to AWS → assume IAM role
         NO Access Keys stored anywhere!
```

### 5. Environment = Deployment Gate
```
Jenkins: environment block = just variables
GitHub:  environment: staging = deployment target with:
           - Required reviewers (manual approval)
           - Environment-specific secrets
           - Deployment history and logs
```

---

## Folder Structure

```
github-actions/
├── README.md                              ← this file
└── .github/
    ├── workflows/
    │   ├── 01-hello-world.yml
    │   ├── 02-triggers.yml
    │   ├── 03-environment-secrets.yml
    │   ├── 04-stages-jobs.yml
    │   ├── 05-conditions.yml
    │   ├── 06-post-build.yml
    │   ├── 07-options.yml
    │   ├── 08-reusable-workflows.yml      ← CALLER
    │   ├── 08b-reusable-called.yml        ← CALLEE (shared library template)
    │   ├── 09-devsecops-pipeline.yml      ← Full pipeline (teach last)
    │   ├── 10-caching-artifacts.yml
    │   └── 11-composite-action.yml
    └── actions/
        └── deploy-eks/
            └── action.yml                 ← Composite Action (shared library step)
```

---

## GitHub Setup Checklist (for students)

- [ ] Fork/create a GitHub repo
- [ ] Go to **Settings → Secrets and Variables → Actions** → add secrets:
  - `AWS_ROLE_ARN` — IAM role for OIDC
  - `AWS_PROD_ROLE_ARN` — prod IAM role
  - `SONAR_TOKEN` — SonarQube token
  - `SLACK_WEBHOOK` — Slack incoming webhook URL
- [ ] Go to **Settings → Environments** → create: `staging`, `production`
  - Add required reviewers to `production`
- [ ] Go to **Settings → Actions → General** → enable Actions
- [ ] For OIDC: set up AWS IAM Identity Provider for GitHub
