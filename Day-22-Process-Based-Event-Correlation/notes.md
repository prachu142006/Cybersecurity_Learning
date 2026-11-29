# Day 22 – Process-Based Event Correlation

## 1. Objective
To understand how SOC analysts correlate Sysmon process creation events with network connection events using ProcessGuid and ParentProcessGuid.

## 2. Important Sysmon Event IDs

| Event ID | Description |
|---|---|
| 1 | Process Creation |
| 3 | Network Connection |
| 5 | Process Termination |

## 3. Important Process Fields

| Field | Description |
|---|---|
| Image | Executable path of the current process |
| ProcessId | ID of the current process |
| ProcessGuid | Unique identifier of the current process instance |
| ParentImage | Executable path of the parent process |
| ParentProcessId | ID of the parent process |
| ParentProcessGuid | Unique identifier of the parent process instance |
| CommandLine | Command and arguments used to start the process |

## 4. ProcessGuid Correlation

Sysmon assigns a unique ProcessGuid to each process instance.

SOC analysts use ProcessGuid to correlate events belonging to the same process instance.

Example:

- Event ID 1 contains a ParentProcessGuid.
- Event ID 3 contains a ProcessGuid.
- If both GUIDs match, the network connection belongs to the parent process identified in Event ID 1.

This helps analysts understand process relationships and associated network activity.

## 5. Network Connection Investigation

Sysmon Event ID 3 records network connection activity.

Important fields:

| Field | Description |
|---|---|
| Image | Process responsible for the connection |
| Protocol | Network protocol |
| SourceIp | Source IP address |
| DestinationIp | Destination IP address |
| DestinationHostname | Destination hostname |
| DestinationPort | Destination port |
| Initiated | Indicates whether the process initiated the connection |

Port 443 is commonly used for HTTPS communication.

## 6. SOC Investigation Approach

When investigating a potentially suspicious process:

1. Identify the process using Event ID 1.
2. Examine its parent process.
3. Review the command line and execution details.
4. Use ProcessGuid to search for related events.
5. Investigate network activity using Event ID 3.
6. Review destination IP, hostname and port.
7. Correlate available evidence before reaching a conclusion.

## 7. Important SOC Principle

A suspicious process or unusual network connection does not automatically confirm an attack.

SOC analysts must investigate available evidence and avoid making conclusions based on assumptions.
