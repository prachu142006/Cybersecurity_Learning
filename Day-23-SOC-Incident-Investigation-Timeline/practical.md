# Day 23 – SOC Endpoint Incident Investigation Timeline & Evidence Analysis

## 1. Objective
To investigate a Windows endpoint activity using Sysmon logs collected in Splunk, correlate process events, construct a timeline, and determine whether the observed activity was suspicious or legitimate.

## 2. Environment

| Component | Details |
|---|---|
| Operating System | Windows 10 |
| SIEM | Splunk Enterprise 10.6.1.1 |
| Monitoring Tool | Sysmon v15.22 |
| Log Source | Microsoft-Windows-Sysmon/Operational |
| Index | main |
| Sourcetype | XmlWinEventLog:Microsoft-Windows-Sysmon/Operational |

## 3. Investigation Scenario

The investigation focused on Microsoft Edge being launched by WhatsApp and opening a Google Drive document URL.

The objective was to determine the process relationship, examine available network evidence, and understand whether the activity represented a security incident.

## 4. Evidence Collected

### Evidence 1 – WhatsApp Network Connection

- Event ID: 3
- Process: WhatsApp.Root.exe
- Process ID: 17840
- Protocol: TCP
- Destination Port: 443
- Destination Hostname: whatsapp-cdn6-shv-01-bom2.fbcdn.net
- Timestamp: 2026-11-27 12:18:20.310 UTC

This event recorded a network connection associated with WhatsApp.

### Evidence 2 – Microsoft Edge Process Creation

- Event ID: 1
- Process: msedge.exe
- Process ID: 27724
- Parent Process: WhatsApp.Root.exe
- Parent Process ID: 17840
- CommandLine: Contained a Google Drive document URL.
- Timestamp: 2026-11-27 12:32:36.725 UTC

The ParentImage and ParentProcessGuid fields established the relationship between the WhatsApp process and the Edge process.

### Evidence 3 – Microsoft Edge Process Termination

- Event ID: 5
- Process: msedge.exe
- Process ID: 27724
- ProcessGuid: Same as the investigated Edge process.
- Timestamp: 2026-11-27 12:32:36.786 UTC

This event confirmed termination of that particular Edge process instance. It did not establish that the entire Edge browser was closed.

### Evidence 4 – Network Event Correlation

A search using the investigated Edge ProcessGuid did not return a matching Event ID 3.

Therefore, no matching network connection event was found in the available logs for that process instance.

This does not prove that Edge never made a network connection.

## 5. Event Timeline

| Time (UTC) | Event | Process |
|---|---|---|
| 12:18:20.310 | Network Connection (ID 3) | WhatsApp.Root.exe |
| 12:32:36.725 | Process Creation (ID 1) | msedge.exe |
| 12:32:36.786 | Process Termination (ID 5) | msedge.exe |

The WhatsApp network event occurred approximately 14 minutes and 16 seconds before the Edge process creation event.

The timeline establishes the sequence of events, but does not independently prove that the earlier network connection caused the later Edge launch.

## 6. User Context Verification

During the investigation, the user confirmed:

1. The Google Drive link was sent from their own phone to their own WhatsApp number.
2. The link was opened on the laptop to check the document for Google Form submission.
3. The Google Form was successfully completed and submitted.

This user-provided context supported the interpretation that the activity was expected and user-initiated.

## 7. Investigation Limitations

- No matching Event ID 3 was found for the investigated Edge ProcessGuid.
- The actual contents and safety of the Google Drive document were not independently verified through Sysmon logs.
- The Google Form submission was confirmed by the user, not independently established by the investigated endpoint events.
- The available evidence does not establish a confirmed security incident.

## 8. Final SOC Assessment

**Classification: Likely Legitimate Activity – No Confirmed Malicious Indicators**

The observed WhatsApp-to-Edge process relationship and Google Drive URL were consistent with the user's explanation of the activity.

No confirmed malicious indicators were established from the investigated evidence.

The investigation therefore did not classify this activity as a confirmed malware attack or data breach.

## 9. Skills Practiced

- Sysmon Event ID analysis.
- ProcessGuid-based event correlation.
- Parent-child process investigation.
- Event timeline construction.
- Network event investigation.
- Evidence validation.
- False positive analysis.
- SOC incident classification.
- Investigation limitation documentation.

## 10. Conclusion

This practical demonstrated how a SOC Analyst investigates endpoint activity using multiple Sysmon events and user context.

The investigation highlighted the importance of correlating evidence, maintaining an accurate timeline, avoiding unsupported assumptions, and making incident classifications based on verified information.
