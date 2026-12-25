# Day 46 – Threat Hunting Practical

## Practical: PowerShell Process and Network Investigation Using Splunk

### 1. Objective

To investigate PowerShell activity using Sysmon logs and correlate process creation, DNS queries, and network connections.

### 2. Lab Environment

- SIEM: Splunk
- Operating System: Windows
- Log Source: Sysmon Operational
- Index: main
- Host: PRACHITI

### 3. Identify Available Log Sources

Splunk Query:

```spl
index=main
| stats count by sourcetype source host
```

Identified log sources:

- WinEventLog:Security
- XmlWinEventLog:Microsoft-Windows-Sysmon/Operational

### 4. Identify PowerShell Process Creation

Sysmon Event ID 1 was investigated to identify PowerShell process creation.

Important observations:

- Process: powershell.exe
- Process ID: 19080
- User: PRACHITI\prach
- Parent Process: VS Code
- Parent Image: Code.exe
- Current Directory: CyberShield project folder
- Integrity Level: Medium

The command line contained a VS Code shell integration script.

### 5. Investigate DNS Query – Event ID 22

The DNS query was correlated using the PowerShell ProcessGuid.

Observed details:

- Query Name: oneocsp.microsoft.com
- Query Status: 0
- Query Result included: a-0003.a-msedge.net
- Process: powershell.exe
- Process ID: 19080

QueryStatus 0 indicated successful DNS resolution.

### 6. Investigate Network Connection – Event ID 3

The network connection was correlated with the same ProcessGuid.

Observed details:

- Process: powershell.exe
- Protocol: TCP
- Destination Hostname: a-0003.a-msedge.net
- Destination Port: 80
- Destination Port Name: HTTP
- Initiated: True
- User: PRACHITI\prach

### 7. Correlate Events Using ProcessGuid

The following ProcessGuid was used:

```text
{b44c75ae-871d-6b2a-c001-00000000e600}
```

Splunk Query:

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
"{b44c75ae-871d-6b2a-c001-00000000e600}"
| table _time _raw
| sort _time
```

The query returned 18 events.

The investigation identified:

| Activity | Event ID |
|---|---|
| PowerShell process creation | 1 |
| DNS query | 22 |
| Network connection | 3 |
| PowerShell termination | 5 |

Additional child processes were associated with Git operations, including:

- git status
- git init
- git add
- git commit
- git remote
- git rm

These activities were consistent with Git operations in the CyberShield project folder.

### 8. Investigation Timeline

| Activity | Local Time |
|---|---|
| PowerShell started | 19:50:13 |
| DNS query performed | 19:53:33 |
| Network connection established | 19:53:33 |
| Git operations observed | 20:16 onwards |
| PowerShell terminated | 20:41:16 |

### 9. Investigation Findings

1. PowerShell was launched by VS Code.
2. The command line contained a VS Code shell integration script.
3. DNS query was made for oneocsp.microsoft.com.
4. A network connection was established with a-0003.a-msedge.net.
5. Git commands were executed as child processes.
6. ProcessGuid helped correlate related events.
7. PID alone was not sufficient because Windows can reuse process IDs.

### 10. Final Investigation Conclusion

No confirmed malicious activity was identified in the available evidence.

The observed PowerShell activity appeared consistent with normal VS Code integrated terminal usage and Git operations in the CyberShield project folder.

However, this conclusion is limited to the available logs. It does not guarantee that the entire system is completely safe.

### 11. Learning Outcomes

- Practiced threat hunting using Splunk.
- Investigated PowerShell process creation.
- Analyzed Sysmon Event IDs 1, 3, and 22.
- Correlated process, DNS, and network events.
- Understood ProcessGuid and PID reuse.
- Created an investigation timeline.
- Prepared an evidence-based investigation conclusion.
