# infra

Terraform for all AWS infrastructure. Nothing in this project is created by clicking in the console.

Coming in Weeks 2–11:

- `bootstrap/`: the S3 bucket that stores Terraform state (Week 2).
- `modules/network/`: a VPC across two availability zones (Week 3).
- `shared/`: what survives each teardown: the image registry (Week 4), the DNS zone (Week 5) and the GitHub OIDC roles (Week 7). Applied once, never destroyed.
- This folder: one environment, dev or prod (Week 9), with ECS Fargate, an HTTPS load balancer, RDS, Secrets Manager, least-privilege IAM, auto-scaling and alarms (Weeks 4–10), and SLO burn-rate alerts and saved log queries (Week 11).
