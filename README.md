#  Security Assessment Report: Securing Legacy & Cloud Systems at HanTech

**Assessment Date:** November 8, 2026 | **Lead Security Consultant:** Ogbuka Chibuike Clement  
**[View the Full Security Assessment Report (PDF)](HanTech_Security_Assessment_Report.pdf)**

---

##  Project Overview
This project presents a comprehensive vulnerability assessment, risk analysis, and remediation roadmap for **HanTech's** hybrid infrastructure (combining an internal legacy Metasploitable 2 server environment with cloud-hosted services). 

The audit identified **five severe vulnerabilities** (four Critical, one High) that place the organization out of compliance with **NDPR, GDPR, and PCI-DSS** standards.

---

##  Key Vulnerability Findings & Risk Ratings

| Vulnerability | Affected Service / Port | CVE | CVSS Score | Risk Rating | Potential Impact |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **vsftpd v2.3.4 Backdoor** | FTP (TCP 21) | CVE-2011-2523 | 9.8 (v3.1) | 🔴 **CRITICAL** | Unauthenticated instant root shell access |
| **PHP-CGI Argument Injection** | HTTP (TCP 80) | CVE-2012-1823 | 9.8 (v3.1) | 🔴 **CRITICAL** | Remote code execution & source file theft |
| **Samba Username Map Script** | SMB (TCP 139/445) | CVE-2007-2447 | 9.8 (v3.0) | 🔴 **CRITICAL** | Unauthenticated remote command execution |
| **Distcc Daemon RCE** | Distccd (TCP 3632) | CVE-2004-2687 | 9.3 (v2.0) | 🔴 **CRITICAL** | Remote shell execution & ransomware deployment |
| **UnrealIRCd 3.2.8.1 Backdoor** | IRC (TCP 6667) | CVE-2010-2075 | 9.8 (v3.1) | 🟠 **HIGH** | Persistent C2 access via hidden backdoor |

---

##  Reconnaissance & Proof of Concept

### 1. Service Enumeration (Nmap)
An Nmap service version scan (`-sV`) against the internal legacy host (`10.0.2.6`) confirmed the active vulnerable services and versions:

![Nmap Service Scan](nmap_service_scan.png)

### 2. Exploitation Validation (`vsftpd 2.3.4` Backdoor)
Triggering the `vsftpd 2.3.4` backdoor (`CVE-2011-2523`) yielded an immediate unauthenticated **root** session on the target host:

![vsftpd Root Shell Proof](vsftpd_root_shell.png)

---

##  Remediation & Governance Roadmap

### 1. Technical Controls
* **Service Upgrades & Decommissioning:** Replace compromised `vsftpd` with SFTP (or `vsftpd 3.x`) and decommission unnecessary `UnrealIRCd` services.
* **Patching & Hardening:** Patch PHP and Samba, disable `PHP-CGI` and `username map script`, and deploy a Web Application Firewall (WAF).
* **Network Segmentation:** Restrict internal ports (`3632`, `139`, `445`) using local firewalls (UFW/IPTables) and enforce outbound egress filtering.
* **Cloud Security Posture:** Implement least-privilege IAM roles, enforce Multi-Factor Authentication (MFA), enable encryption at rest/in transit, and centralize logging.

### 2. Organizational Policies (GRC)
To ensure long-term resilience, four core governance policies were designed:
1. **Access Control Policy**
2. **Password & Authentication Policy**
3. **Patch & Release Management Policy**
4. **Vulnerability Management Policy**

---

## Consulting Team 
* **Ogbuka Chibuike Clement** – Lead Security Consultant
* **Oluwakemi Elohor Adeoye** – GRC & Policy Specialist
* **Ajayi Feyikemi Elizabeth** – Vulnerability Assessment Analyst
* **Chinedum James Olende** – Vulnerability Assessment Analyst
* **Abimbola Adetayo Samuel** – Risk Management Analyst
* **Favour Philibus Danladi** – Cloud Security Architect
* **Gracious Osho** – Security Controls & Remediation Specialist
