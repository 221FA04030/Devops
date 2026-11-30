# Terraform on AWS

Exercises from learning Terraform with AWS in the `ap-south-1` (Mumbai) region. Each project is a separate root module.

| Project | What it builds | Concepts |
|---|---|---|
| [`project-2/`](project-2/) | One EC2 instance with a public IP | Provider config, input variables with defaults, outputs |
| [`project-03/`](project-03/) | EC2 instance, S3 bucket and DynamoDB table; state stored remotely | **Remote state** in S3 with **DynamoDB state locking** |
| [`project-04/`](project-04/) | VPC, public subnet, internet gateway, route table, security group (SSH + HTTP), key pair and EC2; copies a Flask app to the instance and starts it | Networking from scratch, `file` and `remote-exec` **provisioners**, SSH connection |
| [`Terraform_intro/`](Terraform_intro/) | Reading notes | Course notes (see Credits) |

## Usage

Prerequisites: Terraform 1.x, an AWS account, and credentials configured locally (`aws configure`).

```bash
cd project-2
terraform init
terraform plan
terraform apply
terraform destroy    # always clean up: these resources are billable
```

Notes per project:
- **project-03** has a chicken-and-egg step. The S3 bucket and DynamoDB table that hold the state are created by the same configuration, so run it once without `backend.tf` (local state), then add the backend and run `terraform init -migrate-state`. S3 bucket names are global, so change `chiru-xyz` to a unique name.
- **project-04** reads `~/.ssh/id_rsa.pub` and `~/.ssh/id_rsa`, so create a key pair first (`ssh-keygen -t rsa`). The AMI ID is an Ubuntu image in `ap-south-1`.

## Validation

`terraform fmt -check` and `terraform validate` pass for `project-2`, `project-03` and `project-04` (checked 2026-11-30).

## What I'd improve

- **project-04 opens SSH (port 22) to `0.0.0.0/0`.** That's fine for a short-lived lab, but it should be restricted to my own IP, or replaced with AWS Systems Manager Session Manager.
- Look up the AMI with a `data "aws_ami"` block instead of hard-coding an ID that only exists in one region.
- Use `user_data` instead of provisioners (HashiCorp recommends provisioners only as a last resort), and add tags to every resource.

## Credits

`Terraform_intro/` and `project-04/app.py` come from the [Terraform Zero to Hero](https://github.com/iam-veeramalla/terraform-zero-to-hero) course. `Terraform_intro/06-variables-implementation.tf` is a course snippet with Markdown inside it, so `terraform validate` won't accept it. It's kept as a note, not a runnable module.
