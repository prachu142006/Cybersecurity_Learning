# Day 43 – Incident Response Lifecycle Practical

## Practical 1: Malware Incident Investigation

### Scenario

An employee's computer generated a High Severity alert in the EDR system.

Details:
- Employee: employee01
- Hostname: WORKSTATION-07
- Suspicious file: invoice_update.exe
- Malware execution detected.
- Unknown external IP address observed.
- Other systems are pending investigation.

### Investigation and Response

**1. Incident Identification**

The EDR alert confirmed suspicious malware execution. Therefore, this was treated as a security incident.

**2. Containment**

- Isolate the infected computer from the network.
- Prevent the malware from spreading.
- Investigate the suspicious external IP address.
- Block the IP if confirmed malicious.

**3. Evidence Collection**

Examples of evidence:
- Malware file and SHA256 hash.
- EDR detection logs.
- Process ID and command-line details.
- Network connection details.
- Windows Event Logs.

**4. Eradication**

- Remove malware and malicious files.
- Check for persistence mechanisms.
- Verify that the threat has been removed.

**5. Recovery**

- Restore from a clean backup if required.
- Verify system functionality.
- Reconnect the system safely.
- Increase security monitoring.

**6. Lessons Learned**

Identify the root cause and improve security controls to prevent similar incidents.

---

## Practical 2: Account Compromise Investigation

### Scenario

The company SIEM generated alerts for an employee account.

Details:
- User: employee02
- Multiple failed login attempts.
- A successful login occurred after failed attempts.
- Login originated from an unknown IP address.
- Login occurred at an unusual time.
- Employee confirmed that they did not perform the login.

### Investigation and Response

**1. Incident Identification**

The activity indicated a potential account compromise because multiple failed login attempts were followed by a successful login from an unknown IP address.

**2. Relevant Windows Event IDs**

| Event ID | Description |
|---|---|
| 4625 | Failed login |
| 4624 | Successful login |

**3. Containment**

- Temporarily disable or lock the compromised account according to company policy.
- Reset the account password.
- Revoke active sessions.
- Verify and enforce MFA.
- Investigate the unknown IP and block it if confirmed malicious.

**4. Additional Logs to Investigate**

- Windows Security Logs.
- EDR Detection Logs.
- VPN and Firewall Logs.
- Identity provider sign-in logs.
- MFA authentication logs.

**5. Recovery**

- Verify secure account access.
- Ensure unauthorized sessions are revoked.
- Check for suspicious account changes.
- Increase login activity monitoring.
- Confirm that the employee can access the account securely.

**6. Root Cause Analysis**

Identify whether the compromise occurred because of:
- Phishing.
- Password reuse.
- Brute-force attacks.
- Password spraying.
- Weak authentication controls.

### Conclusion

Incident Response Lifecycle helps SOC analysts investigate security incidents systematically, contain threats, remove malicious activity, restore normal operations, and prevent future incidents.
