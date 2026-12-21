# Cloud Security & Compliance Framework

![Zero Trust](https://img.shields.io/badge/Architecture-Zero%20Trust-10B981?style=for-the-badge&logo=shield&logoColor=white)
![Azure Policy](https://img.shields.io/badge/Azure-Policy%20%26%20Defender-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![CIS Benchmark](https://img.shields.io/badge/Compliance-CIS%20Azure-F59E0B?style=for-the-badge)

Enterprise **Zero Trust** security baseline implementing **Microsoft Entra ID / RBAC**, **Key Vault & Managed Identity**, **Azure Policy & Defender for Cloud**, **CIS security benchmarks**, and automated compliance reporting.

## Zero Trust Security Architecture

```mermaid
graph LR
    Identity["Entra ID + Conditional Access"] --> RBAC["Least-Privilege RBAC"]
    RBAC --> MI["Managed Identity"]
    MI --> KV["Azure Key Vault (RBAC + Purge Protection)"]
    Policy["Azure Policy (CIS Initiative)"] --> Defender["Defender for Cloud"]
    Defender --> Audit["Automated Compliance Report"]
```

## Repository Structure

```text
cloud-security-compliance-framework/
├── .gitignore
├── README.md
├── policies/
│   └── cis-keyvault-rbac.json
├── scripts/
│   └── Export-ComplianceReport.ps1
└── terraform/
    ├── main.tf
    └── terraform.tfvars.example
```

## Quick Start

```powershell
# Copy example variables and validate Terraform
cp terraform/terraform.tfvars.example terraform/terraform.tfvars
terraform -chdir=terraform init
terraform -chdir=terraform plan
```
