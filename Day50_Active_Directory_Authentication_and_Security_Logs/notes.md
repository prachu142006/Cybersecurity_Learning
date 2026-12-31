# Day 50 – Active Directory Authentication & Security Logs

## 1. Authentication

Authentication is the process of verifying a user's identity.

Example: Entering a correct username and password to log in.

Authorization determines what resources an authenticated user can access.

Encryption protects information by converting readable data into an unreadable format.

## 2. Kerberos vs NTLM

### Kerberos
- Ticket-based authentication protocol.
- Uses Key Distribution Center (KDC).
- Uses Ticket Granting Ticket (TGT).
- Uses Service Tickets to access services.
- Preferred authentication protocol in Active Directory environments.

Common attacks:
- Kerberoasting
- Golden Ticket
- Pass-the-Ticket

### NTLM
- Challenge-response authentication protocol.
- Older Windows authentication mechanism.
- Used for compatibility and certain authentication scenarios.

Common attacks:
- Pass-the-Hash
- NTLM Relay

## 3. Important Windows Authentication Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Logoff |
| 4647 | User initiated logoff |
| 4648 | Explicit credentials used |
| 4672 | Special privileges assigned |
| 4740 | Account locked out |
| 4768 | Kerberos TGT requested |
| 4769 | Kerberos service ticket requested |
| 4771 | Kerberos pre-authentication failed |
| 4776 | NTLM credential validation |
| 4778 | RDP session reconnected |
| 4779 | RDP session disconnected |
| 4732 | Member added to local security group |
| 4733 | Member removed from local security group |

## 4. Windows Logon Types

| Logon Type | Meaning |
|---|---|
| 2 | Interactive logon |
| 3 | Network logon |
| 4 | Batch logon |
| 5 | Service logon |
| 7 | Unlock workstation |
| 10 | Remote Interactive (RDP) |
| 11 | Cached Interactive |

## 5. Event ID 4624 – Successful Logon

Generated when a logon session is successfully created.

Important fields:
- Account Name
- Logon Type
- Logon ID
- Process Name
- Source Network Address
- Authentication Package

Logon ID can be used to correlate authentication events.

## 6. Event ID 4625 – Failed Logon

Generated when an authentication attempt fails.

Important fields:
- Target Account
- Failure Reason
- Status
- SubStatus
- Logon Type
- Caller Process
- Source Network Address

### Error Codes Observed

`0xC000006D` – STATUS_LOGON_FAILURE.

`0xC0000380` – STATUS_SMARTCARD_WRONG_PIN.

The specific substatus indicates an incorrect PIN was presented to a smart card. The exact triggering action should not be assumed without additional evidence.

## 7. Event ID 4648 – Explicit Credentials

Generated when a process attempts to log on using explicitly supplied credentials.

Common scenarios:
- Run as
- Scheduled tasks
- Services
- Applications using explicit credentials

An Event ID 4648 does not automatically indicate malicious activity.

## 8. Event ID 4672 – Special Privileges

Generated when special privileges are assigned to a new logon session.

Important privileges:

- SeAssignPrimaryTokenPrivilege
- SeAuditPrivilege
- SeImpersonatePrivilege

These privileges can be legitimate for Windows system components and administrative processes.

## 9. Process Correlation

Sysmon Event ID 1 records process creation.

Important fields:
- ProcessId
- ProcessGuid
- Image
- CommandLine
- ParentProcessId
- ParentProcessGuid
- User
- Hashes

Process GUID is useful for identifying a specific process instance and correlating parent-child relationships.

## 10. Brute-Force Detection

A possible brute-force pattern includes:
- Multiple failed logins.
- Repeated attempts against the same account.
- Same source IP.
- Short time interval.
- Successful login following multiple failures.

A successful login after repeated failures requires further investigation. It does not automatically prove account compromise.

## 11. SOC Investigation Principles

1. Identify the affected account.
2. Examine the source IP.
3. Check authentication timestamps.
4. Correlate successful and failed logons.
5. Investigate related processes.
6. Check for suspicious activity after successful authentication.
7. Preserve evidence.
8. Document findings and limitations.

## 12. Important Learning

- One failed login does not prove brute-force activity.
- SYSTEM and service account activity can be legitimate.
- Missing events do not prove an activity never happened.
- Correlation does not automatically prove causation.
- Always distinguish observed evidence from assumptions.
- 
