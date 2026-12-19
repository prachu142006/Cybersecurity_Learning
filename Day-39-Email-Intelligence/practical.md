# Day 39 – Email Intelligence Practical

## 1. Objective

To investigate suspicious emails, identify phishing indicators and analyse email headers and authentication results.

## 2. Practical 1 – Phishing Email Investigation

### Sample Email

| Field | Information |
|---|---|
| From | support@microsoft-security-alert.com |
| To | employee@company.com |
| Subject | Urgent: Your Account Will Be Suspended |
| Reply-To | verify-account@gmail-support-check.com |
| Attachment | Account_Verification.zip |

### Email Body

Your Microsoft account will be suspended today. Verify your account immediately using the link below to avoid permanent account closure.

### Observations

**1. Suspicious Sender**

The sender domain does not match Microsoft's official domain. It may be an attempt to impersonate Microsoft.

**2. Suspicious Reply-To**

The Reply-To address belongs to a different domain from the sender address.

**3. Urgent Subject**

The subject creates fear and pressures the user to act immediately.

**4. Suspicious Attachment**

The ZIP attachment is unexpected and may contain harmful files. It should not be opened without proper security analysis.

**5. Recommended Action**

- Do not click links.
- Do not open attachments.
- Do not reply to the email.
- Report the email to the IT/SOC team.

## 3. Practical 2 – Identify Phishing Indicators

### Sample Email

| Field | Information |
|---|---|
| From | bank-support@gmail.com |
| Subject | Your bank account is blocked! |
| Message | Click here to enter your ATM PIN and OTP. |

### Identified Indicators

1. Suspicious sender: A generic Gmail address claims to represent a bank.
2. Urgency: The message creates fear by saying the account is blocked.
3. Suspicious link: It asks the user to enter an ATM PIN and OTP.

### Assessment

The email is suspicious because it attempts to create urgency and collect sensitive banking information.

Legitimate banks should never ask customers to share their ATM PIN or OTP through an email link.

## 4. Practical 3 – Email Header Investigation

### Sample Email Header

```text
From: Microsoft Support <support@microsoft-security-alert.com>
To: employee@company.com
Reply-To: verify-account@gmail-support-check.com
Return-Path: bounce@suspicious-mail.com
Subject: Urgent: Your Account Will Be Suspended
Message-ID: <12345@suspicious-mail.com>
Received: from suspicious-mail.com
Authentication-Results:
    spf=fail
    dkim=fail
    dmarc=fail
```

### Header Analysis

| Header Field | Observation |
|---|---|
| From | Suspicious sender domain |
| Reply-To | Different domain |
| Return-Path | Different envelope sender domain |
| Subject | Urgent language |
| Message-ID | Unique email identifier |
| Received | Contains mail server routing information |
| SPF | Fail |
| DKIM | Fail |
| DMARC | Fail |

### Authentication Analysis

- SPF failed, indicating that the sending server did not pass the SPF check.
- DKIM failed, indicating that the DKIM signature verification did not pass.
- DMARC failed, indicating that the message did not pass DMARC evaluation.

These failures are warning signs and require further investigation.

## 5. Practical 4 – Complete Email Investigation

### Sample Email Header

```text
From: IT Support <it-support@company-security-alert.com>
To: employee@company.com
Reply-To: accountverify@gmail-check.com
Return-Path: bounce@suspicious-mail.net
Subject: Urgent! Password Expiring Today
Message-ID: <789456@suspicious-mail.net>

Authentication-Results:
spf=fail
dkim=fail
dmarc=fail
```

### Investigation Findings

1. Sender address uses a suspicious domain.
2. Reply-To address belongs to a different domain.
3. Return-Path uses another suspicious domain.
4. SPF, DKIM and DMARC authentication checks failed.
5. Subject line creates urgency.

### Final Assessment

**Classification: Suspicious – High Concern**

The email contains multiple phishing indicators and failed authentication checks.

However, the available sample does not independently confirm malicious activity.

## 6. Conclusion

Email Intelligence helps SOC Analysts identify phishing emails and investigate suspicious email activity.

During this practical, different email samples were analysed using sender information, Reply-To, Return-Path, email headers and authentication results.

The investigation demonstrated the importance of checking multiple indicators before classifying an email.

**Final Learning:** A SOC Analyst should investigate suspicious emails carefully and report or quarantine them according to organisational security procedures.
