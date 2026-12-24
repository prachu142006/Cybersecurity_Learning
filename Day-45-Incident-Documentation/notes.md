# Day 45 – Incident Documentation

## 1. What is Incident Documentation?

Incident documentation is the process of recording security incidents, investigation details, collected evidence, findings, impact, and response actions.

### Importance
- Maintains investigation history.
- Helps in communication between SOC analysts.
- Preserves evidence.
- Supports incident tracking and accountability.
- Helps prevent similar incidents in the future.

## 2. Incident Report Components

A professional SOC incident report contains:

1. Incident ID
2. Incident Title
3. Severity
4. Affected User and Hostname
5. Incident Description
6. Evidence Collected
7. Investigation Findings
8. Potential Impact
9. Actions Taken
10. Recommended Next Steps
11. Current Status

## 3. Evidence vs Findings

**Evidence:** Information collected during an investigation.

Examples:
- Windows Event ID 4625 logs.
- Windows Event ID 4624 logs.
- Source IP address.
- File access timestamps.
- Employee confirmation.

**Findings:** Observations or conclusions based on collected evidence.

Examples:
- Multiple failed login attempts were observed.
- Successful login occurred after failed attempts.
- Confidential file was accessed at an unusual time.
- Employee denied performing the activity.

## 4. Incident Timeline

An incident timeline records events in chronological order.

It helps analysts understand:
- When suspicious activity started.
- When the incident was detected.
- When investigation began.
- When containment actions were performed.

Only verified timestamps should be documented. Analysts should never guess missing timestamps.

## 5. Impact Assessment

Impact assessment identifies possible damage caused by a security incident.

### CIA Triad

**Confidentiality:** Unauthorized access to sensitive information.

**Integrity:** Unauthorized modification or deletion of information.

**Availability:** Disruption or unavailability of systems and services.

Potential impact must be distinguished from confirmed damage.

Example:

Confidential information may have been exposed, but data exfiltration has not been confirmed.

## 6. Incident Handover Notes

Handover notes transfer investigation information from one SOC analyst or shift to another.

Important components:

1. Incident Summary
2. Investigation Completed
3. Pending Investigation
4. Next Shift Actions
5. Current Status

Handover notes help the next analyst continue the investigation without starting from zero.

## 7. Incident Status

**Open – Under Investigation:** Investigation is ongoing.

**Contained:** Immediate spread or unauthorized activity has been restricted.

**Resolved:** Required response and recovery activities have been completed.

**Closed:** Investigation and required documentation have been completed according to organizational policy.

## 8. Incident Closure Checklist

Before closing an incident, verify:

- Unauthorized activity has been contained.
- Required evidence has been preserved.
- Investigation has been completed.
- Potential data access or exfiltration has been investigated.
- Recovery has been verified.
- No further suspicious activity is observed.
- Incident report is complete.
- Required approvals have been obtained.

## 9. Important SOC Principles

- Do not declare an incident confirmed without sufficient evidence.
- Suspicious activity does not always mean confirmed compromise.
- File access does not automatically mean data theft.
- Preserve evidence before taking actions that may destroy it.
- Document every important investigation and response action.
- Keep potential impact separate from confirmed impact.

## Conclusion

Incident documentation is an essential SOC responsibility. It helps analysts maintain investigation records, communicate findings, transfer incidents between shifts, and ensure proper incident closure.
