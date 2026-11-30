# DevOps Learning Lab

My hands-on DevOps practice: provisioning AWS with Terraform, containerising a MERN app with Docker, running it on Kubernetes with plain manifests and a Helm chart, and Bash scripting for Linux and AWS.

This is a **learning repository**. Each folder is an exercise I worked through myself, and folders that include course material say where it came from.

## What's inside

| Folder | Topic | Highlights |
|---|---|---|
| [`mern-stack-example/`](mern-stack-example/DEVOPS.md) | Docker, Kubernetes, Helm | Dockerfiles and Compose for a MERN app; Deployments with probes and resource limits, HPA, NGINX Ingress, namespaces, RBAC, Jobs/CronJobs, a DaemonSet, StatefulSets and volumes; a Helm chart for the app |
| [`Terraform/`](Terraform/README.md) | Terraform on AWS | EC2 with variables and outputs; S3 remote state with DynamoDB locking; a VPC with subnet, internet gateway, route table and security group that deploys a Flask app via provisioners |
| [`shell-scripts/`](shell-scripts/README.md) | Bash | AWS resource report with the AWS CLI and `jq`, node health check, scripting exercises |

## Tools used

`Terraform` · `AWS (EC2, VPC, S3, DynamoDB)` · `Docker` · `Docker Compose` · `Kubernetes (Minikube)` · `Helm` · `NGINX Ingress` · `Bash` · `AWS CLI` · `jq`

## Running the examples

Each folder's README lists its prerequisites and commands. In short:

```bash
# Terraform (needs AWS credentials configured locally)
cd Terraform/project-2 && terraform init && terraform plan

# MERN app with Docker Compose
cd mern-stack-example/mern && docker compose -f Docker-compose.yaml up --build

# Kubernetes on Minikube
cd mern-stack-example/mern && kubectl apply -f k8s/
```

> The Terraform projects create real, billable AWS resources. Run `terraform destroy` when you're done.

## Status

| Folder | Checked on 2026-11-30 |
|---|---|
| `Terraform/project-2`, `project-03`, `project-04` | `terraform fmt` and `terraform validate` pass |
| `mern-stack-example/mern/mern-chart` | `helm lint` passes and `helm template` renders |
| `shell-scripts/*.sh` | `bash -n` syntax check passes |

## Credits

- `mern-stack-example/` starts from MongoDB's [mern-stack-example](https://github.com/mongodb-developer/mern-stack-example) (Apache-2.0; see its [LICENSE](mern-stack-example/LICENSE)). The application code is theirs; the Docker, Kubernetes and Helm files are mine.
- `Terraform/Terraform_intro/` holds notes copied from the [Terraform Zero to Hero](https://github.com/iam-veeramalla/terraform-zero-to-hero) course, and `Terraform/project-04/app.py` comes from the same course.
