# DevOps practice

Hands-on work from my DevOps learning: Terraform on AWS, Kubernetes and Helm for a MERN app, and shell scripting. Each folder is a separate exercise.

## What's here

| Folder | What it is |
|---|---|
| [`terraform-bookstore/`](terraform-bookstore) | Terraform modules for a three-tier AWS setup: VPC, public and private subnets, internet and NAT gateways, route tables, security groups, a bastion host, an Application Load Balancer, EC2 instances bootstrapped with user data, and an RDS database. |
| [`Terraform/`](Terraform) | Smaller Terraform exercises: EC2 basics, a VPC with subnets/route tables/security group, S3 remote state with DynamoDB locking, modules, and notes on providers, variables, tfvars and built-in functions. Notes follow the [terraform-zero-to-hero](https://github.com/iam-veeramalla/terraform-zero-to-hero) course. |
| [`mern-stack-example/`](mern-stack-example) | MongoDB's [MERN stack example](https://github.com/mongodb-developer/mern-stack-example) (app code by MongoDB), which I containerised and deployed: Dockerfiles, Docker Compose, Kubernetes manifests (Deployments, Services, Ingress, HPA, RBAC, Jobs/CronJobs, StatefulSets with persistent volumes, DaemonSet) and a Helm chart. |
| [`mern-workshop/`](mern-workshop) | A MERN to-do app deployed to Kubernetes with MongoDB replicas and per-service Helm charts, from a public workshop I followed. |
| [`shell-scripts/`](shell-scripts) | Bash scripts, including `aws_resource_tracker.sh` (reports AWS resource usage with the AWS CLI) and `node_health.sh`. |

## Tools used
Terraform · AWS (VPC, EC2, ALB, RDS, S3, DynamoDB) · Docker · Docker Compose · Kubernetes · Helm · GitHub Actions · Bash

## Notes
- No secrets are stored in this repository; AWS credentials come from the local AWS CLI profile.
- Terraform here creates billable AWS resources. Run `terraform destroy` when you're done.
