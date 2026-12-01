# SOC Investigation Report

## Project Title
Windows Endpoint Monitoring with Sysmon and Splunk

## 1. Project Overview

This project focused on Windows endpoint monitoring using Sysmon and Splunk Enterprise.

The objective was to collect endpoint telemetry, investigate process and network activities, correlate events and document findings using SOC investigation techniques.

## 2. Objectives

- Monitor Windows process creation and termination.
- Identify network connections.
- Investigate DNS queries.
- Analyze suspicious PowerShell execution.
- Correlate process activity using ProcessGuid.
- Build investigation timelines.
- Distinguish suspicious indicators from confirmed malicious activity.

## 3. Environment and Tools

| Component | Details |
|---|---|
| Operating System | Windows 10 |
| Host | PRACHITI |
| Endpoint Monitoring | Sysmon v15.22 |
| SIEM | Splunk Enterprise 10.6.1.1 |
| Index | main |
| Sourcetype | XmlWinEventLog:Microsoft-Windows-Sysmon/Operational |

## 4. Monitoring Scope

The project monitored:

- Event ID 1 – Process Creation
- Event ID 3 – Network Connection
- Event ID 5 – Process Termination
- Event ID 22 – DNS Query

## 5. Investigation Methodology

The investigation followed these steps:

1. Collect Sysmon events.
2. Search events in Splunk.
3. Extract relevant XML fields.
4. Identify processes and parent-child relationships.
5. Correlate process activity using ProcessGuid.
6. Review network and DNS information.
7. Investigate suspicious commands.
8. Evaluate evidence and document findings.

## 6. Investigation Findings

### 6.1 Process Creation

Splunk returned 5,155 matching events in the captured search.

Process details included executable paths, process IDs, parent processes, command lines and user accounts.

### 6.2 Network Connections

The captured search returned 14,112 matching events.

Visible records included internal Splunk communication using 127.0.0.1.

These records demonstrate why internal application traffic should be distinguished from external network communication.

### 6.3 Process Termination

The captured search returned 11,292 matching events.

Process termination records were reviewed to understand endpoint process lifecycles.

### 6.4 DNS Monitoring

DNS searches returned records containing query names and query status values.

The investigation covered normal application queries and reverse lookup activity.

### 6.5 PowerShell Investigation

The captured search returned 416 matching events.

One investigated command was:

`powershell.exe -ExecutionPolicy Bypass wevtutil um C:\ProgramData\Realtek\RtkLoggingManifest.man`

The parent process was:

`RtkAudUService64.exe`

The Realtek service was launched by Windows `services.exe`.

Additional validation showed:
- The service was installed in Windows.
- Its executable had a valid digital signature.
- The manifest referenced the RtkLogging provider.
- The DellAudio event channel was enabled.

No matching Event ID 3 was found for the investigated PowerShell process.

**Assessment:** The available evidence was consistent with legitimate Realtek audio-service maintenance. The exact reason for the repeated manifest operations was not established.

## 7. Previous Endpoint Investigation

A separate investigation examined an Edge process launched through WhatsApp with a Google Drive URL in its command line.

The user confirmed that the link was sent from their own phone to their own WhatsApp account and opened to submit a Google Form.

The available process evidence was consistent with user-initiated activity.

No matching Event ID 3 was found for that particular Edge ProcessGuid. This does not establish that the process had no network activity.

## 8. Key SOC Learnings

- ProcessGuid is useful for accurate process correlation.
- Parent-child relationships provide execution context.
- Command-line arguments can reveal potentially suspicious behavior.
- ExecutionPolicy Bypass is an investigation indicator, not proof of malware.
- Network and DNS events provide additional investigation context.
- A missing event does not prove that an activity did not occur.
- SOC conclusions must distinguish evidence, inference and uncertainty.

## 9. Investigation Limitations

- Findings are limited to the Sysmon events collected and available in Splunk.
- Some screenshots display only the first 20 results.
- No matching Event ID 3 was found for certain investigated ProcessGuids.
- The exact reason for repeated Realtek manifest operations remains unknown.
- The project does not establish that every endpoint activity was harmless.

## 10. Final Conclusion

The project demonstrated Windows endpoint monitoring and investigation using Sysmon and Splunk.

Process creation, network connections, process termination, DNS queries and PowerShell executions were investigated.

The practical work developed skills in SPL searching, XML field extraction, process correlation, timeline analysis and evidence-based incident assessment.

The investigated Realtek activity was assessed as likely legitimate maintenance, with no confirmed malicious indicators identified in the available evidence.

**Project Outcome:** Windows endpoint monitoring and SOC investigation workflow demonstrated successfully.
