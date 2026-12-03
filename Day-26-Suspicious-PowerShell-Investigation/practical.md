# Day 26 – Suspicious PowerShell Activity Investigation

## 1. Objective

To investigate suspicious PowerShell activity using Windows Security Logs, Sysmon and Splunk.

The objective was to identify suspicious commands, examine process activity, correlate DNS and network events, and understand the SOC investigation process.

## 2. Lab Environment

- Operating System: Windows 10
- Hostname: PRACHITI
- SIEM: Splunk Enterprise 10.6.1.1
- Endpoint Monitoring: Sysmon v15.22
- Index: main
- Log Source: Windows Security and Sysmon Operational Logs

## 3. PowerShell Activity Search

SPL Query:

```spl
index=main "powershell.exe"
```

Purpose:
To search for PowerShell-related activity in collected logs.

## 4. EncodedCommand Investigation

SPL Query:

```spl
index=main "EncodedCommand"
```

Result:
No matching events were found.

Interpretation:
No matching EncodedCommand activity was identified in the available indexed logs. This does not prove that such activity never occurred.

## 5. Process Creation Investigation

Windows Security Event ID 4688 was used to investigate process creation.

The investigation identified PowerShell launching:

- Sysmon64.exe with the `-s` argument.
- Sysmon64.exe with configuration-related `-c` arguments.
- Notepad.exe.

The creator process was:

`C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`

Creator Process ID:

`0x2a9c` (decimal 10908)

The original PowerShell process creation event was not identified in the available evidence.

## 6. DNS Investigation

Sysmon Event ID 22 was investigated.

Observed DNS domain:

`example.org`

QueryStatus 0 indicated successful DNS resolution.

The DNS results included:

- 2606:4700:8d76:6c5e:b142:49a:525:2b85
- 172.66.157.237
- 104.20.26.136

Another DNS event showed QueryStatus 1460, indicating a timeout.

## 7. Network Connection Investigation

Sysmon Event ID 3 was investigated.

Observed details:

- Process: powershell.exe
- Process ID: 10908
- Destination IP: 2606:4700:8d76:6c5e:b142:49a:525:2b85
- Destination Port: 443

The destination IP matched an address returned by the DNS query for example.org.

Port 443 is commonly used for HTTPS communication. The connection alone does not establish whether the activity was malicious or safe.

## 8. Process Termination Investigation

Sysmon Event ID 5 was found for the same ProcessGuid.

This helped establish that the investigated PowerShell process eventually terminated.

## 9. Evidence Correlation

The following events were correlated using ProcessGuid:

- Event ID 22 – DNS Query
- Event ID 3 – Network Connection
- Event ID 22 – DNS Query
- Event ID 5 – Process Termination

ProcessGuid:

`{b44c75ae-d24d-6b06-2c11-00000000a500}`

The original process creation event was not available in the identified evidence.

## 10. Investigation Findings

- PowerShell launched Sysmon configuration-related processes.
- PowerShell launched Notepad.
- DNS resolution for example.org was observed.
- A network connection to port 443 was recorded.
- The corresponding process termination event was found.
- No matching EncodedCommand event was found.
- The original PowerShell launch command and parent process could not be established.

## 11. Final SOC Classification

**Classification: Suspicious Activity – Inconclusive**

The investigation identified PowerShell process activity, DNS queries and an external network connection.

Some activity appeared consistent with Sysmon configuration and testing. However, the original PowerShell process creation event was missing.

Therefore, the available evidence was insufficient to confirm either malicious activity or completely benign activity.

## 12. Recommended SOC Actions

1. Preserve the available logs.
2. Review PowerShell Operational Event ID 4104 if logging is enabled.
3. Verify the destination IP and domain.
4. Review endpoint security alerts.
5. Escalate if unexplained activity remains.

## 13. Conclusion

This practical demonstrated how SOC analysts investigate suspicious PowerShell activity using Splunk, Windows Security Logs and Sysmon.

It also demonstrated the importance of process correlation, DNS monitoring, network investigation and evidence-based incident classification.
