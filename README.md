# Cloud Migration Blueprint — Discovery, 7R Strategy & Cutover

[![Azure Migrate](https://img.shields.io/badge/Cloud_Migration-Brownfield_%26_Greenfield-0078D4?style=for-the-badge&logo=microsoftazure)](https://azure.microsoft.com/)
[![7R Strategy](https://img.shields.io/badge/Strategy-7R_Framework-6B4FBB?style=for-the-badge)](https://learn.microsoft.com/azure/cloud-adoption-framework/)

End-to-end **Cloud Migration & Modernization Framework** covering **On-Prem to Cloud (Azure/AWS/GCP)**, **Cross-Cloud**, and **Infra-to-PaaS/Containers (AKS, ACS, App Services, Functions)** with **Zero Downtime** modernization patterns.

## Migration Lifecycle

```mermaid
flowchart LR
    P1["1. Discovery & Assessment"] --> P2["2. Migration Strategy (7R)"]
    P2 --> P3["3. Azure Landing Zone Design (HLD/LLD)"]
    P3 --> P4["4. Implementation (Terraform + CI/CD)"]
    P4 --> P5["5. Cutover & Production Validation"]
```

## Repository Structure

```text
cloud-migration-blueprint/
├── checklists/
│   └── discovery-assessment.md
├── runbooks/
│   └── cutover-runbook.md
├── scripts/
├── .gitignore
├── LICENSE
└── README.md
```
