# AWS ECS Fargate — FastAPI with Terraform and GitHub Actions

A containerized **FastAPI** application deployed on **Amazon ECS Fargate** behind a public **Application Load Balancer (ALB)**. **Terraform** defines the AWS infrastructure, and **GitHub Actions** builds Docker images, pushes them to **Amazon ECR**, and initiates ECS deployments when application files change.

The implemented architecture has a **public load-balancing layer** and a **private application layer** across two Availability Zones. It includes CPU-based service auto scaling, ALB health checks, and centralized CloudWatch logging. A PostgreSQL database is **not deployed**; an RDS security group exists only for possible future integration.

---

## Architecture

```mermaid
flowchart TB
    User([Users]) -->|HTTP :80| ALB

    subgraph VPC["VPC 10.0.0.0/16 · us-east-1"]
        subgraph Public["Public subnets · us-east-1a / 1b"]
            ALB[Application Load Balancer]
            NAT[NAT Gateway]
        end
        subgraph Private["Private subnets · us-east-1a / 1b"]
            ECS[ECS Fargate service<br/>FastAPI :8080<br/>1–3 tasks]
        end
    end

    IGW[Internet Gateway] --- Public
    ALB -->|HTTP :8080| ECS
    ECS -. outbound via NAT .-> NAT
    NAT --> IGW

    ECR[(Amazon ECR)] -. image pulls .-> ECS
    ECS --> CW[CloudWatch Logs]
    AS[CPU target tracking<br/>60%] -. scales .-> ECS
```

**How traffic flows**

1. Users reach the **Application Load Balancer** in the public subnets on port 80.
2. The ALB forwards requests to **Fargate tasks** running in the private subnets on port 8080.
3. Tasks have **no public IPs**. They reach the internet (for example, to pull images) only through the **NAT Gateway**.
4. The ALB checks `/health` every 15 seconds and only sends traffic to healthy tasks.
5. Container logs stream to **CloudWatch Logs**.

---

## Security Design

Network isolation, security-group rules, and IAM roles restrict access to the application components. The RDS security group is defined for **future use only**; no database instance is deployed.

| Security group | Inbound rule | Allowed source |
|---|---|---|
| ALB | TCP 80 | Internet (`0.0.0.0/0`) |
| ECS tasks | TCP 8080 | ALB security group only |
| RDS (unused; future integration) | TCP 5432 | ECS tasks security group only |

- **Private workloads:** Fargate tasks run in private subnets with `assign_public_ip = false`.
- **Public entry point:** The internet-facing ALB accepts HTTP on port 80; HTTPS is a future enhancement.
- **Controlled application access:** The ECS security group allows inbound port 8080 only from the ALB security group.
- **Outbound connectivity:** A NAT Gateway in a public subnet provides outbound internet access for tasks in private subnets. The ALB and ECS security groups currently allow all outbound traffic.
- **IAM task execution:** The task execution role attaches `AmazonECSTaskExecutionRolePolicy` for ECR image pulls and CloudWatch Logs access.
- **Container scanning:** Amazon ECR is configured with `scan_on_push = true`.
- **CI/CD credentials:** The workflow references GitHub Actions secrets for AWS access keys. Switching to short-lived credentials via GitHub OIDC is planned.

**Planned security upgrades:** HTTPS with AWS Certificate Manager, GitHub OIDC authentication, and appropriate secret management if a database is introduced.

---

## Auto Scaling

The ECS service is configured to scale automatically using **target tracking** on average CPU:

| Setting | Value |
|---|---|
| Minimum tasks | 1 |
| Maximum tasks | 3 |
| CPU target | 60% |
| Scale-out cooldown | 60 seconds |
| Scale-in cooldown | 120 seconds |

AWS uses the 60% CPU target to adjust the task count within the configured range (1–3 tasks). Terraform is set to ignore `desired_count` so it doesn't undo scaling decisions on the next `terraform apply`.

---

## Deployment Reliability

The ECS service is configured with a **deployment circuit breaker** and **automatic rollback**. ECS can detect a failed rolling deployment and roll back to the last successfully completed deployment when one is available.

```hcl
deployment_circuit_breaker {
  enable   = true
  rollback = true
}
```

This complements ALB health checks and the pipeline's service-stability wait and `/health` smoke test. **Rollback has not been verified in a live failure test.** Committing Terraform changes does not apply them to AWS.

---

## CI/CD Pipeline

```mermaid
flowchart LR
    A[Push to main<br/>app/** changed] --> B[Build Docker image]
    B --> C[Tag with commit SHA<br/>and latest]
    C --> D[Push to Amazon ECR]
    D --> E[Force new ECS<br/>deployment]
    E --> F[Wait for service<br/>to become stable]
    F --> G{Smoke test<br/>GET /health}
    G -->|200 OK| H[✅ Deploy complete]
    G -->|fails after 20 tries| I[❌ Pipeline fails]
```

The workflow (`.github/workflows/deploy.yml`) triggers on pushes to `main` that change files under `app/` or the workflow itself. README and Terraform-only commits do not trigger this workflow. Images are tagged with the **commit SHA** so every deployment can be traced back to the exact code that produced it.

---

## Tech Stack

| Area | Technology |
|---|---|
| Application | Python 3.11, FastAPI, Uvicorn |
| Containers | Docker, Amazon ECR |
| Compute | Amazon ECS on AWS Fargate |
| Networking | VPC, public and private subnets across 2 AZs, Internet Gateway, NAT Gateway, route tables |
| Load balancing | Application Load Balancer, target group with health checks |
| Scaling | Application Auto Scaling (target tracking on CPU) |
| Observability | Amazon CloudWatch Logs (14-day retention) |
| Infrastructure as Code | Terraform with S3 remote state and DynamoDB state locking |
| CI/CD | GitHub Actions |

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Confirms the service is running |
| `GET` | `/health` | Health check used by the ALB and the pipeline smoke test |
| `GET` | `/version` | Returns the `APP_VERSION` environment variable (defaults to `dev`) |
| `GET` | `/docs` | Interactive Swagger UI |

---

## Project Structure

```
aws-ecs-fargate-fastapi/
├── app/
│   ├── main.py                 # FastAPI application
│   ├── requirements.txt
│   └── Dockerfile
├── infra/envs/dev/
│   ├── backend.tf              # S3 remote state + DynamoDB locking
│   ├── provider.tf             # AWS provider and version pins
│   ├── variables.tf
│   ├── vpc.tf                  # VPC, Internet Gateway, public and private subnets
│   ├── routes.tf               # Public route table
│   ├── nat.tf                  # NAT Gateway and private route table
│   ├── security_groups.tf      # ALB, ECS tasks, and unused RDS security group
│   ├── ecr.tf                  # Container registry
│   ├── ecs.tf                  # ECS cluster
│   ├── ecs_fargate.tf          # ALB, target group, task definition, service, IAM, logs, rollback
│   ├── autoscaling.tf          # Service auto scaling policy
│   └── outputs.tf
└── .github/workflows/
    └── deploy.yml              # Build → push → deploy → smoke test
```

---

## Deploying It Yourself

### Prerequisites

- An AWS account and the AWS CLI configured
- Terraform 1.5 or newer
- Docker
- An S3 bucket and DynamoDB table for Terraform state (the current backend names are configured in `backend.tf`; adapt them for your own account)

### 1. Provision the infrastructure

```bash
cd infra/envs/dev
terraform init
terraform plan
terraform apply
```

Terraform outputs the ALB DNS name, ECR repository URL, cluster name, and service name.

### 2. Push the first image

The service needs an image in ECR before tasks can start. From the repository root, replace `<ecr_repository_url>` with the actual ECR repository URI:

```bash
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin <ecr_repository_url>

docker build -t fastapi-ecs ./app
docker tag fastapi-ecs:latest <ecr_repository_url>:latest
docker push <ecr_repository_url>:latest
```

### 3. Configure the pipeline

Add these **repository secrets** in GitHub (**Settings → Secrets and variables → Actions**):

| Secret | Value |
|---|---|
| `AWS_ACCESS_KEY_ID` | Access key for a deployment IAM user |
| `AWS_SECRET_ACCESS_KEY` | Secret for that key |
| `AWS_REGION` | `us-east-1` |
| `ECR_REPOSITORY` | `ecs-three-tier-fastapi` |
| `ECS_CLUSTER` | `ecs-three-tier-dev-cluster` |
| `ECS_SERVICE` | `ecs-three-tier-fastapi-svc` |

From then on, every push that changes `app/` deploys automatically.

### 4. Test it

```bash
curl http://<alb_dns_name>/health
# {"status":"healthy"}
```

### 5. Clean up

The NAT Gateway and load balancer are billed by the hour, so destroy the stack when you're done. Run this from `infra/envs/dev` and review the resources before confirming:

```bash
terraform destroy
```

---

## What I Learned

- Designing a VPC with **public and private subnets across two Availability Zones** for high availability
- Keeping workloads private while still allowing outbound access through a **NAT Gateway**
- Restricting **inbound traffic** to the ALB and ECS application ports with security groups
- Managing **Terraform state remotely** with S3 and DynamoDB locking so it's safe to run from more than one place
- Building a **deployment pipeline** that verifies the release with a smoke test instead of assuming success
- Configuring **auto scaling** and preventing Terraform from fighting scaling decisions
- Configuring **ECS deployment failure detection and automatic rollback** (not yet failure-tested)

---

## Roadmap

- [ ] Optionally add an Amazon RDS PostgreSQL database to extend the application
- [ ] Switch the pipeline from access keys to **GitHub OIDC** for short-lived AWS credentials
- [ ] Add HTTPS with an ACM certificate and redirect HTTP to HTTPS
- [ ] Add CloudWatch alarms and a dashboard for latency, errors, and task count
- [ ] Split Terraform into reusable modules and add a `prod` environment
- [ ] Evaluate blue/green ECS deployments as a future enhancement

---

## Author

**Paul Momo** · [GitHub](https://github.com/mopaul873)
