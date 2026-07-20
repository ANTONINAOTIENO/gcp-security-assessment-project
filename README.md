# Google Cloud Security Assessment & Hardening Lab

# 🔐 Google Cloud Security Assessment & Hardening Lab

![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Cloud Security](https://img.shields.io/badge/Cloud_Security-0F9D58?style=for-the-badge)
![IAM](https://img.shields.io/badge/IAM-Least_Privilege-blue?style=for-the-badge)
![Cloud Audit Logs](https://img.shields.io/badge/Cloud_Audit_Logs-Enabled-orange?style=for-the-badge)
![Cloud Asset Inventory](https://img.shields.io/badge/Cloud_Asset_Inventory-Performed-success?style=for-the-badge)
![Firewall Hardening](https://img.shields.io/badge/Firewall-Hardened-red?style=for-the-badge)


A hands-on cloud security project demonstrating how to assess, remediate, and validate the security posture of a Google Cloud Platform (GCP) environment.

This project follows a structured security assessment methodology, covering cloud asset discovery, IAM review, network security assessment, security hardening, and validation through Cloud Audit Logs.

---

## Architecture

![Architecture Diagram](architecture/architecture-image.png)

---

## Objectives

* Build a Google Cloud environment for security assessment.
* Inventory cloud resources using Cloud Asset Inventory.
* Identify common cloud security risks.
* Apply security hardening techniques.
* Validate security improvements.
* Document findings and remediation activities.

---

## Technologies & Services

* Google Cloud Platform (GCP)
* Compute Engine
* Cloud Storage
* Identity and Access Management (IAM)
* Cloud Asset Inventory
* Cloud Audit Logs
* VPC Firewall Rules

---

## Security Assessment Workflow

```text
Provision Resources
        │
        ▼
Asset Discovery
        │
        ▼
Security Assessment
        │
        ▼
Risk Identification
        │
        ▼
Security Hardening
        │
        ▼
Validation
        │
        ▼
Documentation
```

---

## Assessment Scope

The following resources were included in the assessment:

* Compute Engine Virtual Machine (`web-server`)
* Cloud Storage Bucket
* IAM Service Account
* Default VPC Firewall Rules
* Cloud Asset Inventory
* Cloud Audit Logs

---

## Key Findings

| ID    | Finding                         | Severity  | Status              |
| ----- | ------------------------------- | --------- | ------------------- |
| F-001 | Over-Privileged Service Account | 🔴 High   | Remediated          |
| F-002 | External VM Exposure            | 🟡 Medium | Risk Accepted (Lab) |
| F-003 | Firewall Security Improvements  | 🟡 Medium | Improved            |

---

## Security Improvements Implemented

* Reduced IAM permissions from **Editor** to **Viewer** following the Principle of Least Privilege.
* Enabled firewall logging to improve visibility into network activity.
* Reviewed Cloud Audit Logs to validate administrative actions.
* Performed cloud resource inventory using Cloud Asset Inventory.
* Enforced Public Access Prevention on the Cloud Storage bucket.
* Enabled Uniform Bucket-Level Access.
* Verified secure storage configuration using Google-managed encryption.

---

## Skills Demonstrated

* Cloud Security Assessment
* Google Cloud Platform (GCP)
* Identity & Access Management (IAM)
* Principle of Least Privilege
* Network Security
* Firewall Hardening
* Cloud Asset Inventory
* Cloud Audit Logs
* Cloud Storage Security
* Security Documentation
* Risk Assessment
* Security Remediation

---

## Repository Structure

```text
gcp-security-assessment-lab/
│
├── README.md
├── SECURITY_ASSESSMENT.md
├── architecture/
├── screenshots/
└── LICENSE
```

---

## Assessment Report

The complete technical assessment, including evidence, findings, remediation actions, and lessons learned, is available in:

**📄 SECURITY_ASSESSMENT.md**

---

## Key Takeaways

This project demonstrates a practical cloud security assessment workflow by combining asset discovery, security analysis, remediation, and validation. Rather than focusing solely on cloud deployment, the project emphasizes security decision-making, risk reduction, and the implementation of cloud security best practices.

---

## Author

**Antonina Otieno**

Cloud Security | Cybersecurity | IAM | GCP | Azure | AWS

GitHub: https://github.com/ANTONINAOTIENO
