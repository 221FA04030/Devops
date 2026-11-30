# Shell scripts

Bash scripts written while practising Linux and AWS automation.

| Script | What it does |
|---|---|
| `aws_resource_tracker.sh` | Lists S3 buckets, EC2 instances, Lambda functions and IAM users with the AWS CLI, then prints just the EC2 instance IDs with `jq`. The comments show how to run it on a schedule with `cron` and append the output to a log |
| `node_health.sh` | Prints disk usage (`df -h`), memory (`free`) and a one-off `top` snapshot. Uses `set -e`, `set -o pipefail` and `set -x` |
| `shell_script_program.sh` | Prints 1–100 divisible by 3 or 5 but not by 15 |
| `prime_numbers.sh` | Prints the prime numbers up to 100 |
| `even_numbers.sh`, `odd_numbers.sh` | Loop and condition exercises |
| `shellscript_interview_questions.sh` | Practice answers to common shell-scripting interview questions |

## Usage

```bash
chmod +x *.sh
./node_health.sh
./aws_resource_tracker.sh      # needs the AWS CLI configured, and jq installed
```

All scripts pass `bash -n` (syntax check). `aws_resource_tracker.sh` only reads resources; it doesn't change anything in the account.
