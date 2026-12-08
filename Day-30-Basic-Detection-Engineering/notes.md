# Day 30 – Basic Detection Engineering

## 1. What is Detection Engineering?

Detection Engineering is the process of designing, creating, testing, and improving detection rules to identify suspicious or malicious activities in a system or network.

Its main goal is to detect threats accurately and reduce false-positive alerts.

## 2. Detection Rule vs Alert

**Detection Rule:** A set of conditions used to identify suspicious activity.

**Alert:** A notification generated when the detection rule conditions are satisfied.

Example:
- Detection Rule: Detect 5 or more failed login attempts within 5 minutes.
- Alert: Notify the SOC Analyst when the condition is matched.

## 3. Threat Hunting vs Detection Engineering

**Threat Hunting:**
- Proactive search for hidden threats.
- Analyst does not wait for an alert.
- Uses hypotheses and investigation.

**Detection Engineering:**
- Creates detection rules to identify suspicious activities.
- Tests detection logic.
- Improves rules to reduce false positives.

## 4. Important Detection Engineering Concepts

### Data Sources
Data collected from systems and security tools.

Examples:
- Windows Security Logs
- Sysmon Logs
- Firewall Logs
- Antivirus Logs

### Detection Logic
Conditions used to identify suspicious activities.

Example: 5 failed login attempts from the same source IP within 5 minutes.

### Threshold
A specific limit that triggers detection.

Example: 5 failed login attempts.

### False Positive
A legitimate activity incorrectly identified as suspicious.

### Detection Tuning
Improving detection rules to reduce false positives and improve accuracy.

## 5. Detection Engineering Lifecycle

1. Identify a security threat.
2. Understand attacker behavior.
3. Identify required log sources.
4. Create detection logic.
5. Implement the detection rule.
6. Test the rule using controlled activities.
7. Analyze false positives and missed detections.
8. Tune and deploy the rule.
9. Monitor detection performance.

## 6. Important Windows Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4688 | Process creation |

## 7. Password Spraying

Password Spraying is an attack in which an attacker attempts a small number of common passwords against multiple user accounts.

Unlike traditional brute force, password spraying targets multiple accounts instead of repeatedly trying many passwords against one account.

### Detection Indicators
- Failed login attempts against multiple accounts.
- Same source IP targeting multiple accounts.
- Repeated failures within a short time window.
- Unusual login patterns.

## 8. Important MITRE ATT&CK Techniques

| Technique ID | Technique |
|---|---|
| T1059.001 | PowerShell |
| T1053.005 | Scheduled Task |
| T1543.003 | Windows Service |
| T1547.001 | Registry Run Keys / Startup Folder |

## 9. Why Detection Rule Testing is Important

Testing helps an analyst:
- Verify that the detection rule works correctly.
- Confirm that alerts trigger when expected.
- Identify false positives.
- Identify missed detections.
- Improve detection accuracy.

## 10. SOC Analyst Responsibilities

When an alert is triggered, the analyst should:

1. Check the source IP address.
2. Identify targeted user accounts.
3. Review timestamps.
4. Analyze failed login patterns.
5. Correlate related security events.
6. Determine whether activity is legitimate, suspicious, or confirmed malicious.
7. Escalate when required.

**Important:** An alert does not automatically mean an attack has occurred. The SOC Analyst must investigate the available evidence before making a conclusion.
