# Day 30 – Basic Detection Engineering Practical

## Objective

Create and test a Splunk detection rule to identify password spraying activity using Windows Security Event ID 4625.

## Lab Environment

- SIEM: Splunk Enterprise 10.6.1.1
- Operating System: Windows 10
- Index: `main`
- Security Sourcetype: `WinEventLog:Security`
- Event ID: 4625
- Test Environment: Localhost

## Practical 1: Identify Failed Login Attempts

### SPL Query

```spl
index=main sourcetype="WinEventLog:Security" EventCode=4625
| head 10
| table _time EventCode Account_Name IpAddress Workstation_Name
```

### Observation

The search returned failed login events involving:
- `PRACHITI$` – Windows machine account.
- `prach` – Local user account.
- Some events had missing or unavailable IP information.

This showed that Event ID 4625 was being collected in Splunk.

## Practical 2: Analyze Failed Login Attempts Within 5 Minutes

### SPL Query

```spl
index=main sourcetype="WinEventLog:Security" EventCode=4625
| bin _time span=5m
| stats count as Failed_Attempts by _time Account_Name
| sort -Failed_Attempts
```

### Observation

Historical logs showed groups with 3 failed attempts in a 5-minute window.

The original threshold of 5 was not reached in those historical results.

## Practical 3: Generate Controlled Failed Login Events

The following PowerShell command was executed on the local Windows machine to generate failed login attempts using different test usernames.

```powershell
1..5 | ForEach-Object {
    $user = "FakeUser$_"
    cmd /c "net use \\localhost\IPC$ /user:$user WrongPassword123"
}
```

### Observation

Splunk recorded failed login events for:

- FakeUser1
- FakeUser2
- FakeUser3
- FakeUser4
- FakeUser5

All attempts originated from the local machine.

The source IP was:

`::1`

This is the IPv6 loopback address, representing localhost.

## Practical 4: Extract Failed Account and Source IP

### SPL Query

```spl
index=main sourcetype="WinEventLog:Security" EventCode=4625 earliest=-1h
| rex field=_raw "(?s)Account For Which Logon Failed:.*?Account Name:\s+(?<Failed_Account>[^\r\n]+)"
| rex field=_raw "Source Network Address:\s+(?<Source_IP>\S+)"
| table _time Failed_Account Source_IP
```

### Observation

The query successfully extracted:
- Failed account names.
- Source IP addresses.
- Event timestamps.

The test accounts appeared with source IP `::1`.

## Practical 5: Create Password Spraying Detection Logic

### SPL Query

```spl
index=main sourcetype="WinEventLog:Security" EventCode=4625 earliest=-1h
| rex field=_raw "(?s)Account For Which Logon Failed:.*?Account Name:\s+(?<Failed_Account>[^\r\n]+)"
| rex field=_raw "Source Network Address:\s+(?<Source_IP>\S+)"
| bin _time span=5m
| stats count as Failed_Attempts dc(Failed_Account) as Unique_Accounts values(Failed_Account) as Accounts by _time Source_IP
| where Failed_Attempts >= 5
| table _time Source_IP Failed_Attempts Unique_Accounts Accounts
```

### Observation

The search returned two matching windows:

| Time Window | Source IP | Failed Attempts | Unique Accounts |
|---|---|---:|---:|
| 15:40 | ::1 | 5 | 5 |
| 15:50 | ::1 | 5 | 5 |

The targeted accounts were FakeUser1 to FakeUser5.

This demonstrated a password-spraying-like pattern in the controlled local lab.

**Note:** These were self-generated test events, not evidence of a real attack.

## Practical 6: Final Detection Rule

The following improved SPL query requires at least 5 failed login attempts against at least 5 unique accounts from the same source IP within a 5-minute window.

```spl
index=main sourcetype="WinEventLog:Security" EventCode=4625 earliest=-5m
| rex field=_raw "(?s)Account For Which Logon Failed:.*?Account Name:\s+(?<Failed_Account>[^\r\n]+)"
| rex field=_raw "Source Network Address:\s+(?<Source_IP>\S+)"
| bin _time span=5m
| stats count as Failed_Attempts dc(Failed_Account) as Unique_Accounts values(Failed_Account) as Accounts by _time Source_IP
| where Failed_Attempts >= 5 AND Unique_Accounts >= 5
```

### Detection Conditions

- Event ID must be 4625.
- At least 5 failed login attempts.
- At least 5 unique targeted accounts.
- Same source IP.
- 5-minute detection window.

## Practical 7: Configure Splunk Alert

### Alert Name

`Password Spraying Detection - 5 Failed Logins`

### Alert Configuration

| Setting | Value |
|---|---|
| Alert Type | Scheduled |
| Trigger Condition | Number of Results |
| Condition | Greater than 0 |
| Trigger | Once |
| Severity | Medium |
| Status | Enabled |

The alert was saved successfully and verified as enabled in Splunk.

## Final Investigation Findings

**Detection Result:** Password-spraying-like activity detected in the controlled local test environment.

**Evidence:**
- Five unique test accounts.
- Five failed login attempts.
- Same source IP: `::1`.
- Events grouped within a 5-minute window.

**Conclusion:**

The detection rule successfully identified the controlled test pattern. The Splunk scheduled alert was created and enabled.

This practical demonstrates how a SOC Analyst can build, test, and configure a detection rule using Windows Security Logs and Splunk.

**Limitation:** The test was performed on localhost using test accounts. It does not represent a confirmed real-world password-spraying attack.
