## 1. What is GitHub Actions?
**GitHub Actions is an event-driven CI/CD platform where workflows are triggered by GitHub events, executed by runners, secured with secrets/OIDC, and commonly used to automate build, test, and deployment pipelines.**
GitHub Actions is a CI/CD platform built into GitHub that automates workflows such as:

* Build
* Test
* Security scans
* Docker image creation
* Deployment to Kubernetes, AWS, Azure, GCP, etc.

Workflow files are stored in:

```text
.github/workflows/
```

Example:

```yaml
name: CI

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Run tests
        run: npm test
```

## 2. What are the main components of a GitHub Actions workflow?

### Workflow

The entire YAML file.

### Event (Trigger)

```yaml
on:
  push:
  pull_request:
```

### Job

A group of steps running on a runner.

```yaml
jobs:
  build:
```

### Step

An individual task.

```yaml
steps:
  - run: echo "Hello"
```

### Action

Reusable automation.

```yaml
- uses: actions/checkout@v4
```

## 3. Difference between GitHub Runner and GitHub Action?

**Runner**

The machine that executes jobs.

Examples:

* ubuntu-latest
* windows-latest
* self-hosted runner

**Action**

Reusable code that performs a task.

Example:

```yaml
uses: actions/checkout@v4
```

## 4. What is a Self-Hosted Runner?

Instead of GitHub-managed runners, you provide your own server.

Benefits:

* More CPU/RAM
* Private network access
* Access to internal resources
* Lower cost for large workloads

Interview answer:

> Self-hosted runners are useful when workflows need access to private infrastructure or custom software unavailable on GitHub-hosted runners.

## 5. How do you store secrets in GitHub Actions?

Use GitHub Secrets.

Repository:

```text
Settings
 → Secrets and Variables
 → Actions
```

Example:

```yaml
env:
  AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
```

Never hardcode:

```yaml
AWS_ACCESS_KEY_ID: ABC123
```

## 6. Difference between Variables and Secrets?

| Variables          | Secrets            |
| ------------------ | ------------------ |
| Visible            | Encrypted          |
| Non-sensitive data | Sensitive data     |
| Environment names  | Passwords/API keys |
| Printed in logs    | Masked in logs     |

---

## 7. How do you pass data between jobs?

Use job outputs.

Job 1:

```yaml
jobs:
  build:
    outputs:
      version: ${{ steps.setver.outputs.version }}
```

Job 2:

```yaml
needs: build

run: echo ${{ needs.build.outputs.version }}
```

---

## 8. What is `needs`?

Defines job dependency.

```yaml
jobs:
  build:

  test:
    needs: build

  deploy:
    needs: test
```

Execution order:

```text
Build
  ↓
Test
  ↓
Deploy
```

---

## 9. How can jobs run in parallel?

Jobs without dependencies run simultaneously.

```yaml
jobs:
  frontend:
  backend:
```

Both run at the same time.

---

## 10. What is a Matrix Strategy?

Run the same job against multiple environments.

```yaml
strategy:
  matrix:
    node-version: [18,20]
```

Runs:

```text
Node 18
Node 20
```

in parallel.

---

## 11. How do you cache dependencies?

Example:

```yaml
- uses: actions/cache@v4
```

Cache:

* npm modules
* Maven dependencies
* pip packages

Benefits:

* Faster builds
* Lower execution time

---

## 12. How do you deploy to Kubernetes using GitHub Actions?

Typical flow:

```text
Code Push
 ↓
Build Docker Image
 ↓
Push to Registry
 ↓
Update K8s Manifest
 ↓
kubectl apply
```

Example:

```yaml
- run: kubectl apply -f deployment.yaml
```

---

## 13. How do you use environments?

Example:

```yaml
environment: production
```

Benefits:

* Approval gates
* Environment secrets
* Deployment history

---

## 14. How do you implement manual approval before production deployment?

Use environments.

```yaml
environment:
  name: production
```

Configure required reviewers.

Workflow pauses until approved.

---

## 15. What is a Reusable Workflow?

Instead of duplicating YAML:

```yaml
uses: org/repo/.github/workflows/deploy.yml@main
```

Benefits:

* Standardization
* Less duplication
* Easier maintenance

---

## 16. Difference between Composite Actions and Reusable Workflows?

| Composite Action  | Reusable Workflow         |
| ----------------- | ------------------------- |
| Reuse steps       | Reuse entire workflow     |
| Runs inside a job | Can contain multiple jobs |
| Simpler           | More powerful             |

---

## 17. How do you trigger one workflow from another?

```yaml
on:
  workflow_call
```

or

```yaml
workflow_dispatch
```

---

## 18. How would you secure a GitHub Actions pipeline?

Expected senior-level answer:

* Use GitHub Secrets
* Least privilege IAM roles
* Protect branches
* Require PR reviews
* Pin action versions
* Use OIDC instead of long-lived cloud credentials
* Scan dependencies
* Use environment approvals
* Restrict self-hosted runners

---

## 19. What is OIDC in GitHub Actions?

OpenID Connect allows GitHub Actions to obtain short-lived cloud credentials.

Instead of:

```text
AWS Access Key
AWS Secret Key
```

GitHub requests temporary tokens from cloud providers.

Benefits:

* No stored credentials
* Improved security
* Automatic rotation

---

## 20. Senior Scenario Question

### Q: Your deployment workflow fails after Docker image build but before deployment. How would you troubleshoot?

Answer:

1. Check workflow logs.
2. Verify runner status.
3. Verify secrets and credentials.
4. Check registry push success.
5. Verify Kubernetes connectivity.
6. Check deployment manifests.
7. Validate RBAC permissions.
8. Re-run failed job with debug logging.
9. Check environment approval status.
10. Review recent workflow changes.

# how will configure selfhosted runner group and labels
It's important to know that **labels are configured on the runner itself**, while **runner groups are configured in GitHub (Organization settings).**

### Quick Interview Summary

* **Labels** = scheduling mechanism (`runs-on` matches labels).
* **Runner Groups** = access control mechanism (which repositories can use which runners).
* In production, use **runner groups for security** and **labels for job routing**.
# 1. Configure Runner Labels

When registering a runner:

```bash
./config.sh \
  --url https://github.com/my-org \
  --token <TOKEN> \
  --labels linux,build,docker
```

This runner gets:

```text
self-hosted
linux
build
docker
```

You can verify in GitHub:

```text
Organization
 → Settings
 → Actions
 → Runners
```

Example:

```text
runner-build-01

Labels:
✓ self-hosted
✓ linux
✓ build
✓ docker
```

Another runner:

```bash
./config.sh \
  --url https://github.com/my-org \
  --token <TOKEN> \
  --labels linux,production
```

Now:

```text
runner-prod-01

Labels:
✓ self-hosted
✓ linux
✓ production
```
# 2. Use Labels in Workflow

Build jobs:

```yaml
jobs:
  build:
    runs-on: [self-hosted, build]
```

GitHub selects any runner with:

```text
self-hosted
build
```
Production deployment:

```yaml
jobs:
  deploy:
    runs-on: [self-hosted, production]
```

Only runners with the `production` label can execute it.


# 3. Configure Runner Groups

Runner groups are managed from GitHub UI.

Navigate to:

```text
Organization
 → Settings
 → Actions
 → Runner groups
```

Create groups such as:

```text
Build-Runners
Prod-Runners
QA-Runners
```

Assign runners:

```text
Build-Runners
 ├─ runner-build-01
 ├─ runner-build-02

Prod-Runners
 └─ runner-prod-01
```

# 4. Restrict Repository Access

Example:

```text
Prod-Runners
```

Allowed repositories:

```text
payment-service
billing-service
```

Not allowed:

```text
dev-sandbox
```

This prevents unauthorized repositories from using production runners.

---

# Real Production Example

Organization:

```text
fintech-org
```

Repositories:

```text
payment-service
user-service
notification-service
```

Runner Groups:

```text
Build-Runners
Prod-Runners
```

Runners:

```text
runner-build-01
  labels:
    self-hosted
    linux
    build

runner-build-02
  labels:
    self-hosted
    linux
    build

runner-prod-01
  labels:
    self-hosted
    linux
    production
```

Workflow:

```yaml
build:
  runs-on: [self-hosted, build]

deploy:
  runs-on: [self-hosted, production]
```

Result:

```text
Build Job
 → runner-build-01 OR runner-build-02

Deploy Job
 → runner-prod-01 only
```

# Interview Follow-up

**Q: Can I add or change labels after runner registration?**

**Answer:**
Yes.

Either:

* From GitHub UI (for organization/repository runners, where supported), or
* Reconfigure the runner:

```bash
./config.sh remove
./config.sh --labels linux,build,newlabel
```

or update labels through runner management settings.

# can we use same self-host runner to more one actions workflow or repo?
Yes, **a single self-hosted runner can be used by multiple workflows and even multiple repositories**, depending on where you register it.

### 1. Runner registered at Repository level

If a runner is registered to a specific repository:

```text
Repository A
 ├─ Workflow 1
 ├─ Workflow 2
 └─ Self-hosted Runner
```

All workflows in that repository can use the runner:

```yaml
runs-on: self-hosted
```

---

### 2. Runner registered at Organization level

If registered at the organization level:

```text
Organization
 ├─ Repo A
 ├─ Repo B
 ├─ Repo C
 └─ Self-hosted Runner
```

Multiple repositories can share the same runner (subject to access policies).

This is a common enterprise setup.

---

### 3. Can multiple workflows run simultaneously on the same runner?

By default, **one runner process handles one job at a time**.

Example:

```text
Runner-01

Job A → Running
Job B → Waiting
Job C → Waiting
```

The jobs are queued until the runner becomes available.

---

### 4. How do you achieve parallel execution?

Deploy multiple runners:

```text
Runner-01
Runner-02
Runner-03
```

Now GitHub can distribute jobs:

```text
Job A → Runner-01
Job B → Runner-02
Job C → Runner-03
```

---

### 5. Senior Interview Question

**Q: Can multiple repositories share a self-hosted runner?**

**Answer:**
Yes. If the runner is registered at the organization or enterprise level and configured with the appropriate runner groups and repository access permissions, multiple repositories can use the same runner.

---

### 6. Common Production Pattern

For Kubernetes deployments:

```text
GitHub Organization
 ├─ app1-repo
 ├─ app2-repo
 ├─ app3-repo

Self-hosted Runner Pool
 ├─ runner-01
 ├─ runner-02
 ├─ runner-03
```

All repositories use:

```yaml
runs-on: [self-hosted, linux]
```

and GitHub automatically assigns jobs to available runners.


**Q: What happens if a self-hosted runner goes offline during a workflow?**

**Answer:**
The running job fails (or may be marked as lost depending on timing). Future jobs remain queued until another eligible runner becomes available. In production, teams typically deploy multiple runners and use autoscaling mechanisms (for example, runners on Kubernetes) to avoid a single point of failure.


# How do you ensure deployment jobs always run on a specific runner while build jobs can run on any available runner?

Answer:

Assign unique labels to dedicated runners (e.g., production).
Configure deployment workflows with runs-on: [self-hosted, production].
Assign common labels (e.g., build) to a pool of build runners.
Configure build workflows with runs-on: [self-hosted, build].
GitHub automatically selects any available runner from the matching pool, while deployment jobs are pinned to the dedicated runner.

This is usually handled with **runner labels** and **runner groups**.

## Scenario 1: A specific workflow must run on a specific runner

Suppose you have:

```text
runner-01 labels:
  self-hosted
  linux
  prod

runner-02 labels:
  self-hosted
  linux
  dev
```

Workflow:

```yaml
jobs:
  deploy-prod:
    runs-on: [self-hosted, linux, prod]

    steps:
      - run: echo "Deploying to production"
```

Only `runner-01` matches all labels, so GitHub schedules the job there.

---

## Scenario 2: A workflow can run on any available runner

Suppose all runners have:

```text
runner-01:
  self-hosted
  linux

runner-02:
  self-hosted
  linux

runner-03:
  self-hosted
  linux
```

Workflow:

```yaml
jobs:
  build:
    runs-on: [self-hosted, linux]

    steps:
      - run: echo "Building"
```

GitHub automatically picks any idle runner that matches those labels.

```text
Job 1 → runner-02
Job 2 → runner-01
Job 3 → runner-03
```

---

## Scenario 3: Dedicated deployment runner + shared build runners

A common production setup:

```text
runner-prod-01
  labels:
    self-hosted
    linux
    production

runner-build-01
  labels:
    self-hosted
    linux
    build

runner-build-02
  labels:
    self-hosted
    linux
    build
```

Build job:

```yaml
build:
  runs-on: [self-hosted, linux, build]
```

Can run on either build runner.

Deploy job:

```yaml
deploy:
  runs-on: [self-hosted, linux, production]
```

Always runs on the production runner.

---

## Scenario 4: Organization Runner Groups

You can also create runner groups such as:

```text
Production-Runners
Build-Runners
QA-Runners
```

and restrict repositories to specific groups.

Example:

```text
payment-service
  → Production-Runners

dev-sandbox
  → Build-Runners
```

This adds an access-control layer beyond labels.

**Q: How would you securely access AWS Secrets Manager from GitHub Actions?**

**Answer:**

* Configure GitHub OIDC trust with AWS IAM.
* Use `aws-actions/configure-aws-credentials` to assume an IAM role.
* Grant the role `secretsmanager:GetSecretValue`.
* Retrieve secrets using AWS CLI or the AWS Secrets Manager action.
* Mask secrets in logs and avoid storing them in GitHub Secrets.

## Follow-up: Why OIDC instead of AWS Access Keys?

Traditional approach:

```text
GitHub Secret:
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

Problems:

* Long-lived credentials
* Rotation overhead
* Risk of leakage

OIDC approach:

* No stored AWS keys
* Temporary credentials
* Automatic expiration
* Better security posture

## Method 1: Using OIDC (Recommended)

### Configure AWS Credentials

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    permissions:
      id-token: write
      contents: read

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-role
          aws-region: ap-south-1
```

This assumes an IAM role using GitHub's OIDC token.

---

### Read Secret from AWS Secrets Manager

```yaml
      - name: Get Secret
        run: |
          DB_PASSWORD=$(aws secretsmanager get-secret-value \
            --secret-id prod/db-password \
            --query SecretString \
            --output text)

          echo "::add-mask::$DB_PASSWORD"
          echo "DB_PASSWORD=$DB_PASSWORD" >> $GITHUB_ENV
```

Now it can be used:

```yaml
      - name: Deploy
        run: |
          echo "Using secret"
          ./deploy.sh
```

## Method 2: Using AWS Action

AWS provides an action for fetching secrets.

```yaml
- name: Get secrets
  uses: aws-actions/aws-secretsmanager-get-secrets@v2
  with:
    secret-ids: |
      prod/db-password
    parse-json-secrets: true
```

The secret becomes available as environment variables.

---

## Required IAM Permissions

The role used by GitHub Actions needs:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:ap-south-1:123456789012:secret:prod/db-password*"
    }
  ]
}
```
