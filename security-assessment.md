# Google Cloud Security Assessment Report

## Project Overview

This security assessment evaluates the security posture of a Google Cloud Platform (GCP) environment by identifying common cloud security risks, implementing remediation measures, and validating security improvements. The assessment focuses on Identity and Access Management (IAM), network security, cloud resource visibility, storage security, and audit logging.

The objective of this project was to demonstrate a structured cloud security assessment methodology following the phases of asset discovery, security assessment, remediation, and validation.

---

# Assessment Scope

The following Google Cloud resources were included in this assessment:

* Compute Engine Virtual Machine (`web-server`)
* Cloud Storage Bucket
* IAM Service Account (`lab-service-account`)
* Default VPC Firewall Rules
* Cloud Asset Inventory
* Cloud Audit Logs

---

# Assessment Methodology

The assessment followed the workflow below:

1. Provision cloud resources.
2. Perform asset discovery using Cloud Asset Inventory.
3. Identify security risks and misconfigurations.
4. Assess the impact and severity of each finding.
5. Implement security hardening measures.
6. Validate remediation activities using Cloud Audit Logs.
7. Document the final security posture.

---

# Security Findings

| Finding ID | Finding                         | Severity | Status              |
| ---------- | ------------------------------- | -------- | ------------------- |
| F-001      | Over-Privileged Service Account | High     | Remediated          |
| F-002      | External VM Exposure            | Medium   | Risk Accepted (Lab) |
| F-003      | Firewall Security Improvements  | Medium   | Improved            |

---

## Finding F-001 – Over-Privileged Service Account

### Severity

**High**

### Evidence

Initial IAM configuration showed the `lab-service-account` assigned the **Editor** role, granting broad administrative permissions beyond operational requirements.

![Excessive Permissions](screenshots/005-service-account-editorpermissions.PNG)

### Risk

Assigning broad IAM roles violates the Principle of Least Privilege and increases the potential impact of credential compromise, privilege escalation, and accidental administrative changes.

### Recommendation

Grant only the minimum permissions required for the service account's intended workload.

### Remediation

The service account role was changed from **Editor** to **Viewer**, reducing unnecessary privileges while maintaining visibility into project resources.

![Least Privilege changes](<screenshots/008-lab-SA-least privilege copy.PNG>)

---

## Finding F-002 – External VM Exposure

### Severity

**Medium**

### Evidence

The Compute Engine virtual machine was deployed with a public external IP address to allow administrative access.

![External IP in VM](<screenshots/001-virtual machine.PNG>)

### Risk

Publicly accessible virtual machines increase the external attack surface and may be targeted by automated reconnaissance, brute-force attacks, or exploitation attempts.

### Recommendation

For production environments, administrative access should be provided through:

* Identity-Aware Proxy (IAP)
* Bastion Host
* VPN

### Remediation Status

**Risk Accepted for Lab**

The external IP address was intentionally retained to support laboratory administration and testing activities.

---

## Finding F-003 – Firewall Security Improvements

### Severity

**Medium**

### Evidence

The default VPC firewall configuration allowed administrative traffic from broad source ranges.

Firewall logging was initially disabled.



### Risk

Broad firewall rules increase exposure to unsolicited network traffic and reduce visibility into attempted administrative access.

### Recommendation

* Enable firewall logging.
* Restrict administrative access to trusted source IP ranges.
* Regularly review default firewall rules.

### Remediation

The following improvements were implemented:

* Firewall logging enabled.
* Firewall activity validated through Cloud Audit Logs.


---

# Positive Security Controls

The assessment also identified several security controls that were correctly implemented.

| Security Control            | Status                        |
| --------------------------- | ----------------------------- |
| Uniform Bucket-Level Access | Enabled                       |
| Public Access Prevention    | Enabled                       |
| Cloud Audit Logging         | Enabled                       |
| Cloud Asset Inventory       | Performed                     |
| Google-managed Encryption   | Enabled                       |
| Least Privilege IAM         | Implemented after remediation |

---

# Lessons Learned

* Applying the Principle of Least Privilege significantly reduces unnecessary permissions and limits potential attack paths.
* Default cloud firewall rules should always be reviewed before deploying production workloads.
* Cloud Asset Inventory provides valuable visibility into deployed cloud resources and supports effective security assessments.
* Cloud Audit Logs improve accountability by recording administrative actions and configuration changes.
* Security hardening is an iterative process that balances operational requirements with risk reduction.

---

# Conclusion

This assessment demonstrated a practical cloud security workflow consisting of asset discovery, security assessment, remediation, and validation. The implemented hardening measures strengthened IAM governance, improved network monitoring, enhanced storage security, and increased visibility into cloud resources while documenting residual risks that remain acceptable within a controlled laboratory environment.
