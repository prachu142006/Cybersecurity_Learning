# Day 26 – Suspicious PowerShell Activity Investigation

## 1. Introduction

PowerShell is a command-line shell and scripting language available in Windows.

SOC analysts monitor PowerShell activity because attackers may misuse it to execute malicious commands, download files, collect information and perform suspicious activities.

## 2. Why Attackers Use PowerShell

- It is already available in Windows.
- It can execute commands and scripts.
- It can download files from the internet.
- It can collect system information.
- It can be used to execute malicious activities.

## 3. Suspicious PowerShell Indicators

| Indicator | Meaning |
|---|---|
| -EncodedCommand | Executes Base64-encoded commands |
| -ExecutionPolicy Bypass | Bypasses normal PowerShell execution policy restrictions |
| DownloadString | Downloads content from a URL |
| IEX | Executes PowerShell expressions |
| FromBase64String | Converts Base64 data into readable bytes |
| Unknown URL | May indicate suspicious external communication |
| Office → PowerShell | May indicate malicious macro execution |

These indicators require investigation. They do not automatically confirm malware.

## 4. Important Windows and Sysmon Events

| Event ID | Description |
|---|---|
| Sysmon 1 | Process Creation |
| Sysmon 3 | Network Connection |
| Sysmon 5 | Process Termination |
| Sysmon 11 | File Creation |
| Sysmon 22 | DNS Query |
| Security 4688 | Process Creation |
| PowerShell 4104 | Script Block Logging |

Note: PowerShell Event ID 4104 is available when the relevant logging is enabled.

## 5. MITRE ATT&CK

**Technique:** T1059.001 – PowerShell

Attackers may abuse PowerShell to execute commands and scripts on Windows systems.

## 6. Process Investigation

SOC analysts investigate:

- Process name and path.
- Command line.
- Parent process.
- User account.
- Process ID (PID).
- ProcessGuid.
- Network connections.
- DNS queries.
- Process termination.

### ProcessGuid vs PID

PID is a process identifier assigned by Windows and can be reused.

ProcessGuid is a unique identifier assigned by Sysmon and is more reliable for correlating events belonging to the same process.

## 7. PowerShell Network Investigation

When PowerShell connects to an external IP, analysts should check:

- Destination IP address.
- Destination port.
- DNS query.
- Domain reputation.
- Process command line.
- Parent process.

Port 443 commonly supports HTTPS communication. It does not automatically indicate safe or malicious activity.

## 8. SOC Investigation Approach

1. Identify suspicious PowerShell activity.
2. Review process creation events.
3. Examine command-line arguments.
4. Investigate parent-child relationships.
5. Check DNS queries.
6. Investigate network connections.
7. Correlate available events.
8. Preserve evidence.
9. Classify the activity based on available evidence.
10. Escalate when necessary.

## 9. Important Learning

A suspicious command does not automatically confirm malware.

Similarly, the absence of suspicious network connections or files does not prove that a process is safe.

SOC analysts must use multiple sources of evidence before reaching a conclusion.
