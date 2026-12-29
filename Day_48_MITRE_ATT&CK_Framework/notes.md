# Day 48 – MITRE ATT&CK Framework

## 1. Introduction

MITRE ATT&CK is a globally used knowledge framework that documents real-world adversary tactics and techniques.

SOC analysts use it to understand attacker behaviour, classify suspicious activities and improve detection capabilities.

## 2. Important Concepts

### Tactic
Tactic explains WHY an attacker performs an action.

Example: Execution.

### Technique
Technique explains HOW an attacker performs an action.

Example: T1059 – Command and Scripting Interpreter.

### Sub-technique
A more specific version of a technique.

Examples:
- T1059.001 – PowerShell
- T1059.003 – Windows Command Shell

### Procedure
Describes how a particular attacker or malware implements a technique in real-world activity.

## 3. MITRE ATT&CK Example

| Category | Example |
|---|---|
| Tactic | Execution |
| Technique | T1059 |
| Sub-technique | T1059.001 |
| Behaviour | PowerShell execution |

## 4. PowerShell – T1059.001

Adversaries may abuse PowerShell to execute commands and scripts.

Suspicious behaviours can include:
- Encoded PowerShell commands.
- Unexpected parent processes.
- Suspicious child processes.
- Unusual network connections.
- Unexpected script execution.

Important: PowerShell execution alone does not confirm malicious activity.

## 5. Detection Strategy

Detection Strategy DET0455 describes detecting suspicious PowerShell execution behaviour.

Important indicators:
- Encoded commands.
- Unusual parent processes.
- Suspicious modules.
- Network connections.
- Child process creation.

## 6. Mitigations

### M1049 – Antivirus/Antimalware
Use security software to detect and quarantine malicious files.

### M1045 – Code Signing
Use signed scripts and appropriate execution controls.

### M1042 – Disable or Remove Feature or Program
Restrict unnecessary PowerShell and remote management capabilities.

### M1038 – Execution Prevention
Use application control and PowerShell Constrained Language Mode.

### M1026 – Privileged Account Management
Restrict administrative privileges and use Just Enough Administration (JEA).

## 7. Technique vs Sub-technique vs Procedure

- Tactic: WHY
- Technique: HOW
- Sub-technique: Specific HOW
- Procedure: Actual implementation

## 8. Important SOC Lessons

1. ATT&CK mapping helps classify observed behaviour.
2. A suspicious indicator is not automatically proof of malware.
3. Analysts must correlate multiple events.
4. Detection and mitigation are different concepts.
5. Conclusions must be based on available evidence.
