# Day 28 – Windows Persistence

## 1. What is Persistence?

Persistence is a technique used by attackers to maintain access to a compromised system even after a restart or reboot.

Attackers use persistence so that their malicious programs can automatically execute again.

## 2. Common Windows Persistence Techniques

### A. Registry Run Keys

Windows Registry contains locations that allow programs to start automatically when a user logs in.

Attackers may misuse these locations to automatically execute malicious programs.

Important Registry locations:

- HKCU Run – Startup programs for the current user.
- HKLM Run – Startup programs for users on the computer.
- HKCU RunOnce – Programs configured to run once for the current user.
- HKLM RunOnce – Programs configured to run once for users.

MITRE ATT&CK: T1547.001 – Registry Run Keys / Startup Folder.

### B. Startup Programs

Startup programs automatically launch when a user logs in or Windows starts.

Example: OneDrive.

### C. Scheduled Tasks

Windows Task Scheduler allows programs to execute at specific times or when particular events and conditions occur.

Attackers may misuse scheduled tasks to maintain persistence.

MITRE ATT&CK: T1053.005 – Scheduled Task.

### D. Windows Services

Windows services are background programs that can start automatically with Windows.

Attackers may create or modify services to maintain access.

MITRE ATT&CK: T1543.003 – Windows Service.

## 3. SOC Analyst Investigation

When investigating unknown startup entries, scheduled tasks or services, a SOC Analyst should check:

1. Executable file path.
2. Digital signature.
3. Publisher.
4. Command-line arguments.
5. Parent process and execution behaviour.
6. Whether the entry is expected for installed software.

An unknown filename does not automatically mean malware.

A valid digital signature is a useful trust indicator, but it does not guarantee that a file is safe.

## 4. Important PowerShell Commands

### Startup Programs

```powershell
Get-CimInstance Win32_StartupCommand |
Select-Object Name, Command, Location, User
```

### Scheduled Tasks

```powershell
Get-ScheduledTask |
Where-Object {$_.State -ne "Disabled"} |
Select-Object TaskName, TaskPath, State
```

### Windows Automatic Services

```powershell
Get-CimInstance Win32_Service |
Where-Object {$_.StartMode -eq "Auto"} |
Select-Object Name, State, StartName, PathName
```

### Registry Run Keys

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"

Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run"

Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\RunOnce"

Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\RunOnce"
```

### Digital Signature

```powershell
Get-AuthenticodeSignature "C:\Path\To\File.exe"
```

## 5. Important MITRE ATT&CK IDs

- T1547.001 – Registry Run Keys / Startup Folder.
- T1053.005 – Scheduled Task.
- T1543.003 – Windows Service.

## 6. Key Learning

A SOC Analyst should investigate persistence mechanisms carefully and collect evidence before classifying an entry as malicious.
