# 🏗️ Production EKS Platform

> Enterprise-grade AWS EKS infrastructure with security-first architecture, automated deployments, and cost optimization.

![Terraform](https://img.shields.io/badge/Terraform-1.6+-623CE4?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EKS-FF9900?logo=amazon-aws&logoColor=white)
![Security](https://img.shields.io/badge/Security-tfsec%20%7C%20Checkov-4B32C3)
![License](https://img.shields.io/badge/License-MIT-green)

## 🎯 Overview

Production-ready Kubernetes platform on AWS demonstrating **Staff-level DevSecOps practices**:

- ✅ **Zero Static Credentials** - IRSA (IAM Roles for Service Accounts) everywhere
- ✅ **Security Scanning** - tfsec, Checkov, and Infracost in CI/CD
- ✅ **Cost Optimized** - Spot instances, auto-scaling, FinOps best practices
- ✅ **Multi-Environment** - Dev, Staging, Production with proper isolation
- ✅ **Automated CI/CD** - GitHub Actions with drift detection
- ✅ **Audit Ready** - CloudTrail, GuardDuty, Security Hub integration

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      AWS Account                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │  VPC (10.0.0.0/16)                               │  │
│  │  ├─ Public Subnets (3 AZs)                       │  │
│  │  ├─ Private Subnets (3 AZs)                      │  │
│  │  ├─ NAT Gateways                                 │  │
│  │  └─ VPC Flow Logs → CloudWatch                   │  │
│  └──────────────────────────────────────────────────┘  │
│                          │                              │
│                          ▼                              │
│  ┌──────────────────────────────────────────────────┐  │
│  │  EKS Cluster (1.28)                              │  │
│  │  ├─ Managed Node Groups (Spot + On-Demand)      │  │
│  │  ├─ IRSA (OIDC Provider)                        │  │
│  │  ├─ EBS CSI Driver                              │  │
│  │  ├─ CoreDNS                                     │  │
│  │  └─ Cluster Logging → CloudWatch               │  │
│  └──────────────────────────────────────────────────┘  │
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │  Supporting Services                             │  │
│  │  ├─ ECR (Image Scanning Enabled)                │  │
│  │  ├─ Secrets Manager (Auto-rotation)             │  │
│  │  ├─ KMS (Encryption Keys)                       │  │
│  │  ├─ CloudTrail (Audit Logs)                     │  │
│  │  └─ GuardDuty (Threat Detection)                │  │
│  └──────────────────────────────────────────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## 🚀 Quick Start

### Prerequisites
- AWS CLI configured with appropriate credentials
- Terraform >= 1.6.0
- kubectl >= 1.28.0
- GitHub CLI (for CI/CD setup)

### Bootstrap Terraform State Backend
```bash
./scripts/bootstrap.sh
```

### Deploy Infrastructure
```bash
cd terraform/environments/dev
terraform init
terraform plan
terraform apply
```

### Access EKS Cluster
```bash
aws eks update-kubeconfig --name production-eks-dev --region us-east-1
kubectl get nodes
```

## 📁 Repository Structure

```
.
├── .github/
│   └── workflows/
│       └── terraform.yml          # CI/CD pipeline
├── terraform/
│   ├── modules/
│   │   ├── vpc/                   # VPC with 3 AZs
│   │   ├── eks/                   # EKS cluster + IRSA
│   │   ├── ecr/                   # Container registries
│   │   ├── secrets/               # Secrets Manager
│   │   ├── security/              # GuardDuty, CloudTrail
│   │   └── observability/         # CloudWatch, dashboards
│   └── environments/
│       ├── dev/                   # Development
│       ├── staging/               # Pre-production
│       └── production/            # Production
├── docs/
│   ├── adrs/                      # Architecture Decision Records
│   ├── diagrams/                  # Architecture diagrams
│   └── runbooks/                  # Operational procedures
└── scripts/
    ├── bootstrap.sh               # Initial setup
    └── cleanup.sh                 # Resource cleanup
```

## 🔐 Security Features

### Infrastructure Security
- **Encryption at Rest**: All EBS volumes encrypted with KMS
- **Encryption in Transit**: TLS everywhere
- **Network Isolation**: Private subnets, security groups, NACLs
- **Secrets Management**: AWS Secrets Manager with auto-rotation
- **Audit Logging**: CloudTrail for all API calls
- **Threat Detection**: GuardDuty enabled

### CI/CD Security
- **OIDC Authentication**: No static AWS credentials in GitHub
- **tfsec Scanning**: Detect security misconfigurations
- **Checkov Policies**: Policy-as-code enforcement
- **Drift Detection**: Automatic detection of manual changes
- **Cost Analysis**: Infracost integration

## 💰 Cost Optimization

| Resource | Strategy | Monthly Savings |
|----------|----------|-----------------|
| EKS Worker Nodes | Spot instances (70% discount) | ~$120 |
| NAT Gateway | Single NAT for dev | ~$45 |
| EBS Volumes | gp3 instead of gp2 | ~$8 |
| **Total Dev Environment** | | **~$50/month** |

### Cost Monitoring
```bash
# View current costs
terraform cost

# Get detailed breakdown
infracost breakdown --path .
```

## 📊 CI/CD Pipeline

```mermaid
graph LR
    A[Push to GitHub] --> B[Terraform Validate]
    B --> C[Security Scan]
    C --> D[Terraform Plan]
    D --> E[Cost Estimate]
    E --> F{PR or Main?}
    F -->|PR| G[Comment Plan]
    F -->|Main| H[Terraform Apply]
    H --> I[Update Cluster]
```

### Pipeline Features
- ✅ Automated validation and linting
- ✅ Security scanning (tfsec, Checkov)
- ✅ Cost estimation (Infracost)
- ✅ Plan review in PR comments
- ✅ Automated apply on merge to main
- ✅ Slack notifications

## 📚 Documentation

### Architecture Decision Records
- [ADR-001: Why EKS over ECS](docs/adrs/ADR-001-eks-vs-ecs.md)
- [ADR-002: IRSA Implementation Strategy](docs/adrs/ADR-002-irsa-implementation.md)
- [ADR-003: Network Topology Design](docs/adrs/ADR-003-network-topology.md)
- [ADR-004: Multi-AZ Deployment](docs/adrs/ADR-004-multi-az.md)
- [ADR-005: Spot Instance Strategy](docs/adrs/ADR-005-spot-instances.md)

### Runbooks
- [Disaster Recovery Procedure](docs/runbooks/disaster-recovery.md)
- [Cluster Upgrade Process](docs/runbooks/cluster-upgrade.md)
- [Node Group Scaling](docs/runbooks/node-scaling.md)
- [Incident Response](docs/runbooks/incident-response.md)

## 🎯 Metrics & Monitoring

### Infrastructure SLOs
- **Cluster Availability**: 99.9% (43 min downtime/month)
- **API Server Latency**: P95 < 100ms
- **Node Readiness**: > 95% healthy at all times

### Dashboards
- CloudWatch Dashboard: Infrastructure metrics
- Cost Dashboard: FinOps tracking
- Security Dashboard: GuardDuty findings

## 🔄 IRSA (IAM Roles for Service Accounts)

All Kubernetes workloads use IRSA - **zero static credentials**.

Example:
```hcl
# Terraform creates IAM role
resource "aws_iam_role" "backend_irsa" {
  name = "backend-service-role"
  
  assume_role_policy = jsonencode({
    Statement = [{
      Effect = "Allow"
      Principal = {
        Federated = aws_iam_openid_connect_provider.eks.arn
      }
      Action = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "${local.oidc_provider}:sub": "system:serviceaccount:production:backend"
        }
      }
    }]
  })
}
```

```yaml
# Kubernetes ServiceAccount references role
apiVersion: v1
kind: ServiceAccount
metadata:
  name: backend
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT:role/backend-service-role
```

## 🧪 Testing

```bash
# Validate Terraform
terraform validate

# Security scan
tfsec .

# Policy check
checkov -d .

# Cost estimate
infracost breakdown --path .

# Integration test
./scripts/test-cluster.sh
```

## 🚨 Troubleshooting

### Common Issues

**Issue**: `Error: creating EKS Cluster: UnsupportedAvailabilityZoneException`
```bash
# Solution: Check available AZs
aws ec2 describe-availability-zones --region us-east-1
```

**Issue**: `Error: OIDC provider already exists`
```bash
# Solution: Import existing provider
terraform import aws_iam_openid_connect_provider.eks arn:aws:iam::ACCOUNT:oidc-provider/...
```

## 📈 Roadmap

- [x] Core EKS infrastructure
- [x] IRSA implementation
- [x] Security scanning in CI/CD
- [ ] Multi-region deployment
- [ ] Service mesh integration (Linkerd)
- [ ] Advanced observability (Prometheus, Grafana)

## 🤝 Contributing

This is a portfolio project, but suggestions welcome via issues!

## 📄 License

MIT License - see [LICENSE](LICENSE)

## 👤 Author

**Chetan Patil**
- Role: Senior DevSecOps Engineer @ 63moons Technologies
- Portfolio: [chetanpatil.dev](https://chetanpatil.dev)
- LinkedIn: [/in/chetan-patil](https://linkedin.com/in/chetan-patil)
- GitHub: [@chetanpatil](https://github.com/chetanpatil)

---

**⭐ Star this repo if you find it useful for learning DevSecOps patterns!**
