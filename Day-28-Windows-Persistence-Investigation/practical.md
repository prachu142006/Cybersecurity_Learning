# Day 28 – Windows Persistence Practical

## Objective

To investigate Windows startup programs, scheduled tasks, automatic services and Registry Run Keys using PowerShell.

All investigations were performed using read-only commands.

## 1. Startup Programs

Command:

```powershell
Get-CimInstance Win32_StartupCommand |
Select-Object Name, Command, Location, User
```

Observations:

- OneDrive
- ApacheTomcatMonitor9.0_Tomcat9
- MicrosoftEdgeAutoLaunch
- Adobe Acrobat Synchronizer
- SecurityHealth
- RtkAudUService
- WavesSvc

These entries were identified for further verification.

## 2. Scheduled Tasks

Selected tasks investigated:

- MareBackup
- appuriverifierdaily
- appuriverifierinstall

Executable findings:

- MareBackup: compattelrunner.exe
- appuriverifierdaily: AppHostRegistrationVerifier.exe
- appuriverifierinstall: AppHostRegistrationVerifier.exe

Digital signature results:

- compattelrunner.exe – Valid, Microsoft Windows.
- AppHostRegistrationVerifier.exe – Valid, Microsoft Windows.

Assessment: The investigated task executables showed expected Microsoft signing information.

## 3. Windows Automatic Services

The first 30 automatic-start services were listed.

Selected services investigated:

- AdobeARMservice
- cplspcon
- DellTechHub
- DiagTrack
- dptftcs
- esifsvc
- edgeupdate

Their executable paths were inspected.

Digital signature results:

- AdobeARMservice – Valid, Adobe Inc.
- cplspcon – Valid, Microsoft Windows Hardware Compatibility Publisher.
- DellTechHub – Valid, Dell Technologies Inc.
- DiagTrack – Valid, Microsoft Windows.
- dptftcs – Valid, Microsoft Windows Hardware Compatibility Publisher.
- esifsvc – Valid, Microsoft Windows Hardware Compatibility Publisher.
- edgeupdate – Valid, Microsoft Corporation.

Assessment: No obvious suspicious indicators were identified in the selected services.

## 4. Registry Run Keys

### HKCU Run

Four entries identified:

- OneDrive
- ApacheTomcatMonitor9.0_Tomcat9
- MicrosoftEdgeAutoLaunch
- Adobe Acrobat Synchronizer

### HKLM Run

Three entries identified:

- SecurityHealth
- RtkAudUService
- WavesSvc

### HKCU RunOnce

No entries were displayed.

### HKLM RunOnce

No entries were displayed.

## 5. Practical Conclusion

The investigated startup entries, scheduled tasks, services and Registry Run Keys did not reveal obvious suspicious persistence indicators.

The investigation was limited to selected entries and did not establish that the entire computer was malware-free.

No startup entries, tasks, services or registry values were deleted or modified.
