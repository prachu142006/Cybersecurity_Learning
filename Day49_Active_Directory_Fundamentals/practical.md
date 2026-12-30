# Day 49 – Active Directory Practical Investigation

## Objective

To understand Windows local account management, group memberships, administrative privileges and security auditing.

## Environment

- Operating System: Windows
- Computer Name: PRACHITI
- Network Membership: WORKGROUP
- Logged-in Local Account: prach
- Monitoring Tool: Splunk
- Investigation Tool: Windows Event Viewer

Note: The computer was not joined to an Active Directory domain. Therefore, the practical focused on local Windows accounts and groups rather than an actual Domain Controller.

## Practical 1 – Check Computer Membership

Command/GUI:
- Open `sysdm.cpl`.
- Navigate to Computer Name.

Observation:
- Computer Name: PRACHITI
- Membership: WORKGROUP

Finding:
The computer was not joined to an Active Directory domain.

## Practical 2 – Identify Current User

Command:

```cmd
whoami
```

Observation:

```text
prachiti\prach
```

Finding:
The logged-in account was prach on the local computer PRACHITI.

## Practical 3 – List Local User Accounts

Command:

```cmd
net user
```

Observed accounts:
- Administrator
- DefaultAccount
- Guest
- prach
- WDAGUtilityAccount

Finding:
These were local Windows accounts, not verified domain accounts.

## Practical 4 – Inspect Local User Account

Command:

```cmd
net user prach
```

Important observations:
- Account active: Yes
- Password required: Yes
- Password expires: Never
- Local Group Memberships: Administrators and Users

Finding:
The account prach had local administrator group membership.

## Practical 5 – Investigate Group Membership and UAC

Commands:

```cmd
whoami /groups
```

Normal CMD observations:
- Medium Mandatory Level.
- Administrators group listed as deny-only.
- Users group enabled.

Elevated CMD observations:
- High Mandatory Level.
- Administrators group enabled.

Finding:
The account had administrative group membership, but the normal CMD session used a filtered token. The elevated CMD session had an enabled Administrators group.

## Practical 6 – List Local Groups

Command:

```cmd
net localgroup
```

Important observed groups:
- Administrators
- Users
- Guests
- Event Log Readers
- Remote Management Users
- Hyper-V Administrators
- OpenSSH Users
- IIS_IUSRS

Finding:
The computer had several local security groups used to manage permissions.

## Practical 7 – Investigate Administrators Group

Command:

```cmd
net localgroup Administrators
```

Observed members:
- Administrator
- prach

Finding:
Both accounts were listed as members of the local Administrators group.

## Practical 8 – Investigate Remote Management Users

Command:

```cmd
net localgroup "Remote Management Users"
```

Observation:
The group existed, but no members were listed.

Finding:
No members were displayed in this group at the time of investigation.

## Practical 9 – Investigate Event Log Readers

Command:

```cmd
net localgroup "Event Log Readers"
```

Observed member:

```text
NT SERVICE\Splunkd
```

Finding:
The Splunk service identity was a member of Event Log Readers. This was consistent with the system's Splunk log-collection setup.

## Practical 10 – Investigate Users Group

Command:

```cmd
net localgroup Users
```

Observed members:
- NT AUTHORITY\Authenticated Users
- NT AUTHORITY\INTERACTIVE
- prach

Finding:
The local account prach was also a member of the Users group.

## Practical 11 – Security Event Investigation

Opened:

```text
Event Viewer
→ Windows Logs
→ Security
→ Filter Current Log
```

Filtered Event IDs:

```text
4720,4722,4724,4726,4732,4733
```

Observation:
- Total Security Events displayed: 22,513
- Matching filtered events: 0

Finding:
No matching events were found in the current Security log for the selected Event IDs.

This does not prove that these activities never occurred. Events may be outside the retained log history or may not have been audited.

## Practical 12 – Audit Policy Investigation

Command:

```cmd
auditpol /get /category:*
```

Important observed settings:

| Audit Subcategory | Setting |
|---|---|
| User Account Management | Success |
| Security Group Management | Success |
| Group Membership | No Auditing |
| Process Creation | Success |
| Logon | Success and Failure |
| Kerberos Authentication Service | No Auditing |
| Kerberos Service Ticket Operations | No Auditing |

Finding:
Successful user account management and security group management auditing were enabled.

However, Group Membership auditing and Kerberos-related auditing were disabled in the observed configuration.

## Final SOC Investigation Assessment

### Key Findings

1. The computer was in WORKGROUP, not an Active Directory domain.
2. The account prach was a member of local Administrators and Users groups.
3. The normal CMD session had a filtered administrative token.
4. The elevated CMD session had an enabled Administrators group.
5. NT SERVICE\Splunkd was listed in Event Log Readers.
6. No members were listed in Remote Management Users.
7. No matching account/group events were found in the selected Security log filter.
8. Successful User Account Management and Security Group Management auditing were enabled.

### SOC Analyst Learning

During an account or group membership investigation, check:

- Which account performed the change?
- When did the change occur?
- Which account was added or removed?
- Which security group was modified?
- Was the change authorized?
- Was the activity expected for that user?

### Conclusion

The practical helped develop an understanding of Windows local account management, administrative privileges, group membership and security auditing.

The investigation did not establish any confirmed malicious account or group modification.
