# SC-300: Microsoft Identity and Access Administrator | Lab Journal

**Author:** Peter Oyebamiji  
**Location:** Calgary, AB  
**Goal:** Microsoft Certified: Identity and Access Administrator Associate (SC-300)  
**Lab Environment:** Microsoft 365 E5 Trial Tenant | Microsoft Entra Admin Centre | Azure Portal

---

## About This Journal

This repository documents my hands-on lab work completed in preparation for the SC-300 certification exam. Each lab entry includes the objective, the steps I performed, the outcome, and key takeaways. All work was completed in a live Microsoft 365 E5 tenant, not a simulation.

This journal serves as both a study record and a practical portfolio demonstrating real-world experience with Microsoft Entra ID, Privileged Identity Management, Conditional Access, Identity Governance, and related technologies.

---

## Lab Environment

| Component | Details |
|---|---|
| Tenant Type | Microsoft 365 E5 Trial |
| Admin Portal | entra.microsoft.com |
| Azure Portal | portal.azure.com |
| Security Portal | security.microsoft.com |
| Operating System | macOS (labs performed via browser) |

---

## Progress Tracker

| Lab | Title | Domain | Status | Date Completed |
|---|---|---|---|---|
| Lab 00 | Lab environment setup | Setup | [ ] | |
| Lab 01 | Manage user roles | Identity Management | [ ] | |
| Lab 02 | Working with tenant properties | Identity Management | [ ] | |
| Lab 03 | Assign licenses using group membership | Identity Management | [ ] | |
| Lab 04 | Add guest users to the directory | Identity Management | [ ] | |
| Lab 05 | Add a federated identity provider | Identity Management | [ ] | |
| Lab 06 | Add a custom domain name | Identity Management | [ ] | |
| Lab 07 | Optional: Change tenant display name | Identity Management | [ ] | |
| Lab 08 | Enable MFA | Authentication | [ ] | |
| Lab 09 | Configure and deploy SSPR | Authentication | [ ] | |
| Lab 10 | Entra ID authentication for VMs | Authentication | [ ] | |
| Lab 11 | Assign Azure resource roles in PIM | Authentication | [ ] | |
| Lab 12 | Configure Microsoft Entra Smart Lockout | Authentication | [ ] | |
| Lab 13 | Implement and test Conditional Access | Authentication | [ ] | |
| Lab 14 | Enable sign-in and user risk policies | Authentication | [ ] | |
| Lab 15 | Configure an MFA registration policy | Authentication | [ ] | |
| Lab 16 | Explore Microsoft Entra Verified ID | Authentication | [ ] | |
| Lab 17 | Defender for Cloud Apps | App Access | [ ] | |
| Lab 18 | Manage access to SaaS apps with entitlement | App Access | [ ] | |
| Lab 19 | Register an application | App Access | [ ] | |
| Lab 20 | Grant tenant-wide admin consent | App Access | [ ] | |
| Lab 21 | Create a custom role to manage app registration | App Access | [ ] | |
| Lab 22 | Create and manage an access package | Identity Governance | [ ] | |
| Lab 23 | Manage the lifecycle of external users | Identity Governance | [ ] | |
| Lab 24 | Configure terms of use and acceptance reporting | Identity Governance | [ ] | |
| Lab 25 | Create access reviews for internal and external users | Identity Governance | [ ] | |
| Lab 26 | Manage Entra roles in PIM | Identity Governance | [ ] | |
| Lab 27 | Monitor and managed deleted users | Identity Governance | [ ] | |
| Lab 28 | Work with Microsoft Sentinel | Identity Governance | [ ] | |

**Progress: 0 / 29 labs completed**

---

## Domain Focus

Given the SC-300 exam weight distribution, labs are prioritised in this order:

1. **Identity Governance (25 to 30%)** | Labs 22 to 28 | PIM, entitlement management, access reviews
2. **Authentication and Access Management (25 to 30%)** | Labs 08 to 16 | MFA, SSPR, Conditional Access, Identity Protection
3. **Workload Identities (20 to 25%)** | Labs 17 to 21 | App registration, Defender for Cloud Apps
4. **User Identities (20 to 25%)** | Labs 01 to 07 | Users, groups, external identities, hybrid

---

## Repository Structure

```
sc300-lab-journal/
|
| README.md                        (this file, progress tracker)
|
| labs/
|   | lab-00-environment-setup.md
|   | lab-01-manage-user-roles.md
|   | lab-08-enable-mfa.md
|   | lab-11-pim-azure-resource-roles.md
|   | lab-22-access-packages.md
|   | lab-26-pim-entra-roles.md
|   | ... (one file per lab)
|
| labs/screenshots/
|   | lab-01-user-role-assigned.png
|   | lab-22-access-package-created.png
|   | ... (evidence screenshots per lab)
```

---

## Certifications and Background

- AWS Certified Cloud Practitioner
- ISO/IEC 27001 Lead Implementer
- EC-Council SIEM Fundamentals
- Red Hat Linux
- MS-102 (in progress)
- CySA+ (in progress)
- **SC-300 (target)**

Current Role: Advisor II, Technical Support | Concentrix Technologies, Calgary AB  
Home Lab: SOC automation pipeline (Sysmon, Wazuh, Shuffle.io, TheHive, VirusTotal API) | Microsoft Sentinel with custom KQL detection rules

---

*Last updated: June 2026*
