# Day 81 — Introduction to Amazon EKS with Terraform

**Date:** 2026-12-29  
**Goal:** Provision a production-grade EKS cluster using the AI-BankApp's Terraform configuration and understand EKS architecture.

---

## 1. EKS Architecture Overview

**What "managed Kubernetes" means:**
- AWS manages the **control plane** (API server, etcd, scheduler, controller manager)
- You manage the **data plane** (worker nodes where your pods run)
- AWS handles control plane upgrades, patching, and high availability across multiple AZs

**EKS components:**
- **EKS Control Plane** -- managed by AWS, runs in AWS-owned VPC, accessible via API endpoint
- **Node Groups** -- EC2 instances that run your pods
  - **Managed Node Groups** -- AWS handles provisioning, scaling, and updates
  - **Self-Managed Nodes** -- you manage the EC2 instances yourself
  - **Fargate Profiles** -- serverless, no nodes to manage at all
- **VPC and Networking** -- EKS runs inside your VPC with subnets across AZs
  - Public subnets (for load balancers, tagged `kubernetes.io/role/elb`)
  - Private subnets (for worker nodes, tagged `kubernetes.io/role/internal-elb`)
  - Intra subnets (for EKS control plane ENIs)
- **IAM Integration** -- EKS uses IAM roles for cluster access and pod-level permissions (IRSA)

**EKS add-ons the AI-BankApp uses** (from `terraform/eks.tf`):
- `coredns` -- DNS resolution inside the cluster
- `kube-proxy` -- network routing for services
- `vpc-cni` -- AWS VPC CNI plugin, assigns VPC IPs to pods
- `eks-pod-identity-agent` -- enables pod-level IAM roles
- `aws-ebs-csi-driver` -- allows pods to use EBS volumes (needed for MySQL and Ollama storage)
- `metrics-server` -- enables `kubectl top` and HPA

---

## 2. AI-BankApp Terraform Configuration

Studied the `terraform/` directory on branch `feat/gitops`:

**`variables.tf` and `terraform.tfvars`:**
```hcl
# The defaults:
aws_region         = "us-west-2"
cluster_name       = "bankapp-eks"
cluster_version    = "1.35"
node_instance_type = "t3.medium"
node_desired_count = 3
node_max_count     = 5
```

**`vpc.tf`** -- Networking foundation:
- Uses the `terraform-aws-modules/vpc/aws` module
- 3 Availability Zones with:
  - **Public subnets** (10.0.1-3.0/24) -- for load balancers, tagged `kubernetes.io/role/elb`
  - **Private subnets** (10.0.4-6.0/24) -- for worker nodes, tagged `kubernetes.io/role/internal-elb`
  - **Intra subnets** (10.0.7-9.0/24) -- for EKS control plane ENIs
- NAT Gateway enabled for outbound internet from private subnets

**`eks.tf`** -- The cluster itself:
- Uses the `terraform-aws-modules/eks/aws` module (version ~> 21.0)
- AL2023 AMI for nodes (Amazon Linux 2023)
- 3x `t3.medium` instances (min 3, max 5)
- All 6 EKS add-ons installed as cluster add-ons
- IRSA configured for the EBS CSI driver
- Public + private API endpoint access

**`argocd.tf`** -- ArgoCD via Helm:
- Installs ArgoCD using the `argo-cd` Helm chart
- Exposed as a LoadBalancer service
- Depends on the EKS module (created after the cluster is ready)

**`outputs.tf`** -- Helper commands:
- Outputs the `aws eks update-kubeconfig` command
- Outputs the ArgoCD initial password retrieval command

**Documentation:** Draw the architecture: VPC -> Subnets -> EKS Control Plane -> Node Group -> Pods

---

## 3. Provisioning the EKS Cluster

**Required tools:**
- `terraform --version` >= 1.0
- `aws --version` (AWS CLI v2)
- `kubectl version --client`
- `helm version`

**Configure AWS credentials:**
```bash
aws configure
# Enter: Access Key ID, Secret Access Key, Region (us-west-2), Output (json)
# Verify
aws sts get-caller-identity
```

**Initialize and apply:**
```bash
cd terraform
terraform init
terraform plan
```

Review the plan carefully. It will create:
- 1 VPC with 9 subnets, NAT gateway, internet gateway
- 1 EKS cluster with control plane
- 1 managed node group (3x t3.medium)
- 6 EKS add-ons
- IAM roles and policies for the cluster, nodes, and EBS CSI driver
- ArgoCD Helm release

```bash
terraform apply
```

This takes 15-20 minutes. The control plane provisioning is the longest step.

After completion, note the outputs:
```bash
terraform output
```

---

## 4. Connecting to Your Cluster

Update kubeconfig using the Terraform output:
```bash
aws eks update-kubeconfig --name bankapp-eks --region us-west-2
```

Verify the connection:
```bash
# Check context
kubectl config current-context

# Cluster info
kubectl cluster-info

# List nodes
kubectl get nodes -o wide
```

You should see 3 nodes with status `Ready`, instance type `t3.medium`, spread across 3 AZs.

Explore the cluster:
```bash
# System pods
kubectl get pods -n kube-system

# All the add-ons are running
kubectl get daemonsets -n kube-system

# EBS CSI driver
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver

# Metrics server (enables kubectl top and HPA)
kubectl top nodes
```

Check ArgoCD is running:
```bash
kubectl get pods -n argocd
kubectl get svc -n argocd
```

Get the ArgoCD admin password:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

Get the ArgoCD LoadBalancer URL:
```bash
kubectl get svc -n argocd argocd-server -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Open the URL in your browser and log in with `admin` and the password from above. You will use ArgoCD on Days 84-86.

---

## 5. Deploying the AI-BankApp Manually (Before ArgoCD)

Before setting up GitOps, deploy the app manually to validate the cluster works.

Apply the raw manifests from the `k8s/` directory:
```bash
cd ../  # Back to the repo root

kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/pv.yml
kubectl apply -f k8s/pvc.yml
kubectl apply -f k8s/configmap.yml
kubectl apply -f k8s/secrets.yml
kubectl apply -f k8s/mysql-deployment.yml
kubectl apply -f k8s/service.yml
kubectl apply -f k8s/ollama-deployment.yml
kubectl apply -f k8s/bankapp-deployment.yml
kubectl apply -f k8s/hpa.yml
```

Watch the pods come up:
```bash
kubectl get pods -n bankapp -w
```

The startup order is:
1. MySQL starts and becomes healthy (15-30 seconds)
2. Ollama starts and pulls the TinyLlama model (2-5 minutes)
3. BankApp init containers wait for both, then the app starts (30-60 seconds after dependencies)

Check PVCs are bound to EBS volumes:
```bash
kubectl get pvc -n bankapp
kubectl get pv
```

You should see 5Gi and 10Gi EBS volumes in the correct AZs.

Once all pods are running, access the app:
```bash
kubectl port-forward svc/bankapp-service -n bankapp 8080:8080
```

Open `http://localhost:8080` -- you should see the AI-BankApp login page. Register an account, log in, and try the AI chatbot.

**Verify the HPA:**
```bash
kubectl get hpa -n bankapp
```

---

## 6. EKS Costs and Clean Up Strategy

EKS is not free. The AI-BankApp cluster costs:

| Component | Cost (approximate) |
|-----------|-------------------|
| EKS Control Plane | $0.10/hr (~$73/month) |
| t3.medium nodes (3x) | ~$0.042/hr each (~$91/month total) |
| NAT Gateway | ~$0.045/hr + data transfer (~$33/month) |
| EBS volumes (15Gi total) | ~$1.50/month |
| LoadBalancer (ArgoCD) | ~$0.025/hr (~$18/month) |
| **Total for this lab** | **~$220/month (~$7/day)** |

**Important:** Do NOT leave the cluster running when you are not using it.

Delete the BankApp workload (keep the cluster for Days 82-83):
```bash
kubectl delete -f k8s/hpa.yml
kubectl delete -f k8s/bankapp-deployment.yml
kubectl delete -f k8s/ollama-deployment.yml
kubectl delete -f k8s/mysql-deployment.yml
kubectl delete -f k8s/service.yml
kubectl delete -f k8s/secrets.yml
kubectl delete -f k8s/configmap.yml
kubectl delete -f k8s/pvc.yml
kubectl delete -f k8s/pv.yml
kubectl delete -f k8s/namespace.yml
```

To destroy everything (do this at the end of Day 83 or if taking a break):
```bash
cd terraform
terraform destroy
```

**Documentation:** What are the cost components of the AI-BankApp EKS setup? Why is the NAT Gateway surprisingly expensive?

---

## 7. Hints

- `terraform apply` for EKS takes 15-20 minutes -- the control plane provisioning is the longest step
- If Terraform fails midway, run `terraform apply` again -- it is idempotent and will resume from where it stopped
- The VPC CNI plugin gives each pod its own VPC IP -- pods are directly routable within the VPC
- `t3.medium` (2 vCPU, 4 GB RAM) can run approximately 17 pods per node (limited by ENI/IP allocation)
- The AI-BankApp's Ollama pod needs 2-2.5Gi RAM -- make sure your nodes have enough capacity
- If `kubectl` cannot connect after `terraform apply`, run the `aws eks update-kubeconfig` command from the Terraform output
- ArgoCD is installed by Terraform but the Application manifest is not applied yet -- that comes on Day 84
- Reference: https://github.com/TrainWithShubham/AI-BankApp-DevOps (branch: `feat/gitops`) -- `terraform/` directory

---

## 8. Submission

1. Add `day-81-eks-intro.md` to `2026/day-81/`
2. Commit and push to your fork

---

## 9. Learn in Public

Share on LinkedIn: "Provisioned a production-grade EKS cluster using the AI-BankApp's Terraform configs today -- VPC with 9 subnets across 3 AZs, managed node group, 6 EKS add-ons including EBS CSI driver and metrics server, plus ArgoCD pre-installed via Helm. Deployed the AI-BankApp with MySQL and Ollama AI chatbot on EKS. Infrastructure as Code from day one."

`#90DaysOfDevOps` `#DevOpsKaJosh` `#TrainWithShubham`

Happy Learning!

**TrainWithShubham**