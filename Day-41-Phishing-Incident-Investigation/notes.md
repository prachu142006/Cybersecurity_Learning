# Day 41 – Phishing Incident Investigation

## 1. Introduction

Phishing Incident Investigation is the process of analysing suspicious emails to identify phishing attempts, malicious links, suspicious attachments and possible account compromise.

The main objective is to identify threats, investigate their impact and take appropriate security actions.

## 2. Phishing Incident Investigation Process

SOC Analysts generally follow these steps:

1. Email Identification
2. Email Header Analysis
3. URL Investigation
4. Attachment Investigation
5. User Impact Analysis
6. Incident Response
7. Incident Documentation

## 3. Email Identification

During email investigation, check:

- Sender email address.
- Subject and message content.
- Reply-To address.
- Return-Path.
- Suspicious links.
- Unexpected attachments.
- Urgency and threatening messages.
- Requests for passwords, OTPs or financial information.

## 4. Email Authentication Investigation

Three important email authentication mechanisms:

### SPF – Sender Policy Framework

Checks whether the sending mail server is authorised for the envelope sender domain.

Common results:

- Pass: SPF validation successful.
- Fail: SPF validation failed.
- Temperror: Temporary authentication error.
- Softfail: Server is not authorised, but the result is less definitive.
- None: No applicable SPF result.

### DKIM – DomainKeys Identified Mail

Uses a digital signature to verify email integrity and the signing domain.

- Pass: Digital signature successfully verified.
- Fail: Signature verification failed.
- None: No DKIM signature/result available.

### DMARC – Domain-based Message Authentication, Reporting and Conformance

Checks whether at least one of SPF or DKIM passes and aligns with the visible From domain.

Important:

SPF, DKIM and DMARC passing does not guarantee that an email is safe.

## 5. Suspicious URL Investigation

Suspicious links can:

- Redirect users to fake login pages.
- Steal usernames and passwords.
- Deliver malware.
- Collect personal or financial information.

Useful investigation tools:

- VirusTotal
- URLScan.io
- Google Safe Browsing

Never directly open suspicious links during investigation.

## 6. Employee Impact Analysis

SOC Analysts investigate whether an employee:

- Only received the email.
- Opened the email.
- Clicked the suspicious link.
- Downloaded an attachment.
- Entered login credentials.
- Experienced unauthorised account access.

Receiving an email does not automatically mean the account is compromised.

Clicking a link also does not automatically confirm system compromise.

## 7. Incident Response

### Situation A: Email Received but Not Opened

- Report and quarantine the email.
- Identify other recipients.
- Investigate the sender and links.
- Search for similar emails.

### Situation B: Employee Clicked a Suspicious Link

- Investigate browser activity.
- Check EDR and antivirus alerts.
- Examine downloaded files.
- Review network connections.
- Check whether credentials were submitted.

### Situation C: Employee Entered Password

- Inform the SOC / Incident Response Team.
- Reset the compromised password.
- Revoke active sessions.
- Check MFA status.
- Investigate login history.
- Look for unauthorised access.

## 8. IOC – Indicator of Compromise

IOC means Indicator of Compromise.

It is an indicator that may suggest malicious activity or a security compromise.

Examples:

- Suspicious URL.
- Malicious IP address.
- Suspicious domain.
- Malware file hash.
- Suspicious email address.

An IOC should be investigated before declaring it confirmed malicious.

## 9. SOC Incident Report

An incident report documents investigation findings and response actions.

Important fields:

1. Incident ID
2. Incident Title
3. Detection Date
4. Incident Description
5. Affected User
6. Indicators of Compromise
7. Investigation Findings
8. Impact Assessment
9. Actions Taken
10. Final Classification
11. Investigation Status

### Incident Classification and Status

Classification describes the nature of the incident.

Investigation status describes its current progress.

Example:

- Classification: Suspicious
- Investigation Status: Open – Investigation Pending
- Account Compromise: Not Confirmed
- Malware Infection: Not Confirmed

## 10. Important SOC Analyst Learning

- Phishing email received does not mean account compromise.
- Clicking a link does not automatically mean malware infection.
- Password submission creates potential account compromise.
- Suspicious URLs should be investigated safely.
- Authentication results must be analysed with other indicators.
- Evidence should be documented properly.
- Incident reports help future investigations and security prevention.
