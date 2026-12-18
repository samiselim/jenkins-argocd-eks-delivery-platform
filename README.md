# Jenkins + Argo CD Delivery Platform on AWS EKS

**A complete path from `git push` to a running app on Kubernetes: infrastructure as code, automatically configured CI servers, image security scanning, and GitOps deployment.**

[![CI](https://github.com/samiselim/jenkins-argocd-eks-delivery-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/samiselim/jenkins-argocd-eks-delivery-platform/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

```mermaid
flowchart LR
    dev([Developer]) -->|git push| gh[(GitHub repo)]

    subgraph TF["Terraform (infra/)"]
        direction TB
        vpc[VPC + Security Groups]
        eks[EKS cluster<br/>managed node group]
        ecr[(ECR x2<br/>backend / frontend)]
        jen[EC2: Jenkins]
        s3[(S3: scan reports)]
        bk[AWS Backup<br/>daily plan for Jenkins]
    end

    ans[Ansible roles] -->|install| jen
    ans -->|CloudWatch agent| eks

    gh --> jen
    jen -->|docker build| img[Images]
    img -->|Trivy scan| s3
    img -->|push| ecr
    jen -->|"bump image tag in k8s/*.yaml<br/>+ git push"| gh
    gh -->|watched by| argo[Argo CD]
    argo -->|sync| eks
    ecr -->|pull| eks
```

![Validation demo](docs/demo.gif)

📹 **[Full walkthrough video](https://drive.google.com/file/d/1RnfyXX13mafBBrro0Eu8afFllFbsMAer/view?usp=sharing)** · 🗺️ [Animated architecture](Project-Arch.gif)

<!-- TODO(sami): record docs/pipeline.gif, see the checklist in the portfolio notes -->

## Problem

Shipping a containerised app by hand means someone builds images on a laptop, pushes them, edits manifests and runs `kubectl apply`. That's slow, unrepeatable, and nobody checks the images for vulnerabilities. This project automates that path end-to-end on AWS.

## Architecture

| Layer | What's in this repo |
|---|---|
| **Infrastructure** ([`infra/`](infra)) | Terraform modules for VPC, security groups, EKS (cluster + managed node group + add-ons), two ECR repositories, an EC2 Jenkins server, an S3 bucket for scan reports, and an AWS Backup plan (daily) for the Jenkins instance. Terraform also writes the Ansible inventory from the created instance IPs. |
| **Configuration** ([`ansible/`](ansible)) | Roles that install Jenkins, Nexus, SonarQube and the CloudWatch agent (`ansible_run.sh` runs them). |
| **CI** ([`Jenkinsfile`](Jenkinsfile)) | Logs in to ECR → builds backend + frontend images → **Trivy** scan (report uploaded to S3) → pushes to ECR → rewrites the image tag in `k8s/*.yaml` and pushes the commit. |
| **CD** ([`k8s/`](k8s)) | Manifests for the backend and frontend Deployments, a MongoDB StatefulSet with headless Service, and a LoadBalancer Service for the frontend. **Argo CD** watches this folder and syncs the cluster to it. |
| **App** | Node.js/Express + Mongoose to-do API ([`backend/`](backend)) and a React UI ([`frontend/`](frontend)). |

## Tech stack

Terraform · AWS (VPC, EKS, ECR, EC2, S3, AWS Backup, CloudWatch) · Ansible · Jenkins · Trivy · Docker · Kubernetes · Argo CD · Node.js / Express · MongoDB · React · Nginx

## How it works

1. `terraform apply` in `infra/` creates the network, EKS, ECR, the Jenkins host, the S3 bucket and the backup plan.
2. Ansible installs Jenkins (and the CloudWatch agent on the EKS nodes) using the generated inventory.
3. On each Jenkins build, the images are tagged with the build number, scanned with Trivy, and pushed to ECR.
4. Jenkins commits the new image tags into `k8s/`. Argo CD sees the change and rolls out the new version to EKS. Nobody runs `kubectl` by hand.

## Quickstart

**Validate everything locally (no AWS account needed, verified):**

```bash
git clone https://github.com/samiselim/jenkins-argocd-eks-delivery-platform && cd jenkins-argocd-eks-delivery-platform
terraform -chdir=infra init -backend=false && terraform -chdir=infra validate
(cd ansible && ansible-playbook -i inventory --syntax-check install_jenkins.yaml install_nexus.yaml install_sonarqube.yaml install_cloud_watch_agent.yaml)
kubeconform -summary -strict k8s/
```

**Deploy to AWS** (untested in this refresh, because it needs your own account):

1. `cd infra && terraform init && terraform apply` (review `terraform.tfvars` first).
2. `cd ansible && ./ansible_run.sh`
3. In Jenkins, add the credentials `aws_access_key`, `aws_secret_key` and `github_tocken`, set `AWS_ACCOUNT_ID` in the `Jenkinsfile`, and create a pipeline job from this repo.
4. Install Argo CD on the cluster and create an Application that points at the `k8s/` folder of this repo.
5. Set real values in `k8s/secret.yaml` (it's a template).

<!-- TODO(sami): the frontend/ folder has no package.json, so the React image can't be built from this repo as-is. Add it back from your original project. -->
<!-- TODO(sami): add the Argo CD Application manifest you used (repo URL, path k8s/, sync policy) so step 4 is reproducible. -->

## Engineering decisions

- **GitOps instead of `kubectl apply` from CI:** Jenkins never gets cluster credentials. It only commits to Git, and Argo CD pulls. The repo is the source of truth and rollbacks are a `git revert`.
- **Scan before push:** Trivy runs on every image before it reaches ECR, and the reports are archived in S3 for audit.
- **Build-number image tags:** every deployment is traceable to a Jenkins build. `latest` is never used.
- **Ansible roles per tool:** Jenkins, Nexus, SonarQube and CloudWatch are separate, reusable roles rather than one long user-data script.
- **Backups for the CI server:** Jenkins state (jobs, credentials) is covered by a daily AWS Backup plan.

## What I'd improve next

- Replace the static AWS keys in Jenkins with an IAM instance role, and fail the build on HIGH/CRITICAL Trivy findings instead of only reporting them.
- Use External Secrets / Sealed Secrets instead of a plain Kubernetes `Secret`, and read the Mongo connection string from env instead of hardcoding it in `backend/server.js`.
- Have Terraform also create the Nexus and SonarQube hosts and write the full inventory straight to `ansible/inventory` (today it writes only `jenkins` + `eks_nodes` to `Ansible_cfg/inventory`).
- Remote Terraform state with locking, and a Helm chart instead of raw manifests.

---

<sub>Originally built as my final project for the NTI DevOps track.</sub>

## License

[MIT](LICENSE)
