# cloud-secure-platform

A secure, production-style platform on AWS, built entirely with Infrastructure as Code and shipped through a DevSecOps pipeline, plus a Python tool that scans AWS accounts for security misconfigurations.

> 🚧 Work in progress: built over 16 weeks, plus 3 optional Kubernetes weeks. Currently on Week 1. Progress is tracked below.

## What it will do

- Run a containerised Python API on ECS Fargate in private subnets, behind an HTTPS load balancer, with a private PostgreSQL database.
- Keep every password out of code, Git and Terraform: the database password lives in Secrets Manager and is injected at startup.
- Test, scan and deploy every change with GitHub Actions, logging in to AWS through OIDC with no stored keys.
- Block a change that leaks a secret, uses a vulnerable library, opens a risky port or ships a container image with critical vulnerabilities.
- Build each image once, deploy it to dev, smoke-test it, and promote it to prod only after approval. A release that fails its health checks rolls itself back.
- Measure reliability against a 99.5% availability SLO, with burn-rate alerts, structured JSON logs and a daily check for configuration drift.
- Audit the AWS account with a custom scanner (7 checks, mapped to the CIS AWS Foundations Benchmark where one applies), proven against deliberately planted flaws and run weekly.

## How it fits together

```mermaid
flowchart LR
  U[User] --> DNS[Route 53]
  DNS --> ALB[Load balancer, HTTPS<br/>public subnets]
  ALB --> APP[App on ECS Fargate<br/>private subnets]
  APP --> DB[(RDS PostgreSQL<br/>private subnets)]
  SM[Secrets Manager] -. database password .-> APP
  GH[GitHub Actions] -. OIDC, no stored keys .-> APP
  SC[Security scanner] -. read-only checks .-> APP
```

Every change goes through the same pipeline:

```mermaid
flowchart LR
  PR[Pull request] --> G{Tests and security gates<br/>gitleaks, Bandit, pip-audit, Checkov}
  G -->|merge| B[Build image once<br/>ECR scan: no criticals]
  B --> D[Deploy to dev<br/>smoke test]
  D -->|approval| P[Deploy to prod<br/>automatic rollback]
```

## Repository layout

The folders fill in as the weeks progress.

| Folder | What it is |
| --- | --- |
| [`app/`](app/) | Python REST API (FastAPI + PostgreSQL), packaged with Docker |
| [`infra/`](infra/) | Terraform for one environment (dev or prod): VPC, ECS Fargate, HTTPS load balancer, RDS, IAM, alarms and SLOs |
| `infra/shared/` | Terraform for what survives each teardown: the image registry, DNS zone and GitHub OIDC roles |
| `infra/bootstrap/` | The S3 bucket that stores Terraform state |
| [`scanner/`](scanner/) | Python/boto3 tool that finds AWS security misconfigurations |
| `lab/` | Deliberately insecure resources for testing the scanner, created and destroyed in one sitting |
| [`.github/workflows/`](.github/workflows/) | CI with security gates, dev → prod deploys, drift check, weekly security scan |
| [`docs/`](docs/) | Architecture diagrams, SLOs, runbook and postmortems |
| `k8s/` | Optional: the same app on Kubernetes, deployed with Argo CD |

## Security by design

- **Network layers:** only the load balancer faces the internet. The app accepts traffic only from the load balancer, and the database only from the app.
- **No secrets in code:** RDS generates the password and Secrets Manager holds it. The app's execution role may read that one secret and nothing else.
- **No stored cloud keys:** GitHub Actions gets short-lived credentials through OIDC. Separate roles build images and deploy them, with one deploy role per environment.
- **Security gates on every pull request:** secret scanning, static analysis, dependency scanning and Terraform scanning, plus a container image scan before every deploy. Every skipped check has a written reason.
- **Supply chain:** third-party actions are pinned to commit SHAs, and Dependabot keeps them up to date.
- **Detection:** SLO burn-rate alarms, a daily drift check, and a weekly account scan that publishes only counts, never resource names.

## Tech stack

Python · FastAPI · PostgreSQL · Docker · Terraform · AWS (VPC, ECS Fargate, ECR, ALB, ACM, Route 53, RDS, Secrets Manager, CloudWatch, IAM) · GitHub Actions (OIDC, environments) · Checkov · gitleaks · Bandit · pip-audit · Dependabot · Infracost · Locust · boto3 · moto · optional: Kubernetes, kind, Kustomize, Argo CD

## Progress

**Phase 1: Build the platform**

- [ ] Week 1: AWS account, IAM, app running locally with Docker Compose
- [ ] Week 2: Terraform basics and remote state
- [ ] Week 3: VPC networking
- [ ] Week 4: Shared Terraform layer, ECR and ECS Fargate
- [ ] Week 5: Load balancer, HTTPS, RDS
- [ ] Week 6: Secrets, least-privilege IAM, security groups

**Phase 2: Automate and operate**

- [ ] Week 7: CI/CD with GitHub Actions and OIDC
- [ ] Week 8: DevSecOps security gates in CI
- [ ] Week 9: dev and prod environments, safe deploys with automatic rollback
- [ ] Week 10: Auto-scaling, monitoring, load testing
- [ ] Week 11: SLOs, structured logs, drift and cost checks

**Phase 3: Security scanner**

- [ ] Week 12: Scanner v1 (public S3, open security groups, root account)
- [ ] Week 13: Scanner v2 (IAM, encryption, CloudTrail), reports and allowlist
- [ ] Week 14: Lab experiment and weekly scheduled scan

**Phase 4: Prove it and present it**

- [ ] Week 15: Incident drills, runbook, postmortem, DORA metrics
- [ ] Week 16: Final docs, demo and results

**Stretch (optional)**

- [ ] Week 17: Kubernetes basics with kind
- [ ] Week 18: Kubernetes security: pod hardening and network policy
- [ ] Week 19: GitOps with Argo CD

## Results

Filled in as each part is finished, with real measurements.

| What | Result |
| --- | --- |
| Load test: requests per second and p95 latency | Week 10 |
| Scanner: planted issues found, false positives | Week 14 |
| Incident drills: time to detect and time to recover | Week 15 |
| DORA metrics: deploy frequency, lead time, change failure rate | Week 15 |
| Estimated monthly cost per environment | Week 16 |

## Cost control

Everything that bills by the hour is destroyed at the end of each working session with `terraform destroy`. Only the shared layer stays (image registry, DNS zone, GitHub roles), which costs well under a dollar a month. From Week 11, Infracost comments on every pull request with the monthly cost of the change.
