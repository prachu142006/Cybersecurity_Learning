# Day 40 – Email Header Analysis Practical

## Objective

To investigate email headers and understand SPF, DKIM and DMARC authentication results.

## Practical 1 – Suspicious Email Header Investigation

### Sample Email Header

```text
From: PayPal Support <support@paypal-security-alert.com>
To: user@example.com
Reply-To: verify-account@secure-check-mail.net
Return-Path: bounce@mailer-example.net

Received: from mailer-example.net
    (192.0.2.25)
    by mx.example.com

Authentication-Results:
    spf=pass
    dkim=pass
    dmarc=fail

DKIM-Signature:
    d=mailer-example.net
```

### Investigation Findings

1. Sender domain looked suspicious because it was different from PayPal's genuine domain.
2. Reply-To was suspicious because it used a different domain.
3. SPF passed for the envelope sender domain.
4. DKIM signature successfully verified for mailer-example.net.
5. SPF and DKIM did not align with the visible From domain.
6. DMARC failed because neither authentication method aligned with the visible From domain.

### Final Assessment

Suspicious – Further investigation required.

---

## Practical 2 – Email Authentication and Phishing Indicators

### Sample Email Header

```text
From: Microsoft Security <security@microsoft.com>
To: employee@company.com
Reply-To: microsoft.verify@outlook-security-check.net
Return-Path: bounce@mail.microsoft.com

Authentication-Results:
    spf=pass
    dkim=pass
    dmarc=pass

Subject: Your Microsoft Account Requires Immediate Verification

Body:
Your account will be permanently disabled today.
Click the link below to verify your password immediately.
```

### Investigation Findings

1. Visible From domain was microsoft.com.
2. Reply-To used a different and suspicious domain.
3. SPF and DKIM authentication passed.
4. DMARC passed.
5. The message contained urgency and a password-verification request.
6. Authentication passing did not guarantee that the email was safe.

### Final Assessment

Suspicious – Further investigation required.

---

## Practical 3 – SPF, DKIM and DMARC Alignment

### Sample Email Header

```text
From: security@company.com

Return-Path: bounce@company.com

DKIM-Signature:
d=company.com

Authentication-Results:
spf=pass
dkim=pass
dmarc=pass
```

### Answers

1. SPF passed because the sending mail server passed SPF validation for the envelope sender domain.
2. DKIM passed because the digital signature was successfully verified.
3. SPF aligned because the Return-Path domain matched the visible From domain.
4. DKIM aligned because the DKIM signing domain matched the visible From domain.
5. DMARC passed because SPF and DKIM both passed and aligned.

---

## Practical 4 – Final SOC Investigation Checklist

During email investigation, check:

- Visible sender address and domain.
- Reply-To address.
- Return-Path.
- Received headers.
- SPF result.
- DKIM result.
- DKIM signing domain.
- DMARC result.
- Domain alignment.
- Suspicious links.
- Unexpected attachments.
- Urgent or threatening messages.
- Requests for passwords, OTPs or financial information.

## Conclusion

Email header analysis helps SOC analysts identify suspicious email activity and possible phishing attempts.

SPF, DKIM and DMARC are important email authentication mechanisms, but their results must be considered along with sender information, message content, links and attachments.

All email samples used in this practical are fictional training examples.
