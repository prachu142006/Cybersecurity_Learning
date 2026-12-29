# Day 48 – MITRE ATT&CK Practical Investigation

## 1. Objective

To investigate PowerShell execution through Windows Sysmon logs and map the observed behaviour to MITRE ATT&CK.

## 2. Environment

- Operating System: Windows
- Monitoring Tool: Splunk
- Log Source: Sysmon Operational
- Index: main
- Host: PRACHITI

## 3. Investigation

### Step 1 – Search for Realtek Process

Splunk query:

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" "<EventID>1</EventID>" "RtkAudUService64.exe"
| table _time _raw
```

Observed:
- Process: RtkAudUService64.exe
- Company: Realtek Semiconductor
- Parent process: services.exe
- User: NT AUTHORITY\SYSTEM

### Step 2 – Identify PowerShell Execution

Observed PowerShell commands:

```text
powershell.exe -ExecutionPolicy Bypass wevtutil im C:\ProgramData\Realtek\RtkLoggingManifest.man

powershell.exe -ExecutionPolicy Bypass wevtutil um C:\ProgramData\Realtek\RtkLoggingManifest.man

powershell.exe -ExecutionPolicy Bypass New-EventLog -Source RtkLogging -LogName Realtek
```

These commands were launched by the Realtek service.

### Step 3 – Parent Process Investigation

Observed process chain:

```text
services.exe
     |
     └── RtkAudUService64.exe
               |
               └── powershell.exe
```

### Step 4 – Service Configuration

Checked Windows Services.

Observed:

- Service Name: RtkAudioUniversalService
- Startup Type: Automatic
- Executable: RtkAudUService64.exe
- Location: Windows DriverStore FileRepository

### Step 5 – Additional Checks

- Sysmon Event ID 12 search: No matching result.
- Security Event ID 4697 search: No matching result.

These searches did not provide additional service installation or registry-change evidence.

## 4. MITRE ATT&CK Mapping

| Observed Behaviour | MITRE ATT&CK |
|---|---|
| PowerShell execution | T1059.001 |
| Windows service startup | No malicious service technique established |
| Event logging configuration | Observed command behaviour |

T1059.001 – Command and Scripting Interpreter: PowerShell.

## 5. Final Assessment

The observed PowerShell activity was launched by the Realtek Audio Universal Service.

The commands were related to event logging configuration.

The activity appears consistent with legitimate Realtek service operations based on the available evidence.

However, this investigation does not independently prove that the entire system is clean.

No confirmed malicious activity was established.

## 6. Hypothetical SOC Assessment

Scenario:

Microsoft Word launches PowerShell with an EncodedCommand parameter, followed by another child process.

MITRE ATT&CK Mapping:

- Tactic: Execution
- Technique: T1059
- Sub-technique: T1059.001

Suspicious indicators:
- Microsoft Word launching PowerShell.
- Encoded command execution.
- PowerShell creating another process.

Analyst conclusion:

The observed behaviour is suspicious and requires further investigation. The encoded command and child process must be analysed before confirming malicious activity.

## 7. Key Learning Outcomes

- Learned MITRE ATT&CK structure.
- Understood tactics, techniques and sub-techniques.
- Investigated PowerShell execution using Sysmon.
- Identified parent-child process relationships.
- Mapped observed behaviour to T1059.001.
- Learned to distinguish suspicious behaviour from confirmed malicious activity.
