# `modules/aks/`

> **Repository:** [azure-caf-aks-landing-zone](https://github.com/raviniit68440/azure-caf-aks-landing-zone)

## Overview
Workload-specific Terraform child module `modules/aks` for `azure-caf-aks-landing-zone`.

## Contents

### Files
- **`main.tf`**: Configuration/definition file in `modules/aks/`.
- **`outputs.tf`**: Configuration/definition file in `modules/aks/`.
- **`variables.tf`**: Configuration/definition file in `modules/aks/`.

### Subdirectories
_None_

## Standards & Best Practices
- **CAF Naming**: Follows `<resource_type>-<workload>-<env>-eus2-001`.
- **Security**: Validated via `tfsec` and `terraform validate` in CI/CD.
- **Multi-Environment**: Isolated state and environment-specific SKUs across `dev`, `staging`, and `prod`.
