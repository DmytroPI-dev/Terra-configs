# Infrastructure Projects

This repository contains infrastructure-as-code and operational notes for multiple personal/application projects.

The goal is to keep shared infrastructure separate from application source code. Application repositories can focus on their own runtime, while this repository owns cloud resources such as networking, compute, storage, state backends, and project-level access patterns.

## Sections

- [Oracle Terraform](OracleTF/readme.md) - OCI Terraform configuration for Always Free-eligible compute, networking, Object Storage state, and supporting outputs.

## Repository Conventions

Sensitive and machine-local files should not be committed:

```text
terraform.tfvars
backend.hcl
terraform.tfstate
terraform.tfstate.backup
.terraform/
*.tfplan
*.pem
```

Use example files such as `backend.hcl.example` for safe placeholders, and keep real tenancy OCIDs, namespaces, fingerprints, private key paths, and SSH keys in local ignored files.
