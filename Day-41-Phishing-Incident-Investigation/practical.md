# Day 41 – Phishing Incident Investigation Practicals

## Objective

To understand phishing incident investigation, identify suspicious email indicators, investigate employee impact and prepare SOC incident reports.

## Practical 1 – Real-World Phishing Email Analysis

### Case Details

A publicly shared phishing email sample impersonating Bradesco Bank was examined.

Reported sender:

banco.bradesco@atendimento.com.br

Subject:

CLIENTE PRIME - BRADESCO LIVELO

The email claimed that the recipient's reward points were going to expire and encouraged the recipient to take action.

### Reported Authentication Results

| Authentication | Result |
|---|---|
| SPF | temperror |
| DKIM | none |
| DMARC | temperror |
| Composite Authentication | fail |

### Investigation Findings

1. The email used the Bradesco Bank name.
2. The message created urgency using an expiring reward-points claim.
3. SPF returned a temporary error.
4. DKIM signature/result was unavailable.
5. DMARC returned a temporary error.
6. Suspicious links were reported in the sample analysis.

### Important Observations

- Temperror means a temporary authentication error occurred.
- Temperror does not automatically mean authentication definitely failed.
- DKIM none does not necessarily mean the email contained an invalid signature.

### Initial Assessment

Suspicious – Further investigation required.

---

## Practical 2 – Employee Impact Investigation

### Scenario

An employee received a suspicious bank email.

The employee clicked the link and entered their username and password on a fake login page.

### Investigation Findings

1. Potential account compromise was identified.
2. The SOC / Incident Response Team should be informed.
3. The employee's password should be reset.
4. Existing active sessions should be revoked.
5. Login history should be investigated.
6. Endpoint and browser activity should be examined.

### Logs to Investigate

- Windows Security Event ID 4624 – Successful Logon.
- Windows Security Event ID 4625 – Failed Logon.
- Identity provider sign-in logs.
- VPN authentication logs.
- EDR security alerts.

### Final Assessment

Phishing Incident – Potential Account Compromise.

Actual unauthorised account access requires further evidence.

---

## Practical 3 – Link Clicked but Credentials Not Entered

### Scenario

An employee clicked a suspicious phishing link but did not enter credentials.

### Investigation Findings

1. Account compromise was not confirmed.
2. Immediate password reset was not automatically necessary.
3. Browser activity should be investigated.
4. EDR and antivirus alerts should be checked.
5. Downloaded files and suspicious processes should be examined.
6. Network connections should be investigated.
7. The suspicious URL should be reported to the security team for blocking.

### Final Assessment

Phishing Attempt – Link Clicked, No Confirmed Account Compromise.

Endpoint investigation required.

---

## Practical 4 – SOC Incident Report

### Scenario

An employee received a fake Microsoft Security Alert.

Incident information:

| Field | Details |
|---|---|
| Affected User | employee01@company.com |
| Email Type | Fake Microsoft Security Alert |
| Suspicious URL | microsoft-account-verify.example.net |
| User Action | Clicked the link |
| Credentials Entered | No |
| Malware Download | Not confirmed |
| Endpoint Investigation | Pending |

### Investigation Findings

1. Employee clicked a suspicious URL.
2. Credentials were not entered.
3. Malware infection was not confirmed.
4. Endpoint investigation was pending.
5. Suspicious URL was recorded as a suspected IOC.

### Incident Classification

Suspicious – Phishing Attempt.

### Investigation Status

Open – Investigation Pending.

### Impact Assessment

No confirmed account compromise or malware infection based on the available information.

---

## Practical 5 – Final SOC Investigation Checklist

During phishing incident investigation, check:

- Sender address and domain.
- Reply-To and Return-Path.
- Email headers.
- SPF, DKIM and DMARC results.
- Suspicious URLs.
- Unexpected attachments.
- Browser activity.
- Downloaded files.
- Endpoint security alerts.
- Account login history.
- Possible credential exposure.
- Other affected employees.

## Conclusion

Phishing incident investigation helps SOC Analysts identify malicious email activity and understand its impact on employees and organisational systems.

Proper investigation, evidence collection, incident response and documentation are essential for effective security operations.

All email scenarios in this practical are training examples. The Bradesco case is based on a publicly shared sample; its reported findings are not an independent verification of the original email.
