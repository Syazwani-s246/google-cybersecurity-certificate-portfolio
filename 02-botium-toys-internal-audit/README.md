# Internal Security Audit: Botium Toys

![Audit Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Risk Score](https://img.shields.io/badge/Inherent_Risk_Score-8%2F10_(High)-red)
![Framework](https://img.shields.io/badge/Framework-NIST_CSF-blue)
![Compliance](https://img.shields.io/badge/Compliance-PCI_DSS_%7C_GDPR_%7C_SOC_1%2F2-orange)

## Executive Summary

An internal security and compliance audit was conducted for **Botium Toys**, a U.S.-based toy retailer expanding its global e-commerce footprint into the European Union (E.U.). Using the **National Institute of Standards and Technology Cybersecurity Framework (NIST CSF)** as a baseline, this assessment evaluates existing administrative, technical, and physical controls against regulatory requirements under **PCI DSS**, **GDPR**, and **SOC 1 / SOC 2**.

* **Overall Risk Rating:** **8 / 10 (High)**
* **Primary Exposure:** Unrestricted internal employee access to cardholder data and customer PII/SPII, absence of data encryption in transit and at rest, and lack of automated backups or disaster recovery plans.
* **Immediate Priorities:** Enforce Role-Based Access Control (RBAC) with least privilege, deploy end-to-end encryption for payment card touchpoints, and establish automated off-site backups.

---

## Audit Scope & Environment Overview

The audit covers Botium Toys' entire information security program across its hybrid physical and digital operations:

* **Physical Infrastructure:** Single physical facility housing the main corporate office, retail storefront, and product warehouse.
* **Endpoints & Network:** In-office workstations, employee laptops/smartphones, remote workstations, internal local network, and internet gateways.
* **Systems & Data:** Internal database storing customer Personally Identifiable Information (PII/SPII) and credit card details, accounting, e-commerce, inventory management, and unscheduled legacy end-of-life (EoL) systems.

---

## Controls Assessment Checklist

*Evaluation of administrative, technical, and physical safeguards currently implemented across Botium Toys.*

| Control | Category | Type | Implemented? | Audit Evidence & Rationale |
| :--- | :--- | :--- | :---: | :--- |
| **Least Privilege** | Administrative | Preventative | **No** | All employees currently have unrestricted access to internally stored data, including sensitive customer and payment records. |
| **Disaster Recovery Plans** | Administrative | Corrective | **No** | No documented disaster recovery or business continuity procedures exist to restore operations after an outage. |
| **Password Policies** | Administrative | Preventative | **Yes** | A baseline password policy exists, though its complexity requirements are nominal and outdated. |
| **Separation of Duties** | Administrative | Preventative | **No** | Access controls do not separate critical financial, administrative, or data-handling responsibilities across roles. |
| **Firewall** | Technical | Preventative | **Yes** | IT actively maintains a network firewall configured to filter traffic using defined security rules. |
| **Intrusion Detection System (IDS)** | Technical | Detective | **No** | No IDS is deployed on the network to detect or alert on anomalous or malicious traffic patterns. |
| **Backups** | Technical | Corrective | **No** | Critical business databases and system configurations are not backed up. |
| **Antivirus (AV) Software** | Technical | Preventative | **Yes** | Antivirus software is installed across endpoints and regularly monitored by the IT team. |
| **Legacy System Maintenance** | Technical | Preventative | **Yes** | End-of-life legacy systems receive manual monitoring and intervention, though they lack a formal maintenance schedule. |
| **Encryption** | Technical | Deterrent / Preventative | **No** | Customer credit card information is accepted, processed, transmitted, and stored locally in plaintext without encryption. |
| **Password Management System** | Technical | Preventative | **No** | No centralized password manager or identity provider is deployed to enforce complexity rules or self-service resets. |
| **Physical Locks** | Physical | Deterrent / Preventative | **Yes** | Sufficient physical locks secure the main office, retail storefront, and adjoining warehouse. |
| **CCTV Surveillance** | Physical | Preventative / Detective | **Yes** | Up-to-date closed-circuit television cameras monitor physical premises. |
| **Fire Detection & Prevention** | Physical | Detective / Preventative | **Yes** | Functioning fire alarms and suppression/sprinkler systems protect on-premises hardware and inventory. |

---

## Regulatory Compliance Assessment

### 1. Payment Card Industry Data Security Standard (PCI DSS)

| Compliance Best Practice | Adhered? | Audit Findings |
| :--- | :---: | :--- |
| **Restrict access to cardholder data to authorized personnel only** | **No** | Broad internal database permissions allow any employee to view customer credit card details. |
| **Store, accept, process, and transmit cardholder data in a secure environment** | **No** | Cardholder data resides in an unencrypted local database lacking network segmentation or strict access controls. |
| **Implement data encryption across credit card transaction touchpoints** | **No** | No cryptographic controls protect cardholder data during transmission or storage. |
| **Adopt secure password management policies** | **No** | Nominal password rules fail to meet minimum length and character complexity standards. |

### 2. General Data Protection Regulation (GDPR)

| Compliance Best Practice | Adhered? | Audit Findings |
| :--- | :---: | :--- |
| **Maintain privacy and security of E.U. customers' personal data** | **No** | Lack of encryption and missing least-privilege controls expose E.U. customer PII/SPII to unauthorized internal access. |
| **Maintain a 72-hour data breach notification plan for E.U. customers** | **Yes** | IT has established a formal breach response workflow to notify affected E.U. customers within 72 hours. |
| **Properly classify and inventory data assets** | **No** | Inadequate asset management leaves IT unable to classify sensitive data repositories or quantify asset loss impact. |
| **Enforce privacy policies and data documentation procedures** | **Yes** | Internal privacy policies and data maintenance procedures are documented and enforced across staff. |

### 3. System and Organization Controls (SOC Type 1 & SOC Type 2)

| Compliance Best Practice | Adhered? | Audit Findings |
| :--- | :---: | :--- |
| **Establish formal user access policies** | **No** | Absence of least privilege and separation of duties creates high insider and compromised-account risk. |
| **Ensure confidentiality and privacy of sensitive data (PII/SPII)** | **No** | Sensitive customer records are unencrypted and broadly accessible internally. |
| **Ensure data integrity (consistent, complete, accurate, validated)** | **Yes** | IT has integrated technical controls to preserve data accuracy and integrity. |
| **Ensure data availability for authorized users** | **Yes** | Systems and network infrastructure reliably maintain data availability for operations. |

---

## Phased Remediation Roadmap

To reduce Botium Toys' inherent risk score from **8/10** and achieve compliance ahead of continued E.U. expansion, management should execute the following remediation plan:

### Phase 1: Immediate Risk Reduction (0–30 Days)
1. **Enforce Access Controls:** Implement Role-Based Access Control (RBAC), **least privilege**, and **separation of duties** to immediately revoke general employee access to cardholder data and PII/SPII.
2. **Deploy End-to-End Encryption:** Implement TLS 1.2+ for all payment data in transit and strong encryption (e.g., AES-256) for cardholder and customer records stored in the internal database.
3. **Establish Automated Backups:** Configure encrypted, automated daily backups of critical databases and system configurations with offline/off-site storage.

### Phase 2: Detection, Resilience & Identity (30–60 Days)
4. **Upgrade Authentication & Password Governance:** Update the password policy to require at least 12+ characters (or 8+ with mixed uppercase, lowercase, numbers, and symbols) and deploy a **centralized password management system** with Multi-Factor Authentication (MFA).
5. **Deploy Network Intrusion Detection:** Install an **Intrusion Detection System (IDS)** at network perimeters to alert IT on anomalous traffic and potential lateral movement.
6. **Draft a Disaster Recovery Plan (DRP):** Document recovery time objectives (RTO), recovery point objectives (RPO), and step-by-step restoration playbooks, followed by a tabletop exercise.

### Phase 3: Asset Governance & Legacy Lifecycle (60–90 Days)
7. **Complete Asset Inventory & Classification (NIST CSF – Identify):** Catalog all hardware, software, and data stores, tagging repositories containing PCI or GDPR-regulated data.
8. **Formalize Legacy System Maintenance:** Establish a recurring maintenance schedule, documented intervention runbooks, and a decommissioning timeline for end-of-life systems.
