# Day 47 – Hypothesis-Based Threat Hunting Practical

## 1. Objective

To investigate whether Microsoft Word is launching PowerShell unexpectedly by analyzing Sysmon process creation events in Splunk.

## 2. Lab Environment

- Operating System: Windows
- SIEM: Splunk
- Log Source: Sysmon Operational
- Index: main
- Host: PRACHITI
- Event Investigated: Sysmon Event ID 1

## 3. Hypothesis

"Microsoft Word may be launching PowerShell unexpectedly."

Expected evidence:
- WINWORD.EXE as ParentImage.
- powershell.exe as Image.
- Suspicious command-line arguments.
- Related network or file activity.

## 4. Practical Investigation

### Step 1: Search Recent Process Creation Events

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
"<EventID>1</EventID>"
| table _time _raw
| sort - _time
| head 20
```

Purpose:
To inspect recent Sysmon process creation events.

Observation:
The returned records included Splunk-related processes.

### Step 2: Search for Word and PowerShell Together

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
"<EventID>1</EventID>"
"WINWORD.EXE"
"powershell.exe"
| table _time _raw
| sort - _time
```

Observation:
No matching event was found in the searched data and time range.

This does not prove that such activity never occurred.

### Step 3: Investigate CMD and PowerShell Relationships

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
"<EventID>1</EventID>"
"cmd.exe"
"powershell.exe"
| table _time _raw
| sort - _time
| head 20
```

Observations:

- Some CMD processes were launched by PowerShell through VS Code's shell integration.
- One command activated a Django virtual environment.
- Other records showed repeated `net use` attempts with fake usernames and an incorrect password.

Important:
These events showed PowerShell as the parent process and CMD as the child process. They did not show CMD launching PowerShell.

### Step 4: Investigate PowerShell Processes

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
"<EventID>1</EventID>"
"powershell.exe"
| table _time _raw
| sort - _time
| head 20
```

Observation:

Some records showed:

- Image: splunk-powershell.exe
- ParentImage: splunkd.exe
- User: NT SERVICE\Splunkd

These processes were consistent with Splunk service-related activity.

### Step 5: Search Windows PowerShell Activity

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
"<EventID>1</EventID>"
"WindowsPowerShell"
| table _time _raw
| sort - _time
| head 15
```

Observations:

Two important types of activity were identified.

**A. Windows Compatibility Telemetry**

- Parent process: CompatTelRunner.exe
- Child process: powershell.exe
- User: NT AUTHORITY\SYSTEM
- Command: `Write-Host 'Final result: 1'`

This was consistent with a Windows compatibility telemetry task.

**B. Realtek Audio Service**

- Parent process: RtkAudUService64.exe
- Child process: powershell.exe
- User: NT AUTHORITY\SYSTEM
- Command lines included `wevtutil im`, `wevtutil um` and `New-EventLog`.
- Some commands used `-ExecutionPolicy Bypass`.

The ExecutionPolicy Bypass option required further investigation because it can also be used in malicious activity.

### Step 6: Investigate the Realtek Executable

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
"<EventID>1</EventID>"
"RtkAudUService64.exe"
| table _time _raw
| sort - _time
| head 15
```

Observations:

- Executable: RtkAudUService64.exe
- Company: Realtek Semiconductor
- Product: Realtek HD Audio Universal Service
- Version: 1.1.801.1
- Parent process included services.exe.
- The executable was also observed running under SYSTEM and the logged-in user.

Recorded SHA256:

`C546B224A6281614CCD0D9BC66D6A2802B3C43FA5385727F1E5F51F3BD1760BB`

The same hash appeared in the Sysmon process creation record.

### Step 7: Verify the Digital Signature

PowerShell command:

```powershell
Get-AuthenticodeSignature "C:\Windows\System32\DriverStore\FileRepository\realtekservice.inf_amd64_d4e2f40b8460b254\RtkAudUService64.exe" | Format-List Status,StatusMessage,SignerCertificate
```

Result:

- Status: Valid
- StatusMessage: Signature verified.
- Signer: Microsoft Windows Hardware Compatibility Publisher

The certificate displayed an expiry date of 11 November 2026. Authenticode nevertheless reported the signature as Valid. The timestamp and certificate-chain details were not separately investigated.

### Step 8: Verify the SHA256 Hash

PowerShell command:

```powershell
Get-FileHash "C:\Windows\System32\DriverStore\FileRepository\realtekservice.inf_amd64_d4e2f40b8460b254\RtkAudUService64.exe" -Algorithm SHA256
```

Result:

`C546B224A6281614CCD0D9BC66D6A2802B3C43FA5385727F1E5F51F3BD1760BB`

The hash matched the SHA256 value recorded in Sysmon.

## 5. Investigation Findings

| Investigation | Observation |
|---|---|
| Word launching PowerShell | No matching event found in the searched data |
| CMD and PowerShell | CMD was observed as a child of PowerShell |
| Splunk PowerShell activity | Splunk-related helper processes observed |
| Windows telemetry | PowerShell launched by CompatTelRunner.exe |
| Realtek activity | Realtek service launched PowerShell |
| ExecutionPolicy Bypass | Observed in Realtek-related commands |
| Digital signature | Authenticode reported Valid |
| SHA256 verification | On-disk hash matched Sysmon hash |

## 6. Final Conclusion

The original hypothesis that Microsoft Word was launching PowerShell unexpectedly was not supported by the available search results.

During the investigation, PowerShell activity associated with Splunk, Windows compatibility telemetry and the Realtek audio service was observed.

The Realtek executable's digital signature was reported as Valid, and its on-disk SHA256 hash matched the hash recorded by Sysmon.

The Realtek activity was consistent with driver-related event-log configuration. However, the use of ExecutionPolicy Bypass was treated as an indicator requiring investigation, not as proof of malicious activity.

No confirmed malicious activity was established during this investigation.

This conclusion is limited to the available logs and searched time range. It does not guarantee that the entire system is free from threats.

## 7. Skills Practiced

- Splunk SPL searches
- Sysmon Event ID 1 investigation
- Parent-child process analysis
- PowerShell investigation
- Command-line analysis
- Digital signature verification
- SHA256 hash verification
- Evidence correlation
- False-positive analysis
- SOC investigation documentation
