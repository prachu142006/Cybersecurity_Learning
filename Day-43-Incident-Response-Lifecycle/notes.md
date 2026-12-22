# Day 43 – Incident Response Lifecycle

## 1. Introduction

Incident Response Lifecycle is a structured process used by an organization to identify, investigate, contain, eliminate, and recover from security incidents.

Its main purpose is to minimize damage, reduce security risks, and prevent future incidents.

## 2. Six Phases of Incident Response Lifecycle

### Phase 1: Preparation
- Prepare security tools and monitoring systems.
- Create incident response policies.
- Train the security team.
- Maintain regular backups.
- Prepare incident response procedures.

### Phase 2: Detection and Analysis
- Detect suspicious activities through SIEM and EDR alerts.
- Investigate security alerts.
- Analyse logs and security events.
- Identify whether an alert is a true positive or false positive.
- Determine the severity and impact of the incident.

### Phase 3: Containment
Containment means stopping an incident from spreading further.

Actions:
- Isolate infected systems from the network.
- Temporarily disable compromised accounts.
- Revoke suspicious active sessions.
- Block confirmed malicious IP addresses or domains.

### Phase 4: Eradication
Eradication means completely removing the threat from the affected environment.

Actions:
- Remove malware and malicious files.
- Remove malicious persistence mechanisms.
- Patch vulnerable systems.
- Reset compromised credentials.
- Verify that the threat has been removed.

### Phase 5: Recovery
Recovery means safely restoring affected systems and services to normal operation.

Actions:
- Restore systems using clean backups when required.
- Verify system functionality.
- Reconnect isolated systems safely.
- Ensure antivirus and EDR protection are active.
- Increase monitoring after recovery.

### Phase 6: Lessons Learned / Post-Incident Activity

This phase focuses on understanding the incident and improving security.

Actions:
- Identify the root cause.
- Document the incident timeline.
- Review response actions.
- Identify security weaknesses.
- Improve security policies and procedures.
- Prevent similar incidents in the future.

## 3. Important SOC Concepts

### Security Incident
An event that affects or threatens the confidentiality, integrity, or availability of an organization's systems or information.

### Containment
Stopping an incident from spreading.

### Eradication
Removing the threat completely.

### Recovery
Restoring affected systems to normal and secure operation.

### Root Cause Analysis
Identifying the actual reason behind a security incident.

### Evidence Preservation
Maintaining investigation evidence securely for accurate analysis and reporting.

## 4. Important Windows Event IDs

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4720 | User account created |
| 4722 | User account enabled |
| 4724 | Password reset attempt |

Note: These events provide investigation context. They do not automatically confirm malicious activity.

## 5. Key Learning

A SOC analyst must understand each phase of incident response and take appropriate actions based on the type and severity of the incident.

Correct investigation, containment, evidence preservation, and recovery help an organization reduce damage and improve its security posture.
