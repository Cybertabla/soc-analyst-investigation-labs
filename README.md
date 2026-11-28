
# SOC Analyst Investigation Labs

## Project 01 — Windows Authentication and Security Investigation

**Author:** Anirban Roy Chowdhury  
**GitHub:** Cybertabla  
**Project Type:** Hands-on Cybersecurity Home Lab  
**Level:** Junior SOC Analyst / Tier 1  
**Status:** In Progress

---

## 1. Project Overview

This project demonstrates practical Security Operations Center (SOC) investigation techniques using a controlled virtual enterprise environment.

The primary focus is Windows authentication monitoring, Active Directory security, security event analysis, investigation baselines, and incident documentation.

## 2. Project Objectives

- Establish an investigation baseline.
- Identify system information and user identities.
- Investigate Windows authentication events.
- Analyze successful and failed logon attempts.
- Identify privileged logon activity.
- Understand Windows logon types.
- Practice SOC alert triage and investigation.
- Document technical findings and supporting evidence.

## 3. Lab Environment

| Component | Technology |
|---|---|
| Virtualization | VMware Workstation |
| Domain Controller | Windows Server 2019 |
| Endpoint | Windows 11 Pro |
| Active Directory Domain | test.local |
| Network Firewall | pfSense |
| SIEM | Splunk Enterprise |
| Security Monitoring | Security Onion |
| Investigation Tools | Event Viewer, PowerShell, CMD |

Splunk and Security Onion are part of the broader home lab environment. Their integration into this investigation will be documented separately as practical work progresses.

## 4. Investigation Scope

### Investigation Baseline

- System date and time
- Hostname identification
- Current user identification
- Domain information
- Security Identifier (SID)

### Active Directory Investigation

- Domain users and groups
- Organizational Units (OUs)
- Domain authentication
- User account identification

### Windows Security Event Analysis

| Event ID | Description |
|---|---|
| 4624 | An account was successfully logged on |
| 4625 | An account failed to log on |
| 4672 | Special privileges assigned to new logon |

### Windows Logon Types

| Logon Type | Description |
|---|---|
| 2 | Interactive |
| 3 | Network |
| 7 | Unlock |
| 10 | Remote Interactive |
| 11 | Cached Interactive |

## 5. SOC Tier 1 Investigation Workflow

1. Establish the investigation baseline.
2. Identify the affected host and user.
3. Review relevant security events.
4. Analyze authentication activity.
5. Correlate timestamps and event details.
6. Determine whether activity requires further investigation.
7. Document findings and supporting evidence.
8. Recommend escalation when appropriate.

## 6. Practical Documentation

Each practical will include:

- Investigation objective
- Machine and account details
- Commands and procedures
- Actual command outputs
- Technical analysis
- Screenshots and supporting evidence
- SOC Tier 1 use cases
- Security+ concepts
- Investigation findings and limitations

## 7. CompTIA Security+ SY0-701 Alignment

This project supports the study of:

- Identity and Access Management (IAM)
- Authentication and authorization
- Security monitoring
- Log analysis
- Incident response
- Least privilege
- Security investigation and reporting

## 8. Education, Training & Learning Resources

### Formal Cybersecurity Education

- Cybersecurity Professional Certificate — New Jersey Institute of Technology (NJIT), March 2025
- Cybersecurity training and hands-on laboratory exercises completed during the NJIT program

### Professional Development & Practical Training

- Cybersecurity Monitoring & Detection Lab — Ahmed Ali
- ChatGPT for SOC Analyst — Pavel Hrabec
- AI Agent Engineering — Pankaj Shukla
- TryHackMe — Hands-on Cybersecurity Training
- Independent Cybersecurity Home Lab and SOC Investigation Exercises

### Certification Preparation

- CompTIA Security+ (SY0-701) — In Progress
- CompTIA Security+ SY0-701 Study Guide — Sybex
- CompTIA Security+ SY0-701 Practice Tests — Sybex


## 9. Evidence and Investigation Results

### Practical 01 — Investigation Baseline

**Status:** Time Baseline Assessment Completed

- Windows Server 2019 and Windows 11 time baselines
- Windows Time Service synchronization analysis
- External NIST time verification
- Command syntax troubleshooting
- SOC investigation findings and recommendations

### Investigation Report

[View Practical 01 — Investigation Baseline Report](reports/practical-01-investigation-baseline.md)

### Supporting Evidence

[View Technical Evidence Screenshots](screenshots/)

Six original laboratory screenshots support the investigation findings.

Additional practical reports will be published as the project progresses.


## 10. Ethical and Legal Disclaimer

All activities are conducted in an authorized, controlled virtual home lab for cybersecurity education and professional skill development.

Passwords, credentials, personal information, and other sensitive data will not be published.

---

## Professional Profile

- [GitHub Profile](https://github.com/Cybertabla)
- [LinkedIn](https://www.linkedin.com/in/anirbanrc31)
