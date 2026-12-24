# Day 45 – Incident Documentation Practicals

## Practical 1: Unusual File Access Investigation

### Scenario

A SIEM alert detected unusual access to a confidential finance file.

**Alert Details:**

- Alert ID: ALT-2026-210
- Hostname: FINANCE-PC-05
- Username: finance_user
- Severity: Medium
- File: salary_records.xlsx
- File Location: D:\Finance\Confidential\
- Access Time: 11:45 PM

### Additional Information

- The user normally accesses the file during office hours.
- The file was accessed at 11:45 PM.
- The user denied accessing the file.
- No file modification was confirmed.
- External file transfer was not confirmed.

### Evidence Collected

- Alert ID and alert details.
- Username and hostname.
- File name and file location.
- File access timestamp.
- Employee confirmation.

### Investigation Findings

- Confidential file access occurred outside normal working hours.
- The employee denied performing the activity.
- The activity is considered suspicious.
- Data exfiltration has not been confirmed.

### Potential Impact

Confidential salary information may have been exposed to unauthorized access. However, data theft has not been confirmed.

### Recommended Investigation

- Review file access and modification logs.
- Investigate endpoint activity.
- Check USB device connection history.
- Review user account activity.
- Examine network logs for possible file transfers.

### Conclusion

The activity is classified as suspicious file access with possible unauthorized access. Further investigation is required to determine whether sensitive information was transferred.

---

## Practical 2: SOC Shift Handover

### Scenario

A High-severity alert detected suspicious PowerShell activity.

**Incident Details:**

- Incident ID: INC-2026-315
- Hostname: HR-PC-08
- Username: hr_employee
- Alert: Suspicious PowerShell Activity
- Severity: High

### Investigation Completed

- Parent process information is available.
- Endpoint logs have been collected.

### Pending Investigation

- Obtain user confirmation.
- Analyse PowerShell command-line activity.
- Review collected endpoint logs.
- Obtain senior analyst review regarding endpoint isolation.

### Handover Notes

**Incident Summary:**

Suspicious PowerShell activity was detected on HR-PC-08 for user hr_employee.

**Investigation Completed:**

- Parent process information identified.
- Endpoint logs collected.

**Pending Investigation:**

- User confirmation.
- PowerShell command-line analysis.
- Detailed endpoint log review.
- Senior analyst review for isolation decision.

**Next Shift Actions:**

- Contact the user.
- Investigate PowerShell command and parent process.
- Review endpoint logs.
- Escalate to the senior analyst.

**Current Status:** Open – Under Investigation.

---

## Practical 3: Final SOC Investigation Assessment

### Scenario: Multiple Security Alerts

A SOC Analyst receives multiple alerts involving one employee account.

**Incident Details:**

- Employee: finance_user
- Hostname: FINANCE-PC-05
- File: salary_records.xlsx
- Severity: High

### Alerts

1. Multiple failed login attempts.
2. Successful login from an unknown IP.
3. Confidential file accessed at an unusual time.
4. Employee denied login and file access.

### Investigation Observations

- Windows Event ID 4625: Multiple failed login attempts.
- Windows Event ID 4624: Successful login.
- Unknown source IP identified.
- Confidential file accessed at an unusual time.
- File modification was not confirmed.
- Data transfer was not confirmed.

### Investigation Findings

- Suspicious authentication activity was observed.
- Successful login followed multiple failed attempts.
- Confidential file was accessed at an unusual time.
- Employee denied performing the activity.
- Possible unauthorized account access is suspected.
- Data exfiltration has not been confirmed.

### Potential Impact

Confidential financial information may have been exposed to unauthorized access. However, no confirmed evidence of data theft or modification is currently available.

### Recommended Containment

- Restrict the affected account.
- Reset the password.
- Revoke active sessions.
- Investigate the suspicious source IP.
- Preserve authentication and endpoint logs.
- Investigate possible unauthorized file transfers.

### Incident Closure Requirements

Before closing the incident:

- Verify account security.
- Review suspicious login activity.
- Investigate file access and possible transfers.
- Confirm recovery activities.
- Verify no further suspicious activity.
- Complete incident documentation.
- Obtain required approval.

### Final Conclusion

The incident is classified as suspected account compromise with possible unauthorized access to confidential financial information. Further investigation is required to determine the full impact.

**Current Status:** Open – Under Investigation.
