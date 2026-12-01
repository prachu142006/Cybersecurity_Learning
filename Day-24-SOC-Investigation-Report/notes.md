# Day 24 – SOC Investigation Notes

## Topic: SOC Investigation Report and Project Review

### 1. Objective
To review Windows endpoint monitoring concepts, Sysmon events, Splunk searches, process investigation, and SOC investigation methodology.

### 2. Tools Used
- Windows 10
- Sysmon v15.22
- Splunk Enterprise 10.6.1.1
- Windows Event Viewer
- PowerShell

### 3. Sysmon Event IDs

| Event ID | Description |
|---|---|
| 1 | Process Creation |
| 3 | Network Connection |
| 5 | Process Termination |
| 22 | DNS Query |

### 4. Important Investigation Fields

**Process Creation:**
- Image
- ProcessId
- CommandLine
- User
- ParentImage
- ProcessGuid

**Network Connection:**
- Image
- SourceIp
- DestinationIp
- DestinationPort
- Protocol
- ProcessGuid

**DNS Query:**
- Image
- QueryName
- QueryStatus
- ProcessGuid

### 5. Process Correlation
ProcessGuid uniquely identifies a Sysmon process instance.

It is more reliable for process correlation than relying only on PID or executable name because PIDs can be reused.

### 6. Suspicious PowerShell Investigation

PowerShell commands using `-ExecutionPolicy Bypass` require investigation.

This parameter alone does not confirm malicious activity.

A SOC Analyst should examine:
- CommandLine
- ParentImage
- User
- Executable signature
- ProcessGuid
- Related network events
- Surrounding endpoint activity

### 7. SOC Investigation Principles

1. Collect relevant evidence.
2. Identify suspicious indicators.
3. Examine parent and child processes.
4. Correlate related events.
5. Establish an activity timeline.
6. Distinguish confirmed evidence from assumptions.
7. Document findings and limitations.
8. Assign an appropriate incident assessment.

### 8. Key Learning

Absence of a matching Sysmon event does not prove that an activity never occurred.

A suspicious indicator is not automatically proof of malware. Conclusions must be based on available evidence.
