# Day 23 – SOC Endpoint Incident Investigation Timeline & Evidence Analysis

## Objective
To understand how a SOC Analyst investigates endpoint activity by correlating Sysmon events, examining timestamps, building an event timeline, and distinguishing confirmed evidence from assumptions.

## 1. Event Timeline Analysis
An event timeline arranges security events in chronological order.

It helps analysts understand:
- Which activity happened first.
- Which process initiated another process.
- Whether multiple events are related.
- Whether there are unexplained gaps in activity.

## 2. Evidence Correlation
Event correlation means comparing multiple security events to identify relationships.

In Sysmon investigations, useful fields include:
- `ProcessGuid`
- `ProcessId`
- `Image`
- `ParentProcessGuid`
- `ParentProcessId`
- `ParentImage`
- `UtcTime`

**Important:** ProcessGuid is generally more reliable than PID for identifying a specific Sysmon process instance because PIDs can be reused.

## 3. Important Sysmon Event IDs

| Event ID | Description |
|---|---|
| 1 | Process Creation |
| 3 | Network Connection |
| 5 | Process Termination |
| 22 | DNS Query |

## 4. Evidence vs Assumptions

A SOC Analyst must distinguish between:
- **Evidence:** Information directly supported by logs or verified user information.
- **Assumption:** A conclusion that has not been independently established.

For example, the absence of a matching network event does not prove that no network connection occurred.

## 5. False Positive Analysis
A false positive occurs when legitimate activity is incorrectly identified as malicious.

Before classifying an event as malicious, analysts should investigate:
- Process details and command line.
- Parent-child process relationships.
- Network connections.
- Timestamps and event sequences.
- User activity and business context.

## 6. Incident Classification

Possible investigation outcomes include:
- Confirmed malicious activity.
- Suspicious activity requiring further investigation.
- Likely legitimate activity.
- Insufficient evidence.

## 7. Key SOC Principle

Never classify an activity as malicious based on only one or two indicators. Investigate the available evidence, correlate related events, understand the context, and document limitations before reaching a conclusion.
