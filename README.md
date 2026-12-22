# Assalamu Alaikum, I'm Muhammad Huzaifa Tariq

**Junior DevOps | Linux, Bash, AWS, Docker, Jenkins CI/CD, GitHub Actions | Karachi**

Four years running live technical operations at Al Nafi, an online IT and cloud college: an AWS SES email platform with 1M+ subscribers, 1,700+ live sessions (1,800+ hours) and 248 online exams. Now moving into DevOps, learning in public with working, tested labs. BS Cyber Security, final 2 courses.

## What I've learned

| Topic | What I can do | Proof |
|---|---|---|
| Foundations | Servers and operating systems, networking (IP, CIDR, DNS, ports), cloud models, virtualization, encryption, SDLC | [00-foundations](https://github.com/huzaifatariq-sahibops/devops-learning-labs/tree/main/00-foundations) |
| Git and GitHub | Branches, merges, remotes, pull requests | All repositories here |
| Linux administration | Users, groups, permissions, archives and restores, links, services, EBS volumes and fstab, networking and UFW | [01-linux-administration](https://github.com/huzaifatariq-sahibops/devops-learning-labs/tree/main/01-linux-administration), [linux-systems-labs](https://github.com/huzaifatariq-sahibops/linux-systems-labs) |
| Text processing and logs | grep, awk, sed, cut, find, locate on real log formats | [log-report.sh](https://github.com/huzaifatariq-sahibops/devops-learning-labs/blob/main/01-linux-administration/scripts/log-report.sh) |
| Bash automation | Functions, error handling, cron jobs with retention, service and website checks | [02-bash-automation](https://github.com/huzaifatariq-sahibops/devops-learning-labs/tree/main/02-bash-automation), [CronJobs_BashScripts](https://github.com/huzaifatariq-sahibops/CronJobs_BashScripts) |
| AWS | IAM least privilege, EC2, EBS, S3 static hosting, AWS CLI provisioning, EventBridge | [03-aws](https://github.com/huzaifatariq-sahibops/devops-learning-labs/tree/main/03-aws), [AWS-IaC-BashScripts](https://github.com/huzaifatariq-sahibops/AWS-IaC-BashScripts) |
| Docker | Multi-stage and hardened images, volumes, networks, Compose, Docker Hub / GHCR / ECR, ECS Fargate | [04-docker](https://github.com/huzaifatariq-sahibops/devops-learning-labs/tree/main/04-docker), [ops-evidence-stack](https://github.com/huzaifatariq-sahibops/ops-evidence-stack) |
| CI/CD | Jenkins declarative and multibranch pipelines, agents, shared libraries; GitHub Actions test pipelines | [05-jenkins-cicd](https://github.com/huzaifatariq-sahibops/devops-learning-labs/tree/main/05-jenkins-cicd) |
| AWS networking | VPC, public and private subnets, NAT, bastion, load balancer, auto scaling, VPC peering | [06-aws-networking](https://github.com/huzaifatariq-sahibops/devops-learning-labs/tree/main/06-aws-networking) |
| Learning now | Ansible | |
| Next | Kubernetes, Terraform, monitoring (Prometheus, Grafana), Azure | |

## Projects

### [DevOps Learning Labs](https://github.com/huzaifatariq-sahibops/devops-learning-labs)
Everything above in one repository, one folder per topic. GitHub Actions runs ShellCheck and hadolint on every file, runs the Linux scripts on a fresh Ubuntu runner, builds every image and starts a three-tier Docker Compose stack (Nginx, Node.js API, MongoDB) on each push.

### [Ops Evidence Stack](https://github.com/huzaifatariq-sahibops/ops-evidence-stack)
A Python and SQLite app behind Nginx on Docker Compose: non-root, read-only container with all capabilities dropped, health checks, a GitHub Actions smoke test, and an outage test that found and fixed two real faults (the app ignored SIGTERM; Nginx waited too long for a dead upstream). Documented as a runbook.

### Also
- [OverTheWire Bandit Labs](https://github.com/huzaifatariq-sahibops/over-the-wire-bandit-labs): Linux command line and security puzzles
- [Bash Scripting Exercises](https://github.com/huzaifatariq-sahibops/Bash-Scripting): shell fundamentals and automation

## At work (Al Nafi, 2022 to now)
- Run the in-house email platform on AWS SES: 1,600+ campaigns, 11M+ emails, 373 lists, 32 automated journeys; tested platform releases on staging and reported bugs to DevOps with evidence
- 1,700+ live sessions and 248 online exams on Zoom, Restream and YouTube: access control, streaming setup, live troubleshooting
- Run a self-hosted AI agent on an Ubuntu server over Tailscale

## How I work
- Public claims link to something that runs.
- No secrets, account IDs, private data or copied training material in Git.
- Lab results are labs, not production experience.

## Connect
- [LinkedIn](https://www.linkedin.com/in/m-huzaifa-tariq/) · [Portfolio](https://huzaifatariq-sahibops.github.io)
