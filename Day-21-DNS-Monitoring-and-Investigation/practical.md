
# Day 21 – DNS Monitoring & Investigation Practical

## Objective

To monitor DNS queries using Sysmon Event ID 22 and investigate DNS activity using Event Viewer and Splunk.

## Practical 1: Generate DNS Queries

Commands used in PowerShell:

```powershell
nslookup google.com
nslookup microsoft.com
```

These commands generate DNS lookup requests.

## Practical 2: Investigate Event ID 22

Steps:
1. Open Event Viewer.
2. Navigate to Applications and Services Logs.
3. Open Microsoft → Windows → Sysmon → Operational.
4. Filter the log using Event ID 22.
5. Examine the DNS query details.

Important fields observed:
- QueryName
- QueryStatus
- QueryResults
- Image
- User
- ProcessId

## Practical 3: Investigate Process Details

PowerShell commands used:

```powershell
Get-Process -Id 5468
```

```powershell
Get-CimInstance Win32_Process -Filter "ProcessId=5468" | Select-Object Name, ExecutablePath, ParentProcessId
```

The investigation identified Sysmon64.exe with Process ID 5468.

Its parent process was services.exe with Process ID 1540.

The process relationship was:

services.exe → Sysmon64.exe

The service was also identified as running with automatic startup.

## Practical 4: Investigate DNS Activity in Splunk

Search used:

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" "whatsapp-cdn6-shv-01-bom5.fbcdn.net"
```

The search returned DNS Event ID 22 and network Event ID 3 records.

### Observations

**Event ID 22:**
- QueryStatus: 0
- QueryResults: whatsapp-cdn6-shv-01-bom5.fbcdn.net
- Image: Sysmon64.exe

**Event ID 3:**
- Application: WhatsApp.Root.exe
- Destination hostname: whatsapp-cdn6-shv-01-bom5.fbcdn.net
- Destination port: 443
- Protocol: TCP

Another network record showed msedgewebview2.exe communicating with the same hostname over UDP.

### Investigation Conclusion

The records showed DNS and network activity involving the same hostname.

However, the timestamps and Process IDs were different. Therefore, these exact events could not be confirmed as part of the same activity.

This practical demonstrated how SOC Analysts use DNS monitoring and network connection logs together during investigations.

## Conclusion

Successfully investigated DNS queries using Sysmon Event ID 22 and examined related network activity using Event ID 3. Learned how to identify unusual DNS patterns and correlate security events in Splunk.
