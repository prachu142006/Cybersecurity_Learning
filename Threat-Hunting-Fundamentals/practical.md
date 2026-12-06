# Day 29 – Threat Hunting with Splunk

## 1. Objective

To perform proactive threat hunting using Splunk and Sysmon logs and investigate potentially suspicious PowerShell activity.

## 2. Environment

- Operating System: Windows 10
- SIEM: Splunk
- Log Source: Sysmon Operational
- Index: main
- Sourcetype: XmlWinEventLog:Microsoft-Windows-Sysmon/Operational

## 3. Identify Available Sysmon Events

### SPL Query

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| rex field=_raw "<EventID>(?<EventCode>\d+)</EventID>"
| stats count by EventCode
| sort -count
```

### Observed Results

| Event ID | Count |
|---|---:|
| 1 | 47,840 |
| 3 | 62,820 |
| 4 | 4 |
| 5 | 47,189 |
| 22 | 6,058 |
| 255 | 8 |

Event ID 1 was available for process investigation.

## 4. Inspect Raw Sysmon Events

### SPL Query

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| head 3
| table _time _raw
```

### Observation

The raw events were stored in XML format.

The Event ID appeared inside:

```xml
<EventID>3</EventID>
```

Therefore, the `rex` command was used to extract Event IDs and other required fields directly from `_raw`.

## 5. Search for PowerShell Process Creation

### SPL Query

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| rex field=_raw "<EventID>(?<EventCode>\d+)</EventID>"
| search EventCode=1
| rex field=_raw "Name='Image'>(?<Image>[^<]*)</Data>"
| rex field=_raw "Name='CommandLine'>(?<CommandLine>[^<]*)</Data>"
| rex field=_raw "Name='ParentImage'>(?<ParentImage>[^<]*)</Data>"
| rex field=_raw "Name='ProcessId'>(?<ProcessId>[^<]*)</Data>"
| rex field=_raw "Name='User'>(?<User>[^<]*)</Data>"
| search Image="*powershell.exe"
| table _time User Image CommandLine ParentImage ProcessId
| sort -_time
```

### Observation

The results included Splunk's internal PowerShell executable:

- Image: `C:\Program Files\Splunk\bin\splunk-powershell.exe`
- ParentImage: `C:\Program Files\Splunk\bin\splunkd.exe`
- User: `NT SERVICE\Splunkd`

This activity appeared related to Splunk's own operations.

## 6. Identify Actual Windows PowerShell Processes

### SPL Query

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| rex field=_raw "<EventID>(?<EventCode>\d+)</EventID>"
| search EventCode=1
| rex field=_raw "Name='Image'>(?<Image>[^<]*)</Data>"
| rex field=_raw "Name='CommandLine'>(?<CommandLine>[^<]*)</Data>"
| rex field=_raw "Name='ParentImage'>(?<ParentImage>[^<]*)</Data>"
| rex field=_raw "Name='ProcessId'>(?<ProcessId>[^<]*)</Data>"
| rex field=_raw "Name='User'>(?<User>[^<]*)</Data>"
| where match(Image,"(?i)\\\\(powershell|pwsh)\.exe$")
| table _time User Image CommandLine ParentImage ProcessId
| sort -_time
```

### Observations

The investigation identified PowerShell activity associated with:

1. `CompatTelRunner.exe`
2. `RtkAudUService64.exe`
3. `Code.exe`

Examples of observed activity:

- Windows compatibility/telemetry-related PowerShell activity.
- Realtek audio service-related PowerShell activity.
- VS Code shell integration activity.

The Realtek command lines included:

```powershell
wevtutil im C:\ProgramData\Realtek\RtkLoggingManifest.man
```

```powershell
wevtutil um C:\ProgramData\Realtek\RtkLoggingManifest.man
```

`wevtutil im` installs an event manifest, while `wevtutil um` uninstalls an event manifest.

The presence of `-ExecutionPolicy Bypass` was treated as an investigation indicator, not proof of malware.

## 7. Search for Suspicious PowerShell Indicators

### SPL Query

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| rex field=_raw "<EventID>(?<EventCode>\d+)</EventID>"
| search EventCode=1
| rex field=_raw "Name='Image'>(?<Image>[^<]*)</Data>"
| rex field=_raw "Name='CommandLine'>(?<CommandLine>[^<]*)</Data>"
| rex field=_raw "Name='ParentImage'>(?<ParentImage>[^<]*)</Data>"
| where match(Image,"(?i)\\\\(powershell|pwsh)\.exe$")
| where match(CommandLine,"(?i)(-encodedcommand|-enc\b|downloadstring|frombase64string|invoke-expression|\biex\b)")
| table _time User Image CommandLine ParentImage ProcessId
| sort -_time
```

### Result

No matching results were returned.

The searched command-line indicators were not observed in the matching PowerShell process events.

This finding does not prove that the system is completely free from malicious activity.

## 8. Investigation Conclusion

**Final Assessment: No Matching Common Suspicious PowerShell Indicators Observed.**

The investigation identified PowerShell activity associated with Splunk, Windows compatibility components, Realtek audio services and VS Code.

No matching results were found for the selected encoded-command, download and script-execution indicators.

Based on the available evidence, no confirmed malicious PowerShell activity was established during this hunting exercise.

## 9. Limitations

- The investigation depended on available Sysmon logs.
- No matching results do not prove the absence of all threats.
- The selected command-line indicators do not cover every possible malicious PowerShell technique.
- Further investigation would require additional endpoint and network evidence if new suspicious activity is identified.

## 10. Learning Outcome

- Learned proactive threat hunting.
- Created and tested a hunting hypothesis.
- Extracted Event IDs from XML-formatted Sysmon logs using `rex`.
- Investigated PowerShell process creation.
- Analysed parent-child process relationships.
- Identified common suspicious PowerShell indicators.
- Practised evidence-based SOC investigation and classification.
