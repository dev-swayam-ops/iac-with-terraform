# 🚀 Infrastructure as Code with Terraform - Complete Learning Guide

Welcome! This is a comprehensive, hands-on Terraform training program designed to take you from absolute beginner to production-ready infrastructure engineer. Whether you're new to Infrastructure as Code or looking to master advanced Terraform patterns, this curriculum has you covered.

## 📚 What Is This Repository?

This repository contains a complete, progressive Terraform training curriculum with **15 modules**, **150+ hands-on exercises**, and **complete solutions**. Each module is structured to build upon previous knowledge, taking you from basic concepts through real-world production patterns.

**Total Learning Content:**
- 15 comprehensive modules
- 150+ hands-on exercises
- 150+ detailed solutions with code
- 15 quick reference cheatsheets
- Complete AWS integration examples
- Kubernetes and DevOps best practices

## 🎯 Who Should Use This?

- **Beginners**: No prior Terraform or IaC experience? Start at Module 00
- **Intermediate**: Know basic Terraform? Jump to Module 04+
- **Advanced**: Looking to master enterprise patterns? Modules 08+
- **Teams**: Setting up production infrastructure? Focus on Modules 10-15
- **DevOps Engineers**: Wanting to level up? Any module that interests you

## 📖 How to Use This Repository

### Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-org/iac-with-terraform.git
   cd iac-with-terraform
   ```

2. **Choose your starting point** (see curriculum below)

3. **For each module:**
   - Read the `README.md` for concepts and hands-on labs
   - Work through the `exercises.md` (10 exercises per module)
   - Check `solutions.md` when you need help
   - Use `cheatsheet.md` as a quick reference while working

4. **Use the exercises in order** - each builds on previous knowledge

### Recommended Pace

- **Dedicated learner**: 1 module per week = 15 weeks to complete
- **Part-time**: 1 module per 2 weeks = 30 weeks to completion
- **Deep dive**: Spend 2-3 weeks per module for mastery

### File Structure

Each module contains 4 files:

```
module-name/
├── README.md           # Learning guide + hands-on lab
├── exercises.md        # 10 progressive exercises
├── solutions.md        # Complete solutions with commands
└── cheatsheet.md       # Quick reference guide
```

## 🗺️ Complete Curriculum Map

### **Phase 1: Foundation** (Modules 00-01)
Get your environment ready and learn Terraform basics

#### 📌 [Module 00: Setup and Tooling](./00-setup-and-tooling/)
**Prerequisites:** None - start here!
**Learn:** Installing Terraform, AWS CLI, configuring credentials, IDE setup

**What you'll do:**
- Install Terraform v1.5.0+
- Configure AWS credentials
- Set up VS Code with Terraform extensions
- Verify everything works with `terraform --version`

**Time estimate:** 30 minutes
**Difficulty:** ⭐ Easy

---

#### 📌 [Module 01: Terraform Basics](./01-terraform-basics/)
**Prerequisites:** Module 00
**Learn:** Core Terraform concepts, writing your first infrastructure, variables, outputs, state

**What you'll do:**
- Create your first Terraform configuration
- Deploy an S3 bucket to AWS
- Use variables for customization
- Understand the Terraform state file
- Output values from your infrastructure

**Key concepts:**
- HCL syntax fundamentals
- Resources, data sources, variables
- Plan and apply workflow
- State management basics
- Outputs and expressions

**Time estimate:** 2-3 hours
**Difficulty:** ⭐ Easy

---

### **Phase 2: Language & State Management** (Modules 02-03)
Master the Terraform language and understand state deeply

#### 📌 [Module 02: Terraform Language (HCL)](./02-terraform-language-hcl/)
**Prerequisites:** Module 01
**Learn:** Advanced HCL syntax, expressions, functions, control flow

**What you'll do:**
- Use for/for_each loops to create multiple resources
- Write conditional logic with if/else
- Use built-in functions for string manipulation
- Create complex expressions
- Use locals for organization

**Key concepts:**
- HCL data types (string, number, list, map, object)
- Expressions and operators
- Built-in functions
- Conditionals and loops
- Local values
- String interpolation

**Practice scenarios:**
- Generate 10 S3 buckets with unique names using for_each
- Create security groups with conditionally added rules
- Build tag maps dynamically
- Calculate CIDR blocks using functions

**Time estimate:** 3-4 hours
**Difficulty:** ⭐⭐ Medium

---

#### 📌 [Module 03: State and Backends](./03-state-and-backends/)
**Prerequisites:** Module 01
**Learn:** State file management, remote backends, state locking, team collaboration

**What you'll do:**
- Configure S3 remote state backend
- Enable state locking with DynamoDB
- Work with local state vs. remote
- Manage state migrations
- Handle state problems safely
- Share state securely with teams

**Key concepts:**
- Local vs. remote state
- State file structure and sensitivity
- Backend configuration
- State locking mechanisms
- State commands (list, show, rm, mv)
- Disaster recovery with state backups

**Real-world scenarios:**
- Migrate from local to S3 backend
- Set up DynamoDB locks
- Handle concurrent operations safely
- Recover from corrupted state

**Time estimate:** 2-3 hours
**Difficulty:** ⭐⭐ Medium

---

### **Phase 3: Modularity & Code Organization** (Modules 04-05)
Learn to write reusable, maintainable infrastructure code

#### 📌 [Module 04: Modules and Reusability](./04-modules-and-reusability/)
**Prerequisites:** Module 02
**Learn:** Creating modules, composition patterns, module best practices, Terraform Registry

**What you'll do:**
- Create reusable modules from scratch
- Use modules from Terraform Registry
- Build module composition patterns
- Handle module dependencies
- Version your modules
- Publish modules publicly

**Key concepts:**
- Module structure (main.tf, variables.tf, outputs.tf)
- Input variables and type validation
- Output values
- Module composition
- Module sources (local, registry, git)
- Version constraints
- Module meta-arguments

**Build real modules:**
- VPC module with flexible configuration
- Compute module for EC2 instances
- Database module for RDS
- Networking module with subnets and routing

**Time estimate:** 3-4 hours
**Difficulty:** ⭐⭐ Medium

---

#### 📌 [Module 05: AWS Labs (Practical Projects)](./05-terraform-aws-labs/)
**Prerequisites:** Module 04
**Learn:** Building real AWS infrastructure, three-tier architecture, best practices

**What you'll do:**
- Deploy a 3-tier web application architecture
- Build VPC with public/private subnets
- Configure load balancers
- Set up auto-scaling groups
- Implement security best practices
- Deploy databases and caching layers

**Real architecture you'll build:**
```
                    ┌─────────────────┐
                    │  Internet (ELB) │
                    └────────┬────────┘
                             │
                    ┌────────┴────────┐
                    │  Web Tier (ASG) │  (EC2 Instances)
                    └────────┬────────┘
                             │
                    ┌────────┴────────┐
                    │  App Tier (ASG) │  (EC2 Instances)
                    └────────┬────────┘
                             │
           ┌─────────────────┼─────────────────┐
           │                 │                 │
      ┌────▼─────┐      ┌────▼─────┐     ┌────▼─────┐
      │    RDS   │      │  ElastiC │     │  S3      │
      │ (MySQL)  │      │  Cache   │     │ Storage  │
      └──────────┘      └──────────┘     └──────────┘
```

**Time estimate:** 4-5 hours
**Difficulty:** ⭐⭐ Medium

---

### **Phase 4: AWS Deep Dive** (Modules 06-07)
Master networking and security on AWS

#### 📌 [Module 06: Networking (VPC & Modules)](./06-networking-vpc-modules/)
**Prerequisites:** Module 05
**Learn:** Advanced VPC design, routing, NAT, VPN, network troubleshooting

**What you'll do:**
- Design multi-AZ VPC architectures
- Configure NAT gateways and bastion hosts
- Set up VPN connections
- Implement network ACLs and security groups
- Calculate and manage CIDR blocks
- Create reusable networking modules

**Advanced networking topics:**
- VPC peering and transit gateways
- DNS and Route 53
- VPC endpoints for AWS services
- Network ACLs vs. security groups
- VPN and Direct Connect
- Bastion host patterns

**Time estimate:** 3-4 hours
**Difficulty:** ⭐⭐ Medium

---

#### 📌 [Module 07: Security, IAM, and KMS](./07-security-iam-kms/)
**Prerequisites:** Module 06
**Learn:** IAM roles and policies, KMS encryption, security best practices

**What you'll do:**
- Create least-privilege IAM roles
- Write complex IAM policies
- Implement KMS key management
- Set up secrets management
- Enable encryption everywhere
- Audit security configurations
- Cross-account access patterns

**Security modules you'll build:**
- IAM role module with inline/attached policies
- KMS key management module
- Secrets Manager integration
- ACM certificate handling
- Security scanning automation

**Time estimate:** 3-4 hours
**Difficulty:** ⭐⭐⭐ Medium-Hard

---

### **Phase 5: Kubernetes & Container Orchestration** (Modules 08-09)
Deploy and manage Kubernetes clusters

#### 📌 [Module 08: EKS (Elastic Kubernetes Service)](./08-eks-with-terraform/)
**Prerequisites:** Module 07
**Learn:** Creating Kubernetes clusters on AWS, node groups, managed services, add-ons

**What you'll do:**
- Create production-grade EKS clusters
- Configure worker node groups (managed and self-managed)
- Set up cluster add-ons (CoreDNS, kube-proxy, VPC CNI)
- Implement cluster autoscaling
- Configure logging and monitoring
- Manage RBAC and service accounts
- Set up Helm chart deployments

**EKS architecture you'll deploy:**
```
┌──────────────────────────────────────┐
│      EKS Control Plane (AWS)         │
│  - API Server (Managed)              │
│  - etcd (Managed)                    │
│  - Controllers (Managed)             │
└──────────────────┬───────────────────┘
                   │
        ┌──────────┼──────────┐
        │          │          │
    ┌───▼───┐  ┌───▼───┐  ┌───▼───┐
    │ Node  │  │ Node  │  │ Node  │ (Auto Scaling Group)
    │ Group │  │ Group │  │ Group │
    └───────┘  └───────┘  └───────┘
        │          │          │
    ┌───────────────┬───────────────┐
    │   Pod Network (VPC CNI)       │
    └───────────────────────────────┘
```

**Time estimate:** 3-4 hours
**Difficulty:** ⭐⭐⭐ Medium-Hard

---

#### 📌 [Module 09: Kubernetes Applications](./09-kubernetes-with-terraform/)
**Prerequisites:** Module 08
**Learn:** Deploying apps to Kubernetes via Terraform, Helm, ConfigMaps, Secrets

**What you'll do:**
- Deploy Kubernetes manifests using Terraform
- Use Helm provider for complex applications
- Manage ConfigMaps and Secrets
- Set up service discovery and networking
- Configure health checks and resource limits
- Implement rolling updates
- Manage persistent volumes

**Sample app you'll deploy:**
```
Deployment (nginx, replicas: 3)
  ├── Service (ClusterIP)
  ├── ConfigMap (app config)
  ├── Secret (credentials)
  └── HorizontalPodAutoscaler
```

**Time estimate:** 3-4 hours
**Difficulty:** ⭐⭐⭐ Medium-Hard

---

### **Phase 6: CI/CD and Automation** (Modules 10-11)
Automate infrastructure deployments

#### 📌 [Module 10: Terraform CI/CD Pipelines](./10-terraform-ci-cd/)
**Prerequisites:** Module 03
**Learn:** GitHub Actions, GitOps, automated deployments, approval gates, cost analysis

**What you'll do:**
- Create GitHub Actions workflows for Terraform
- Implement automated plan/apply pipelines
- Set up approval gates for production
- Run cost analysis with Infracost
- Implement state locking in CI/CD
- Handle secrets safely in pipelines
- Create environment promotion workflows

**CI/CD pipeline you'll build:**
```
Feature Branch
    ↓
[Terraform Validate]
    ↓
[Terraform Format Check]
    ↓
[Terraform Plan] → (Save artifact)
    ↓
[Comment on PR with Plan]
    ↓
[Code Review + Approval]
    ↓
[Merge to Main]
    ↓
[Terraform Apply (Dev)]
    ↓
[Manual Approval]
    ↓
[Terraform Apply (Prod)]
    ↓
[Slack Notification]
```

**Time estimate:** 2-3 hours
**Difficulty:** ⭐⭐ Medium

---

#### 📌 [Module 11: Testing and Validation](./11-testing-and-validation/)
**Prerequisites:** Module 10
**Learn:** Terraform testing frameworks, linting, policy validation, security scanning

**What you'll do:**
- Use terraform validate and format for basic checks
- Run TFLint for best practices
- Use Checkov for security scanning
- Write integration tests with Terratest
- Implement policy validation
- Test modules independently
- Create automated test suites

**Testing pyramid:**
```
        ▲
       / \
      /   \   Integration Tests (Terratest)
     /─────\  Policy Tests (Sentinel/OPA)
    /       \ Security Tests (Checkov)
   /─────────\ Lint Tests (TFLint)
  /           \ Format/Validation (terraform validate)
 /_____________\
```

**Time estimate:** 3-4 hours
**Difficulty:** ⭐⭐⭐ Medium-Hard

---

### **Phase 7: Advanced Topics** (Modules 12-13)
Master security, compliance, and performance

#### 📌 [Module 12: Security and Policy as Code](./12-security-and-policy-as-code/)
**Prerequisites:** Module 11
**Learn:** Secrets management, policy enforcement, compliance automation, audit logging

**What you'll do:**
- Manage secrets with AWS Secrets Manager
- Use HashiCorp Vault for secret rotation
- Write Sentinel policies for compliance
- Implement OPA/Rego for policy enforcement
- Enable CloudTrail for auditing
- Scan for hardcoded secrets
- Implement least-privilege access
- Build compliance dashboards

**Security stack you'll implement:**
```
┌─────────────────────────────────────┐
│     Policy as Code Layer            │
│  - Sentinel Policies                │
│  - OPA/Rego Rules                   │
│  - Checkov Scans                    │
└─────────────────────────────────────┘
          ↓
┌─────────────────────────────────────┐
│     Terraform Execution             │
│  - Validation                       │
│  - Planning                         │
│  - Applying                         │
└─────────────────────────────────────┘
          ↓
┌─────────────────────────────────────┐
│     AWS Infrastructure              │
│  - IAM Roles                        │
│  - KMS Keys                         │
│  - Secrets Manager                  │
│  - CloudTrail Logging               │
└─────────────────────────────────────┘
```

**Time estimate:** 3-4 hours
**Difficulty:** ⭐⭐⭐ Medium-Hard

---

#### 📌 [Module 13: Performance and Optimization](./13-terraform-performance-and-optimization/)
**Prerequisites:** Module 12
**Learn:** Parallelization, caching, state optimization, provider tuning, benchmarking

**What you'll do:**
- Enable plugin caching for faster init
- Optimize parallelism for large deployments
- Reduce state file size
- Tune provider performance
- Benchmark infrastructure changes
- Monitor Terraform performance
- Optimize module loading
- Cache strategies for CI/CD

**Optimization techniques:**
- Plugin cache: 90%+ faster init
- Parallelism tuning: 40%+ faster apply
- State optimization: Reduce size by 30%+
- Provider API optimization: Reduce API calls
- Module caching: Faster re-runs

**Performance gains you'll achieve:**
- `terraform init`: 15 min → 90 seconds
- `terraform plan`: 5 min → 1 min
- `terraform apply`: 10 min → 3 min

**Time estimate:** 2-3 hours
**Difficulty:** ⭐⭐⭐ Medium-Hard

---

### **Phase 8: Expertise** (Modules 14-15)
Troubleshoot real problems and build production systems

#### 📌 [Module 14: Troubleshooting and Debugging](./14-troubleshooting-and-debugging/)
**Prerequisites:** Module 13
**Learn:** Debug logging, error diagnosis, state issues, provider troubleshooting

**What you'll do:**
- Enable and interpret debug logs (TF_LOG)
- Diagnose and fix state problems
- Troubleshoot provider errors
- Fix variable interpolation issues
- Handle state lock timeouts
- Parse complex error logs
- Debug dynamic blocks
- Recover from disasters

**Common issues you'll solve:**
- "resource still exists" errors
- State lock conflicts
- Provider version mismatches
- Missing resources
- Authentication failures
- Type mismatches
- Invalid references

**Debugging workflow:**
```
Problem Reported
    ↓
Enable TF_LOG=DEBUG
    ↓
Run command that fails
    ↓
Grep for errors in logs
    ↓
Identify root cause
    ↓
Check state with terraform state show
    ↓
Apply fix
    ↓
Verify with terraform plan
```

**Time estimate:** 2-3 hours
**Difficulty:** ⭐⭐⭐ Medium-Hard

---

#### 📌 [Module 15: Real-World Projects](./15-real-world-projects/)
**Prerequisites:** Module 14
**Learn:** Multi-environment setup, team collaboration, enterprise patterns, case studies

**What you'll do:**
- Build production-ready multi-environment architecture
- Implement team workflows with code review
- Set up cost tracking and monitoring
- Create disaster recovery procedures
- Enforce compliance policies
- Build CI/CD pipelines for promotions
- Document operations runbooks
- Learn from real-world case studies

**Production architecture you'll build:**
```
Git Repository
    ↓
[Feature Branch] → [PR Review] → [Code Approval]
    ↓
[Dev Environment] → [Validate] → [Auto Deploy]
    ↓
[Staging Environment] → [Manual Approval]
    ↓
[Production Environment] → [Multiple Approvals]
    ↓
[Monitoring & Alerting]
    ↓
[Incident Response]
    ↓
[Disaster Recovery]
```

**Time estimate:** 3-4 hours
**Difficulty:** ⭐⭐⭐ Medium-Hard

---

## 🏁 Learning Paths

### Path 1: Solo Developer (Want to learn Terraform)
```
00 → 01 → 02 → 03 → 04 → 05 → 06 → 07 → 14 → 15
(Skip: 08, 09, 10, 11, 12, 13)
⏱️ Time: 4-5 weeks
```

### Path 2: Team Lead (Building production infrastructure)
```
00 → 01 → 02 → 03 → 04 → 05 → 06 → 07 → 10 → 11 → 12 → 14 → 15
(Skip: 08, 09, 13)
⏱️ Time: 8-10 weeks
```

### Path 3: Platform Engineer (Full expertise)
```
00 → 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09 → 10 → 11 → 12 → 13 → 14 → 15
⏱️ Time: 15 weeks (Complete curriculum)
```

### Path 4: DevOps Engineer (Focus on automation)
```
00 → 01 → 03 → 04 → 10 → 11 → 12 → 13 → 14 → 15
(Skip: 02, 05, 06, 07, 08, 09)
⏱️ Time: 7-8 weeks
```

### Path 5: SRE/Ops (Focus on reliability)
```
00 → 01 → 03 → 06 → 07 → 12 → 13 → 14 → 15
(Skip: 02, 04, 05, 08, 09, 10, 11)
⏱️ Time: 6-7 weeks
```

## 📋 Module Progression Map

```
Module 00 (Setup)
    ↓
Module 01 (Basics)
    ↓
├── Module 02 (HCL)
│   ├── Module 04 (Modules)
│   └── Module 05 (AWS Labs)
│       ├── Module 06 (Networking)
│       └── Module 07 (Security)
│           ├── Module 08 (EKS)
│           └── Module 09 (Kubernetes)
│
├── Module 03 (State)
│   └── Module 10 (CI/CD)
│       └── Module 11 (Testing)
│           ├── Module 12 (Security)
│           └── Module 13 (Performance)
│
└── Module 14 (Troubleshooting)
    └── Module 15 (Real-World)
```

## 🛠️ Prerequisites and Setup

### Before Starting

**Required:**
- AWS account with appropriate permissions
- 4GB+ RAM available
- Terminal/command line comfort level

**Installed Software:**
- Terraform 1.5.0 or later
- AWS CLI v2
- Git
- Text editor or IDE (VS Code recommended)

### Quick Setup

```bash
# Install Terraform (macOS with Homebrew)
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Install AWS CLI
brew install awscli

# Verify installation
terraform --version
aws --version

# Configure AWS credentials
aws configure
# Enter your Access Key ID
# Enter your Secret Access Key
# Enter default region (us-east-1)
# Enter default output format (json)

# Verify credentials
aws sts get-caller-identity
```

## 📚 How Each Module Is Structured

### README.md - Learning Guide
- **Learning objectives** - What you'll understand
- **Key concepts** - Theory explained simply
- **Hands-on lab** - Step-by-step walkthrough
- **Validation** - How to verify it worked
- **Common mistakes** - What to avoid
- **Next steps** - Where to go next

### exercises.md - Practice Problems
- **10 exercises** per module
- **Progressive difficulty** - Easy → Medium
- **Real-world scenarios** - Practical use cases
- **Expected outcomes** - What success looks like
- **Validation steps** - How to check your work

### solutions.md - Complete Answers
- **Full code examples** - Copy-paste ready
- **Explanations** - Why it works
- **Common alternatives** - Different approaches
- **Troubleshooting** - When something breaks
- **Commands to run** - Step-by-step

### cheatsheet.md - Quick Reference
- **Command tables** - Common commands
- **Syntax reference** - HCL patterns
- **Best practices** - What to do
- **Common errors** - What can go wrong
- **Quick fixes** - Fast solutions

## 💡 Study Tips

### Getting the Most Out of This Course

1. **Type everything** - Don't copy/paste! Typing builds muscle memory
2. **Read error messages** - They tell you what's wrong
3. **Experiment** - Try changing values and see what happens
4. **Break things intentionally** - Best way to learn
5. **Take notes** - Write what YOU understand
6. **Explain out loud** - Talk through concepts
7. **Do exercises multiple times** - Once isn't enough
8. **Build something personal** - Apply learning to your use case
9. **Read the docs** - Terraform docs are excellent
10. **Join communities** - Terraform Slack/Reddit

### Recommended Study Schedule

**For 1 module per week:**
- Monday: Read README and watch concepts (1-2 hours)
- Tuesday-Wednesday: Do exercises 1-5 (2-3 hours)
- Thursday-Friday: Do exercises 6-10 (2-3 hours)
- Weekend: Build something with what you learned (2 hours)

## 🔗 Additional Resources

### Official Documentation
- [Terraform Docs](https://www.terraform.io/docs/) - Official reference
- [AWS Provider Docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) - AWS resource reference
- [Terraform Best Practices](https://www.terraform.io/cloud-docs/recommended-practices) - HashiCorp recommendations

### Community
- [Terraform Discuss](https://discuss.hashicorp.com/c/terraform/) - Official forum
- [r/Terraform](https://www.reddit.com/r/Terraform/) - Reddit community
- [Terraform Slack](https://terraform-community.slack.com/) - Real-time chat

### Books & Courses
- "Terraform: Up & Running" by Yevgeniy Brikman
- HashiCorp Terraform Associate Certification prep
- Linux Academy Terraform courses

## ❓ Frequently Asked Questions

**Q: Do I need AWS experience?**
A: No! This course covers everything you need. Basic cloud familiarity helps but isn't required.

**Q: Can I skip modules?**
A: You can if you have prior knowledge, but each module builds on previous ones. Check the prerequisites.

**Q: How long does this take?**
A: 15-30 weeks depending on pace. Choose a learning path that fits your schedule.

**Q: Can I do multiple modules simultaneously?**
A: Not recommended for your first time through. Complete modules sequentially to build solid foundations.

**Q: What if I get stuck?**
A: Check the solutions first. If still stuck, re-read the README and try again. Google the error message.

**Q: Do I need to complete all exercises?**
A: No, but doing at least 7 out of 10 per module is recommended for mastery.

**Q: Can I share my code?**
A: Yes! Open source and share. Just be careful not to commit sensitive data.

**Q: What if I find errors in the content?**
A: Submit a GitHub issue or PR! This repository improves through community contributions.

## 🤝 Contributing

Found an error? Have a better solution? Want to add more content? Contributions welcome!

**To contribute:**
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## 📜 License

This learning material is provided as-is for educational purposes. See LICENSE for details.

## 🎓 What You'll Achieve

By completing this curriculum, you will be able to:

**✅ Foundational (Modules 00-05)**
- Write Terraform configurations from scratch
- Deploy AWS infrastructure
- Understand HCL syntax deeply
- Manage state safely
- Create reusable modules

**✅ Intermediate (Modules 06-11)**
- Design complex AWS architectures
- Implement security best practices
- Manage Kubernetes with Terraform
- Set up CI/CD pipelines
- Test infrastructure code

**✅ Advanced (Modules 12-15)**
- Enforce security and compliance policies
- Optimize performance at scale
- Troubleshoot complex issues
- Run production infrastructure
- Lead infrastructure teams

## 🚀 Next Steps

1. **Start Here:** Go to Module 00 README
2. **Follow the Path:** Pick a learning path that fits your goals
3. **Do the Exercises:** Complete all 10 per module
4. **Build Projects:** Create something real
5. **Share Knowledge:** Help others learn Terraform

---

**Happy Learning! 🎉**

Have questions? Issues? Suggestions? [Open an issue](https://github.com/your-org/iac-with-terraform/issues)

**Remember:** The best way to learn Terraform is by doing. Don't just read—build infrastructure!
