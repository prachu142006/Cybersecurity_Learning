# Day 29 – Threat Hunting Fundamentals

## 1. What is Threat Hunting?

Threat Hunting is a proactive security process in which SOC Analysts actively search for hidden threats and suspicious activities that may not have been detected by security tools.

An analyst does not wait for an alert. Instead, the analyst searches logs and investigates suspicious behaviour.

## 2. Reactive vs Proactive Security

**Reactive Security:** Investigating an alert after a security tool detects suspicious activity.

**Proactive Security:** Actively searching for threats without waiting for an alert.

## 3. What is a Hypothesis?

A hypothesis is an assumption made before starting an investigation. It is tested using available evidence.

Example:

A PowerShell process may be executing suspicious commands or connecting to an unknown external IP.

The analyst investigates process creation, command lines and network events to verify the hypothesis.

## 4. Threat Hunting Process

1. Create a hypothesis.
2. Identify relevant data sources.
3. Search for suspicious activities.
4. Correlate related events.
5. Analyse evidence and reach a conclusion.

## 5. Important Threat Hunting Terms

- **Evidence:** Information collected during an investigation.
- **Data Source:** A source containing security logs, such as Windows Event Logs or Sysmon.
- **Event Correlation:** Connecting related events to understand an activity.
- **False Positive:** Legitimate activity incorrectly identified as suspicious.
- **Inconclusive:** Available evidence is insufficient to reach a definite conclusion.

## 6. Important Sysmon Event IDs

### Event ID 1 – Process Creation
Records when a process starts.

Useful fields:
- Image
- CommandLine
- ParentImage
- ProcessId
- User

### Event ID 3 – Network Connection
Records network connections initiated by processes.

Useful fields:
- Image
- SourceIp
- DestinationIp
- DestinationPort
- Protocol

### Event ID 11 – File Creation
Records when a file is created.

Useful fields:
- Image
- TargetFilename
- ProcessGuid

### Event ID 22 – DNS Query
Records DNS queries made by processes.

### Event ID 4104 – PowerShell Script Block Logging
Records PowerShell script block activity when the relevant logging is enabled.

## 7. Suspicious PowerShell Indicators

Examples of potentially suspicious PowerShell arguments and commands:

- `-EncodedCommand`
- `-ExecutionPolicy Bypass`
- `DownloadString`
- `FromBase64String`
- `Invoke-Expression`
- `IEX`

These indicators do not automatically prove malicious activity. Analysts must investigate the process context, parent process, command line, signature and related events.

## 8. MITRE ATT&CK

**Technique:** T1059.001 – PowerShell

This technique describes the abuse of PowerShell for executing commands and scripts.

## 9. SOC Analyst Investigation Approach

When investigating suspicious PowerShell activity:

1. Identify the PowerShell executable.
2. Examine the command line.
3. Identify the parent process.
4. Check the executing user.
5. Review network connections using Event ID 3.
6. Review file creation using Event ID 11.
7. Correlate events using ProcessGuid and timestamps.
8. Classify the activity based on available evidence.

## 10. Key Learning

A suspicious command or process is not automatically malware.

SOC Analysts must investigate context, correlate evidence and avoid making conclusions based on a single indicator.
