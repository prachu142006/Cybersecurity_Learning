# Day 25 – Phishing Email Investigation

## Objective
Understand how SOC Analysts identify, investigate and respond to phishing emails.

## 1. What is Phishing?
Phishing is a cyberattack in which attackers use fake emails, messages or websites to trick users into sharing sensitive information, downloading malware or clicking malicious links.

Common objectives:
- Steal passwords.
- Collect banking information.
- Deliver malware.
- Gain unauthorized access.

## 2. Common Phishing Indicators

- Suspicious sender address.
- Misspelled domains.
- Urgent or threatening messages.
- Suspicious URLs.
- Unexpected attachments.
- Requests for passwords or account verification.

## 3. Typosquatting
Typosquatting is a technique where attackers use domain names that look similar to legitimate domains.

Example:

Genuine: microsoft.com  
Suspicious: micros0ft.com

The attacker replaces the letter `o` with the number `0`.

## 4. Social Engineering
Social engineering involves manipulating people into performing actions that may compromise their security.

Examples:
- Urgent account suspension warnings.
- Fake password verification requests.
- Threatening messages.
- Fake security notifications.

## 5. Email Header Investigation

Important email header fields:

| Header | Purpose |
|---|---|
| From | Visible sender address |
| Reply-To | Address where replies are directed |
| Return-Path | Bounce message destination |
| Received | Email delivery route |
| Message-ID | Unique email identifier |
| Authentication-Results | SPF, DKIM and DMARC results |

## 6. Email Authentication

### SPF – Sender Policy Framework
Checks whether the sending server is authorized to send emails for a domain.

- Pass: SPF check passed.
- Fail: SPF check failed.
- None: No SPF record or result available.

### DKIM – DomainKeys Identified Mail
Uses a digital signature to verify email authenticity and detect modifications to signed content.

### DMARC – Domain-based Message Authentication, Reporting and Conformance
Checks SPF/DKIM authentication and domain alignment with the visible From domain.

DMARC policies:
- None: Monitoring.
- Quarantine: Suspicious email should be quarantined.
- Reject: Reject the email.

Important:
SPF, DKIM and DMARC passing does not guarantee that an email is safe.

## 7. URL Investigation

Check:
- Domain spelling.
- URL reputation.
- Suspicious redirects.
- Unknown domains.
- Unusual subdomains.
- Fake login pages.

Never open suspicious links directly in a normal browser.

## 8. Attachment Investigation

Common potentially risky file types:

- .exe
- .js
- .vbs
- .bat
- .ps1
- .docm
- .iso

A .docm file is a macro-enabled Microsoft Word document.

Downloading a file does not necessarily mean it has executed.

## 9. Important Sysmon Event IDs

| Event ID | Description |
|---|---|
| 1 | Process Creation |
| 3 | Network Connection |
| 11 | File Creation |

Event ID 1 helps identify suspicious process execution and parent-child relationships.

Event ID 3 helps investigate network connections.

Event ID 11 helps identify file creation.

## 10. SOC Phishing Investigation Workflow

1. Identify suspicious email indicators.
2. Analyse sender and email headers.
3. Verify SPF, DKIM and DMARC.
4. Investigate URLs and attachments.
5. Confirm user interaction.
6. Investigate endpoint and network logs.
7. Perform containment according to security procedures.
8. Escalate findings to the Incident Response Team.
9. Document evidence and investigation results.

## 11. Incident Classification

| Situation | Classification |
|---|---|
| Suspicious email received | Suspicious email |
| User clicked suspicious link | Requires investigation |
| User entered credentials | Potential credential compromise |
| Malware downloaded | Potential malware incident |
| Malicious execution confirmed | Confirmed security incident |

## Key Learning

Email authentication does not guarantee email safety.

SOC Analysts must investigate sender information, email content, URLs, attachments, user activity and endpoint logs before reaching a conclusion.
