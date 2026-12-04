# Unit IV – Terraform

## 1. Introduction to Terraform
Terraform is HashiCorp's Infrastructure as Code tool. It describes infrastructure declaratively in configuration files and uses providers to interact with platforms and APIs.

## 2. What is Terraform?
Terraform lets teams define resources such as virtual machines, networks, databases and storage as code. It compares desired configuration with tracked state and plans the changes required.

## 3. Benefits and Use Cases
Benefits: repeatability, version control, reviewable plans, reusable modules, dependency handling and multi-provider support. Use cases: cloud infrastructure, reproducible environments, network/storage provisioning and CI/CD integration.

## 4. Terraform Architecture and Workflow
Main parts: CLI, HCL configuration, providers, resources, state and modules. Workflow: `terraform init` initialises providers/modules; `terraform fmt` formats; `terraform validate` checks configuration; `terraform plan` previews; `terraform apply` executes; `terraform destroy` intentionally removes managed resources. Review plans before applying.

## 5. Installing and Setting Up Terraform
Download Terraform for the OS from HashiCorp, install/add it to PATH, verify with `terraform version`, create a working directory, write configuration and run `terraform init`. Supply cloud credentials securely; never hard-code secrets or commit them.

## 6. Writing and Managing Terraform Configuration Files
Terraform uses HCL and .tf files. Common blocks: `terraform` (requirements), `provider`, `resource`, `variable`, `output`, `module` and `data`.
```hcl
variable "environment" {
  type    = string
  default = "development"
}
output "environment_name" {
  value = var.environment
}
```

## 7. Provisioning Infrastructure on AWS/Azure/GCP
Providers allow Terraform to provision AWS resources (EC2, VPC, S3), Azure resources (resource groups, virtual networks, VMs, storage) and GCP resources (projects, networks, compute, storage). Resource syntax and service capabilities differ by cloud.

## 8. Managing Resources and Dependencies
A resource block describes an infrastructure object. Terraform builds a dependency graph; references between resources create implicit dependencies. `depends_on` can express a real dependency not visible through an expression. Terraform orders creation and destruction based on this graph.

## 9. Terraform State and State Management
State maps configuration to real infrastructure and helps Terraform determine what exists and what changes. It can be local or remote. Remote backends support collaboration; locking where available prevents concurrent conflicting operations. State may contain sensitive data and must be protected. Avoid manual edits except during documented recovery.

## 10. Modules and Workspaces
**Modules** are collections of configuration files that package reusable infrastructure patterns. The working directory is the root module; child modules are called from it. **Workspaces** provide multiple state instances for one configuration, but are not a substitute for robust environment isolation and access controls.

## 11. Terraform with Ansible for Advanced Automation
Terraform provisions infrastructure; Ansible configures operating systems and applications. Typical flow: Terraform creates network/VMs; machine details are passed to Ansible; Ansible connects, installs packages, deploys configuration and starts services.

## 12. Best Practices and Security Considerations
Use version control; review plans; pin provider/module versions where appropriate; build reusable modules; protect state and remote backend access; use least-privilege identities; keep secrets out of Git; separate environments; back up state; review destructive changes.

**Exam focus:** Terraform provisions infrastructure declaratively; providers connect platforms, state tracks objects, dependencies control ordering and modules enable reuse.